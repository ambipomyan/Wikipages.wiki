# Omp Target Implementation:
## Sample code
### Offloading

```
while (error > tol && count < 100*batch) {                                // host, check error
    for (int i = 0; i < update_itr/batch; i++) {
        forward( network_inputs, network_outputs, network_nlayers);       // device, get data, network_inputs, network_outputs
        compute( network_inputs, network_outputs, network_nlayers, data); // device
        backward(network_inputs, network_outputs, network_nlayers);       // device
    }
    error = update(network_outputs, network_nlayers);                     // host, get network_outputs, compute error

    if (count%100 == 0) printf("iter#%4d:%f\n", count/100, error);        // host
    count++;                                                              // host
}
```

TODOs:
1. remove outer most target data
2. try to pipeline data copy of next batch and computation of current batch
3. optimization: get batch size, adapted schedule from input data

```
#pragma omp target data map(to: network_outputs[0:network_nlayers])
{
    while (error > tol && count < 100*batch) {
        for (int i = 0; i < update_itr/batch; i++) {
#pragma omp target map(to: data[0:n], network_inputs[0:network_nlayers]) // need to change index of data[] to make sure that data matches batch
{
            forward( network_inputs, network_outputs, network_nlayers);
            compute( network_inputs, network_outputs, network_nlayers, data);
            backward(network_inputs, network_outputs, network_nlayers);
} // target region ends
        } // for loop ends
#pragma omp target update from(network_outputs[0:network_nlayers])
        error = update(network_outputs, network_nlayers);

        if (count%100 == 0) printf("iter#%4d:%f\n", count/100, error);
        count++;
    } // while loop ends
} // target data region ends

```

```data```, ```network_inputs``` are the array needs to be copied to device, but no need to be copied back; ```network_outputs``` is the array need to be copied to device and finally be copied back. ```error``` is computed on host end.

On entrance of target data region, the memory is allocated on device and no more actions are taken - no initialization and data copy: **omp target data** works with **omp target**, when target region is entered and the memory is already allocated on device, initialization/data copy happens. On exit of target data region, array created by target data alone will be deallocated. The array on host will be updated if the *map-type* is **from** or **tofrom**. After that the array on device will be deallocated (omp target, if is not in target data region, is also working like this).

The array needs to be copied to device only is handled by **omp target**: **omp target** copies data from host to device. Any array needs to be copied back to host is handled by **omp target data**, **omp target** and **omp target update**. In this case, the *map-type* of **omp target data** is **tofrom**, mapping the memory between host and device. Also, for the target regions are still in target data region, then, even the *map-type* of **omp target** is **tofrom**, data will not be copied back to host when on the exits of target region. Since ```error``` is computed on host, then **omp target update** is used for copying data from device to host in target data region.

### Parallelism

Host end:

```
float update(float *u, int n) {
    float res;
    int i;
#pragma omp parallel for num_threads(8) private(i) reduction(+:res)
    for (i = 0; i < n; i++) {
       res += u[i] * u[i] / n;
    }

    return sqrt(res);
};

```

Device end:

```
void forward(float *a, float *b, int n) {
    int i;
#pragma omp parallel for num_threads(8) private(i)
    for (i = 1; i < n; i++) {
        b[i] = a[i-1];
    }
};
```

## Compile & run

```
clang target.c -L/opt/llvm/llvm-12.x-install/lib/ -lm -fopenmp -fopenmp-targets=nvptx64 -o target
./target
...
==33735== Profiling application: ./target
==33735== Profiling result:
            Type  Time(%)      Time     Calls       Avg       Min       Max  Name
 GPU activities:   99.89%  5.44431s      3346  1.6271ms  1.6168ms  1.6520ms  __omp_offloading_fd01_3a20b6d_main_l80
                    0.10%  5.3662ms      3484  1.5400us  1.4710us  2.8800us  [CUDA memcpy DtoH]
                    0.01%  387.93us       270  1.4360us  1.3440us  2.0480us  [CUDA memcpy HtoD]
      API calls:   91.70%  5.73113s      6822  840.10us  1.4010us  2.1058ms  cuStreamSynchronize
                    3.97%  248.24ms         1  248.24ms  248.24ms  248.24ms  cuDevicePrimaryCtxRetain
                    2.68%  167.37ms      3346  50.020us  13.325us  1.2939ms  cuLaunchKernel
                    1.23%  76.890ms      3483  22.075us  12.223us  533.73us  cuMemcpyDtoHAsync
                    0.18%  11.214ms      7105  1.5780us     203ns  482.77us  cuCtxSetCurrent
                    0.14%  8.7809ms       270  32.521us  8.2510us  97.427us  cuMemcpyHtoDAsync
                    0.08%  4.8223ms         1  4.8223ms  4.8223ms  4.8223ms  cuModuleLoadDataEx
                    0.02%  978.40us         3  326.13us  13.476us  930.41us  cuMemAlloc
                    0.00%  255.35us        32  7.9790us     975ns  117.71us  cuStreamCreate
                    0.00%  31.868us         1  31.868us  31.868us  31.868us  cuMemcpyDtoH
                    0.00%  8.1080us         1  8.1080us  8.1080us  8.1080us  cuDeviceGetPCIBusId
                    0.00%  7.9670us         3  2.6550us  2.5670us  2.7600us  cuFuncGetAttribute
                    0.00%  2.8640us         6     477ns     129ns  1.0450us  cuDeviceGetAttribute
                    0.00%  1.9520us         2     976ns     816ns  1.1360us  cuDeviceGet
                    0.00%  1.5440us         2     772ns     341ns  1.2030us  cuModuleGetGlobal
                    0.00%  1.4600us         3     486ns     205ns  1.0240us  cuDeviceGetCount
                    0.00%  1.1660us         1  1.1660us  1.1660us  1.1660us  cuModuleGetFunction
                    0.00%     748ns         1     748ns     748ns     748ns  cuDevicePrimaryCtxGetState
                    0.00%     564ns         1     564ns     564ns     564ns  cuDevicePrimaryCtxSetFlags
==33735== Warning: Some profiling data are not recorded.
```

## Performance
30 batches: 

```original``` 8.002000s

```omp_parallel``` 4.749000s

```omp_target_data + omp_parallel``` 4.807000s

```omp_target_data + omp_target + omp_parallel``` 1.367000s (if no nowait, the time should be really long...most of the time spent on Sync)

## Notes
Oct. 04

```
// data processing
...
network.input = data.vals; // seprate batch image and the weights
network.weight;
network.structure;
// training
#pragma omp target data map(to: network.structure) // decalre data copy(?) s1: one time copy is good enough
while (batch||error) {
     for (data.nrows/batch) {
         #pragma omp target map(to: network.input) map(tofrom: network.weight) // copy batch image to GPU
         {
            #pragma omp parallel for // GPU end parallelism
            for (network.nlayers) { // forwarding }
            
            #pragma omp parallel for // GPU end parallelism
            for (network.nlayers) { // computing cost function }
            
            #pragma omp parallel for // GPU end parallelism
            for (network.nlayers) { // backwarding }
         }
         
         if (one more batch is finished) { for (network.nlayers) { // updating } } // check if this computaiton can happen on CPU, GPU or CPU/GPU
    }
}  // target region ends

//testing
...
```