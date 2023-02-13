#### prerequisites
```
libgtk2.0
pkg-config
```

#### build
To create the .pc file for "pkg-config --cflags --lib opencv4"
```
wget -O opencv.zip https://github.com/opencv/opencv/archive/4.x.zip
unzip opencv.zip
mkdir -p build && cd build
cmake  ../opencv-4.x -DOPENCV_GENERATE_PKGCONFIG=YES
cmake --build .
```

#### install
```
make -j8
make install
```
