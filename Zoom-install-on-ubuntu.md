##### Download the .deb file
Use this [link](https://zoom.us/download?os=linux) to download the `Zoom_amd64.deb`, ubuntu 16+ is required

##### Install Zoom
```
sudo apt install ./zoom_amd64.deb
```
##### If it is not working
Make sure that all the dependency has been installed
```
libglib2.0-0
libgstreamer-plugins-base0.10-0 
libxcb-shape0
libxcb-shm0
libxcb-xfixes0
libxcb-randr0
libxcb-image0
libfontconfig1
libgl1-mesa-glx
libxi6
libsm6
libxrender1
libpulse0
libxcomposite1
libxslt1.1
libsqlite3-0
libxcb-keysyms1
libxcb-xtest0
ibus
```