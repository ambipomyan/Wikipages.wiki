#### Build
Before make, please go to check Makefile to make sure that the path for loading libraries such as CUDA, cuDNN, openCV are matching your machine, especially for `opencv`, now the package name may need to be changed to `opencv4`
```
git clone https://github.com/pjreddie/darknet.git
cd darknet
make
```

#### Run
```
./darknet detect cfg/yolo3.cfg yolo3.weights data/dog.jpg
```


#### cuDNN 8.0+ *_SPECIFY_LIMIT can not be recognized bug
If you are using cuDNN 8.0+, please go to the following [link](https://github.com/arnoldfychen/darknet/blob/master/src/convolutional_layer.c) to handle the `CUDNN_MAJOR`. You need to replace the `/src/convolutional_layer.c` with the one you can find there.

#### opencv.pc not find bug
Build openCv with `-DOPENCV_GENERATE_PKGCONFIG=YES`

#### window.cpp function not implemented bug
install gtk2.0 before installing openCV

