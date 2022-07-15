## Install Numba package
```
pip3 install numba
```

## Sample run
#### Code 01
```
from numba import jit
import numpy as np
import time

x = np.arange(100).reshape(10, 10)
@jit(nopython=True)
def go_fast(a):
    trace = 0.0
    for i in range(a.shape[0]):
        trace += np.tanh(a[i, i])

    return a + trace

start = time.time()
go_fast(x)
end = time.time()
print("time1: ", end - start)

start = time.time()
go_fast(x)
end = time.time()
print("time1: ", end - start)
```

#### Results 01
```
time1:  0.2662632465362549
time1:  3.337860107421875e-06
```

if go_fast(x) is printed out:

```
[[  9.  10.  11.  12.  13.  14.  15.  16.  17.  18.]
 [ 19.  20.  21.  22.  23.  24.  25.  26.  27.  28.]
 [ 29.  30.  31.  32.  33.  34.  35.  36.  37.  38.]
 [ 39.  40.  41.  42.  43.  44.  45.  46.  47.  48.]
 [ 49.  50.  51.  52.  53.  54.  55.  56.  57.  58.]
 [ 59.  60.  61.  62.  63.  64.  65.  66.  67.  68.]
 [ 69.  70.  71.  72.  73.  74.  75.  76.  77.  78.]
 [ 79.  80.  81.  82.  83.  84.  85.  86.  87.  88.]
 [ 89.  90.  91.  92.  93.  94.  95.  96.  97.  98.]
 [ 99. 100. 101. 102. 103. 104. 105. 106. 107. 108.]]
```

notes1: ```@jit(nopython=True)``` is the preferred mode for writing the parallel code  
notes2: with cache, the second run is much faster

#### Code 02
###### kernel.py
```
from numba import cuda

def cpu_foo(x, N):
    for pos in range(N): x[pos] += 1

@cuda.jit
def gpu_foo(x, N):
    tx = cuda.threadIdx.x
    ty = cuda.blockIdx.x
    bw = cuda.blockDim.x

    pos = tx + ty*bw
    if pos < N: x[pos] += 1
```

###### main.py
```
from numba import cuda
import numpy as np
import time

#define blocks and threads
BLOCKS  = 256
THREADS = 32

from kernel import cpu_foo, gpu_foo

N = 1000000
x = np.arange(N)

start = time.time()
cpu_foo(x, N)
end = time.time()
print("time1: ", end - start)

start = time.time()
gpu_foo[BLOCKS, THREADS](x, N)
end = time.time()
print("time2: ", end - start)
```

#### Results 02
```
time1:  0.3135833740234375
time2:  0.1905529499053955
```
notes1: gpu version get better performance with larger sizes

#### Code03
Arrange shared memory when writing kernel code:
```
vals = cuda.shared.array(shape=(MEMSIZE), dtype=int32)
```
Notes1: MEMSIZE is a **constant**, plus, int32 is a class imported from numba

## Solution to some problems
#### Check the match-up for CUDA and Numba version
One OK match is CUDA 11.4 + Numba 0.50.1
#### Colorama package is too old
Use ```sudo pip3 install --upgrade colorama``` to upgrade the package to >=0.3.9. 