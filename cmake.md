一个简单的
---
```cmake
cmake_minimum_required(VERSION 3.0)
project(test_all)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")

set(SOURCE_FILES3
        main.cpp
        hd_util.cpp
        mysqlHelper.cpp
        )


SET(EXECUTABLE_OUTPUT_PATH ${PROJECT_BINARY_DIR}/../bin)

link_directories(${PROJECT_SOURCE_DIR}/bin) #添加动态连接库的路径
include_directories("./include")
include_directories("/usr/include/mysql")
set(libs
        -lhdmap_sdk
        -L/usr/lib/x86_64-linux-gnu
        -lmysqlclient -lpthread -lz -lm -lrt -lssl -lcrypto -ldl

)

add_executable(test_all ${SOURCE_FILES3})
TARGET_LINK_LIBRARIES(test_all ${libs}) 
```



复杂一些
----
```cmake
cmake_minimum_required(VERSION 3.0)
project(test_all)

set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")

SET(EXECUTABLE_OUTPUT_PATH ${PROJECT_BINARY_DIR}/bin)
SET(LIBRARY_OUTPUT_PATH ${PROJECT_BINARY_DIR}/lib )

include_directories(common)#包含目录

add_subdirectory(common)
add_subdirectory(uranus)
add_subdirectory(gps)
```

---
```cmake
cmake_minimum_required(VERSION 3.0)
project(test_common)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")
ADD_LIBRARY(common STATIC UART.cpp
        LCMHelper.cpp
        util.cpp)
```

---
```cmake
cmake_minimum_required(VERSION 3.0)
project(test_can)
set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -std=c++11")
set(SOURCE_FILES3
        main_can.cpp
        Can.cpp Can.h
        LightSignal.c
        )

add_executable(test_can ${SOURCE_FILES3})
TARGET_LINK_LIBRARIES(test_can lcm pthread common)
```
