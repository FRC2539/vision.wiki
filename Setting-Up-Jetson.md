The Jetson TX1 is a powerful video processing platform, but it requires some configuration to be usable for FRC.

## Installing Jetpack

[Jetson TX1 Guide from the Zebracorns](https://docs.google.com/document/d/13AoeIFF3kKoX3-IzGBw2naoREyNXJA3SDAEPcFOD_VM)  

### Notes:
1. There is a black USB drive at the build site with Ubuntu 14.04. You can live-boot it on any computer. The Jetpack is already downloaded on a external hard drive that is in the programmers' tote. You can run it from there.
2. The USB hard drive will automount to `/media/external`.
3. `cd /media/external/Downloads/`
4. `./JetPack-L4T-3.0-linux-x64.run`
5. Once the process is complete, connect the Jetson to the internet and update it with the following commands:  
   `sudo apt-get update`  
   `sudo apt-get upgrade`


## Installing OpenCV

[OpenCV on Jetson](https://docs.opencv.org/3.2.0/d6/d15/tutorial_building_tegra_cuda.html)

### Notes:
1. The most recent tag that we know works is 3.4.0. Use that instead of 3.1.0 in the guide.
2. Make sure you install the python packages, including `python3`, plus `cmake` and `python3-pip`
3. The CMake command should be:  
  ``
  cmake -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=/usr -DBUILD_PNG=OFF -DBUILD_TIFF=OFF -DBUILD_TBB=OFF -DBUILD_JPEG=OFF -DBUILD_JASPER=OFF -DBUILD_ZLIB=OFF -DBUILD_EXAMPLES=ON -DBUILD_opencv_java=OFF -DBUILD_opencv_python2=ON -DBUILD_opencv_python3=ON -DENABLE_PRECOMPILED_HEADERS=OFF -DWITH_OPENCL=OFF -DWITH_OPENMP=OFF -DWITH_FFMPEG=ON -DWITH_GSTREAMER=OFF -DWITH_GSTREAMER_0_10=OFF -DWITH_CUDA=ON -DWITH_GTK=ON -DWITH_VTK=OFF -DWITH_TBB=ON -DWITH_1394=OFF -DWITH_OPENEXR=OFF -DCUDA_TOOLKIT_ROOT_DIR=/usr/local/cuda-8.0 -DCUDA_ARCH_BIN=5.3 -DCUDA_ARCH_PTX="" -DINSTALL_C_EXAMPLES=ON -DINSTALL_TESTS=OFF -DOPENCV_TEST_DATA_PATH=../opencv_extra/testdata ../opencv
  ``

## Installing our vision program

1. Install the requirements for our program:  
  `sudo pip3 install pybind11 robotpy-cscore`
2. Clone our repository  
  `git clone https://github.com/FRC2539/vision.git`
3. Connect a webcam and test the program with `python3 robovision.py`