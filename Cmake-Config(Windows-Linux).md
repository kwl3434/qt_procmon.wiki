Cmake Config!!

## Linux(Ubuntu)
```
$ sudo apt-get update
$ sudo apt-get install cmake
$ cmake --version

cmake version 3.5.1
CMake suite maintained and supported by Kitware (kitware.com/cmake).

# apt-get install ninja-build
```
### CMakeList Tree
```
...
└── Src
    ├── build_all_Debug.sh
    ├── build_all_Release.sh
    ├── CMakeLists.txt
    └── helloworld
        ├── CMakeLists.txt
        ├── helloworld_Debug.sh
        ├── helloworld_Release.sh
        └── qt-main.cpp
```



## Windows
Add to Windows PATH Environment
```
C:\Qt\5.14.2\msvc2017_64\bin
C:\Qt\5.14.2\msvc2017\bin
```