#### Some prerequisites
```
gcc 9.4.0
g++ 9.4.0
cmake 3.25.0
```

#### Build Clang/llvm 17
```
cd llvm-projects
mkdir build
cd build
```
According to the "Getting start" page from LLVM-project, no need to rebuild, just configuring `-DLLVM_ENABLE_RUNTIMES="openmp"` if CUDA GPU is used
```
cmake -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=../install -DLLVM_ENABLE_PROJECTS=‘clang'-DLLVM_ENABLE_RUNTIMES="openmp" -DLIBOMPTARGET_NVPTX_COMPUTE_CAPABILITIES=86 ../llvm
```
Please go to this [link](https://developer.nvidia.com/cuda-gpus) or `nvidia-smi --query-gpu=compute_cap --format=csv` to find the GPU computation capability

After while, it takes like forever,
```
make -j8
```
Then, the installation can be done by
```
make install
```
