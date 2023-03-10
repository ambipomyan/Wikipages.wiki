#### Get rid of previous \*nvidia\* drivers
```
sudo apt-get purge *nvidia*
sudo apt autoremove
```

#### Install driver
Use `nvidia-driver-525` for up to CUDA 12
```
sudo apt install nvidia-driver-525
```

#### Install cuda-toolkit
Download and run the .run file, find the .run file from this [link](https://developer.nvidia.com/cuda-downloads?target_os=Linux), uncheck the cuda-driver to install rest of the items
- `demo suite` is needed for compute capability query, AMReX will not work if it is missing
- The recommended version is: CUDA 11.8 for clang/llvm 17.x(although still partially supported), plus, AMReX can be compiled with CUDA 11.8
```
sudo sh *.run
```

#### install cuDNN

Before issuing the following commands, you must replace X.Y and v8.x.x.x with your specific CUDA and cuDNN versions and package date, find the tar file from this [link](https://developer.nvidia.com/rdp/cudnn-download) (Nvidia account needed)

Navigate to your <cudnnpath> directory containing the cuDNN tar file.
Unzip the cuDNN package.
```
tar -xvf cudnn-linux-x86_64-8.x.x.x_cudaX.Y-archive.tar.xz
```
Copy the following files into the CUDA toolkit directory.
```
sudo cp cudnn-*-archive/include/cudnn*.h /usr/local/cuda/include 
sudo cp -P cudnn-*-archive/lib/libcudnn* /usr/local/cuda/lib64 
sudo chmod a+r /usr/local/cuda/include/cudnn*.h /usr/local/cuda/lib64/libcudnn*
```
