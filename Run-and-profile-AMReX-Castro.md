### One solution for `amrex::Abort::0::GPU symbol not found!!!` bug
The clue locates in the file `/external/amrex/Tools/GNUMake/sites/Make.unknown`, starting at line 76
```
 76 ifneq ($(NO_CUDA_CHECKING),TRUE)
 77 ifeq ($(USE_CUDA),TRUE)
 78   CUDA_HOME ?= /usr/local/cuda
 79 
 80   COMPILE_CUDA_PATH = $(CUDA_HOME)
 81   SYSTEM_CUDA_PATH = $(CUDA_HOME)
 82 
 83   cuda_device_query_result := $(shell $(CUDA_HOME)/extras/demo_suite/deviceQuery | grep "CUDA Capability")
 84   ifneq ($(cuda_device_query_result),)
 85      TEMP_CUDA_ARCH = $(lastword $(cuda_device_query_result))
 86 #      CUDA_ARCH = $(subst .,,$(TEMP_CUDA_ARCH))
 87      # We do this because pgfortran does not support all cuda arches.
 88      ifeq ($(TEMP_CUDA_ARCH),3.5)
 89          CUDA_ARCH = 35
 90      else
 91          CUDA_ARCH = $(firstword $(subst ., ,$(TEMP_CUDA_ARCH)))0
 92      endif
 93   endif
 94 endif
 95 endif
 96 
 97 endif

```
If the `CUDA_ARCH` can not be detected correctly, such as, `70` is used for A100, which should be `80`, then the `-arch` option will not work properly, then, the code can not be executed. The solution is: install the `demo_suite`, then you can see `/extras/demo_suite/deviceQuery`. Plus, it works with CUDA 11.6+(can not compile with CUDA 11.5)

### Build Castro
##### Get source code
```
git clone --recursive https://github.com/AMReX-Astro/Castro.git
```
##### Setup environment
```
export CASTRO_HOME=/path/to/Castro
```
##### Compile
```
cd Castro/Exec/hydro_tests/Sedov/
```
Then go to ```Castro/Exec/hydro_tests/Sedov/GNUmakefile``` to customize the compilation:
 - input 3d data -> ```DIM = 3```
 - use gnu compiler -> ```COMP = gnu```
 - run the code on CPU only, then enable MPI + OMP -> ```USE_MPI = TRUE```, ```USE_OMP = TRUE```

Then
```
make
```
It may take a few minutes, the executable looks like ```Castro3d.gnu.MPI.OMP.ex```

##### Run
```
./Castro3d.gnu.MPI.OMP.ex inputs.3d.sph
```


### Run Castro
##### Specify number of threads and number of processes
Use ```OMP_NUM_THREADS``` and ```mpiexec```
```
OMP_NUM_THREADS=4 mpiexec -n 2 ./Castro3d.gnu.MPI.OMP.ex inputs.3d.sph
```
Then the following messages can be seen in the beginning of the execution
```
MPI initialized with 2 MPI processes
MPI initialized with thread support level 3
OMP initialized with 4 OMP threads
```

##### Specify number of cells(problem size)
Change ```amr.n_cell```
```
amr.n_cell           =  32 32 32
```

### Profile Castro
Go back to ```Castro/Exec/hydro_tests/Sedov/GNUmakefile``` to enable profiling then compile
```
PROFILE    = TRUE
TRACE_PROFILE  = TRUE
COMM_PROFILE   = TRUE
```
Here full profiling is enabled and the results can be seen in the end of the execution, 4 items are concentrated:

initialization
```
FabArray::setVal()
```

computation
```
Castro::construct_ctu_hydro_source()
```

data copy
```
amrex::Copy()
```
and
```
FabArray::ParallelCopy_nowait()
```