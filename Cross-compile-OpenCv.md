## 1. Required packages:
- Git
- CMake
- gcc-arm-linux-gnueabihf
## 2. Get OpenCv source code:
 - Clone OpenCV repository <BR>
> git clone https://github.com/opencv/opencv <BR>
 - Get the release version (for example version 4.0.0) <BR>
> git checkout 4.0.0
## 3. Compile
 - Go to linux platform location <BR>
> cd ~/opencv/platform/linux <BR>
 - Create build location <BR>
> mkdir build_hardfp <BR>
> cd build_hardfp <BR>
 - Run cmake with specific parameters <BR>
> cmake -DENABLE_NEON=ON -DCMAKE_TOOLCHAIN_FILE=../arm-gnueabi.toolchain.cmake ../../..
 - Build opencv
> make <BR>
> make install
### 4. Copy compiled OpenCv libs to BBB
> scp ~/opencv/platforms/linux/build_hardfp/lib debian@\<BBB ip address\>:/usr/local/lib

### References:
https://docs.opencv.org/3.4/d0/d76/tutorial_arm_crosscompile_with_cmake.html