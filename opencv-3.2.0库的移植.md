## 移植opencv-3.2.0到开发板

[opencv-3.2.0](https://github.com/15903016222/opencv/tree/porting_opencv_arm)

```sh
移植opencv到arm平台
使用cmake-gui
取消BUILD_TEST 选项
选择BUILD_PNG  选项
取消BUILD_PERF_TEST 选项
abs函数的重载，需要将abs()函数，替换成fabs()函数 /tmp/opencv/modules/imgproc/src/drawing.cpp +1026
取消BUILD_opencv_apps 选项
CMAKE_EXE_*_FLAGS=-lpthread -lrt -ldl
BUILD_opencv_world
```
注意： 在编译过程中，如果缺少什么库，则需要手动指定库

创建 [atomic.cxx](https://github.com/15903016222/opencv/blob/porting_opencv_arm/atomic.cxx)
创建 [atomic.h](https://github.com/15903016222/opencv/blob/porting_opencv_arm/atomic.h)

```sh
arm-none-linux-gnueabi-g++ atomic.cxx -lgcc -fPIC -shared -o libatomic.so
然后将libatomic.so 放入编译器的lib路径下
    将atomic.h放入编译器的include的路径下
```
编译:可执行程序的命令 或者 [编译脚本](https://github.com/15903016222/iTop-4412-develop/blob/master/build.sh)
```sh
arm-none-linux-gnueabi-g++ main.cpp -o main -lpthread -lrt -ldl -lopencv_world
```
