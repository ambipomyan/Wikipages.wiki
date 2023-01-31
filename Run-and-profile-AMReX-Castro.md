### Run Castro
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

##### Run the code with certain number of processes and threads
```
OMP_NUM_THREADS=4 mpiexec -n 4 ./Castro3d.gnu.MPI.OMP.ex inputs.3d.sph
```

### Profile Castro

