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

```
#pragma omp target data map(tofrom: network_outputs[0:network_nlayers])
{
    while (error > tol && count < 100*batch) {
        for (int i = 0; i < update_itr/batch; i++) {
#pragma omp target map(to: data[0:n], network_inputs[0:network_nlayers]) nowait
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