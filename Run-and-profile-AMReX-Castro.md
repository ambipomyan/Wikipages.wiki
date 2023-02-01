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