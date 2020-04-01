模板
---
# build.sh
```shell
#!/bin/sh 
buildPath="./build"  

if [ ! -d $buildPath ]; then  
    mkdir $buildPath
fi

cd $buildPath
cmake -DCMAKE_BUILD_TYPE=Debug ../
make 
cd ..
```
# CMakeLists.txt
```cmake
cmake_minimum_required(VERSION 3.0)
project(test_all)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")

set(SOURCE_FILES3
        main.cpp
        )

add_executable(test_all ${SOURCE_FILES3})
#TARGET_LINK_LIBRARIES(test_ins common lcm pthread ) 
TARGET_LINK_LIBRARIES(test_all GLU GL glut pthread)    
```

# main.cpp
```c++
#include <stdio.h>
#include <pthread.h>
#include <GL/glut.h>


int main(int argc,char *argv)
{
    int i = 0;
    
    return 0;
}

```