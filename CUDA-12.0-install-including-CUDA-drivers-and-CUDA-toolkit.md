#### Get rid of previous \*nvidia\* drivers
```
sudo apt-get purge *nvidia*
sudo apt autoremove
```

#### Install driver
use `nvidia-driver-525` for CUDA 12
```
sudo apt install nvidia-driver-525
```

#### Install cuda-toolkit
download the .run file and install toolkit-12 only