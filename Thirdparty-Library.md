## Third-party Library
We have introduced the _Conan_ package manager to acquire the third-party compilation library quickly. However, two large libraries, _Qt_ _5_ and _VTK_, are still not supported well. Thus these two libraries are installed using other ways.  *Note*: As static libraries are acquired by _Conan_ in default, the configuration of GTree project is changed from version 1.0.4

For Visual Studio 2017, most of Debug/Release prebuilt binary packages, including VTK, except _Qt_ _5_, can be downloaded from https://github.com/GTreeSoftware/GTree/releases/tag/1.0.4.1 . The archive file is only 70 MB.

For Ubuntu 16.04 or higher, GCC 8.4, most of Debug/Release prebuilt binary packages, including VTK, except _Qt_ _5_, can be downloaded from https://github.com/GTreeSoftware/GTree/releases/tag/1.0.4.2 . The archive file is about 195 MB.

User can also install Qt 5, build VTk, and use Conan to acquire third-party libraries themselves by following the instruction. 

## Windows 

### Qt 5 Installation
_Qt_ _5_ is the cross-platform GUI framework applied in GTree. _Qt_ _5_ is free and open-source for community users and the _Qt_ community provides an official pre-built release for all platforms. So, We can download and install the Qt5 libraries freely. However, the compilation process of _Qt_ _5_  is too long and requires a high-performance computer.
1. Install Visual Studio 2017 or higher.
2. Go to http://download.qt.io/ and download _Qt_ _5_  installer, i.e. http://download.qt.io/official_releases/qt/5.12/5.12.5/qt-opensource-windows-x86-5.12.5.exe
3. Run _Qt_ _5_ installer and install _Qt_ _5_.
4. Tool menu -> Extensions and Updates, click the "Online" button and search qt. Download and install _Qt_ Visual Studio Tools. Restart Visual Studio.
5. _Qt_ VS Tools menu->Qt Options, add the path of installed _Qt_. The target path is i.e. “D:\Qt\Qt5.12.5\5.12.5\msvc2017_64”.
6. Open GTree.sln. The _Qt_ _5_  compiling environment is configured automatically.

If user downloads newer _Qt_, please note that _VTk_ library files bind to the _Qt_ link library files. _VTK _needs to be rebuilt if uses different versions of _Qt_.

### VTK Installation
The configuration of _VTK_ should be specified or _VTK_ will be not compatible with __Qt_ _5_._ The APIs of _VTK_ are changed frequently, thus the version of _VTK_ is specified as 8.2.0. 
1. Download _VTK_ 8.2.0 source from https://www.vtk.org/files/release/8.2/VTK-8.2.0.tar.gz.
2. Decompress the archive file to target directory, i.e. D:/VTK-source/VTK-8.2.0. Make a subdirectory D:/VTK-source/VTK-8.2.0/build/, D:/VTK-source/VTK-8.2.0/library/debug and D:/VTK-source/VTK-8.2.0/library/release.
3. Download _CMake_ from https://cmake.org/download/. Open the _CMake_.
4. Set the source code directory and target directory in _CMake_. 
5. Click the configure button and choose the default compiler. *Remember specifying the “optional platform for generator” as x64*. Click OK and wait. Click the configure button.
6. Set the CMake_Install_Prefix as D:/VTK-source/VTK-8.2.0/library/. **Enable VTK_GROUP_QT**. Ensure the VTK_RENDERING_BACKEND is _Opengl2_. Then click the configure button again.

![cmake-vtk-win-config](https://github.com/GTreeSoftware/GTree/blob/master/images/cmake-vtk-config.jpg)

7. Set the _Qt_ _5_ Dir. I.e. D:\Qt\Qt5.12.5\5.12.5\msvc2017_64\lib\cmake\Qt5. Then click the configure button again. Wait.
8. If there is no configuration error, click the _Generate_ button. The _VTK_ project is generated under D:/VTK-source/build/.
9. Go to D:/VTK-source/VTK-8.2.0/build/ and open VTK.sln. Click Build menu->Batch build. Just tick ALL_BUILD Debug/x64 and build. Wait.
10. If there are no errors, Click Build menu->Batch build. Just tick INSTALL Debug/x64 and build. Go to D:/VTK-source/library/ and move the generated directory into D:/VTK-source/VTK-8.2.0/library/debug.
11. Click Build menu->Batch build. Just tick ALL_BUILD Release/x64 and build. Wait.
12. If there is no errors, Click Build menu->Batch build. Just tick INSTALL Release/x64 and build. Go to D:/VTK-source/VTK-8.2.0/library/ and move the generated directory into D:/VTK-source/VTK-8.2.0/library/release.
13. [Optional, if need debug project] Click Build menu->Batch build. Just tick ALL_BUILD Debug/x64 and build. Wait. If there is no errors, Click Build menu->Batch build. Just tick INSTALL Debug/x64 and build. Go to D:/VTK-source/VTK-8.2.0/library/ and move the generated directory into D:/VTK-source/VTK-8.2.0/library/debug.
14. Users can move D:/VTK-source/VTK-8.2.0/library/ to any other directory for better management.

### Conan for other third-party libraries
Except for _Qt_ _5_ and _VTK_, GTree requires _eigen3_, _libtiff_, _libsvm_, _hdf5_ and _zlib_. These libraries can be acquired by _Conan_, a C++ package manager.
1. Install Anaconda/Miniconda python3 from https://docs.conda.io/en/latest/miniconda.html.
2. Open anaconda powershell prompt and run the command “pip install conan”.
3. Go to C:\Users\\[username]\\.conan directory and open conan.conf. Go to section [storage] and set the “path=./data” to any other directory for better management, i.e. D:/conan/.
4. Download the conanfile.txt from https://github.com/GTreeSoftware/GTree/tree/master/conan/windows or save the following text as conanfile.txt:

```
[requires] 
hdf5/1.12.0 
libtiff/4.1.0 
eigen/3.3.7@conan/stable
libsvm/324 
zlib/1.2.11@conan/stable
```

5. Open anaconda powershell prompt and go to the directory which contains conanfile.txt. Run the command "conan install ." Please note there is a dot after "install" in the command. The corresponding release libraries will be acquired under the specified directory, i.e. D:/conan/. Go to D:/conan/ and copy the “include” and “lib” directory of corresponding library (I.e. D:\conan\hdf5\1.12.0\_\_\package\abcd6e0d515a4c4276ad2833f4c668012847788f\) to other directory for better Release package management, like the following figure.

![WinLibrary](https://github.com/GTreeSoftware/GTree/blob/master/images/WinLibrary.jpg)

6. [Optional, if need debug project] Open anaconda powershell prompt and go to the directory which contains conanfile.txt. Run the command “conan install . –s build_type=Debug”. The corresponding debug libraries will be acquired under the specified directory, i.e. D:/conan/. Go to D:/conan/ and copy the “include” and “lib” directory of the corresponding debug library to other directory for better Debug package management. Please note that debug and release packages should be saved in different directories.

### Other
1. _Conan_ downloads static library default. In older versions of GTree project, the _hdf5_ library is built as the shared library. “H5_BUILT_AS_DYNAMIC_LIB” is added in Project->Properties->C/C++->Preprocessor->Preprocessor Definitions. In the latest version of GTree project, “H5_BUILT_AS_DYNAMIC_LIB” should be removed.
2. _Boost_, _PCL_, _GLOG_ libraries are removed from 1.0.4 version.
3. _Tree.hh_ can be downloaded from http://tree.phi-sci.com/.
4. _Inifile_ is a light-weight opensource library for reading and writing .ini files. [Download site](https://github.com/Winnerhust/inifile2). The license allows users to put source code directly into the project. In default, inifile source codes have been put in GTree project.

## Linux 

#### Install OpenGL Dependency on Linux
OpenGL development dependencies are needed to install for compiling _VTK_ on Linux. On CentOS, Run

`yum install -y mesa*`

`yum install -y freeglut*`

`yum install -y *GLEW*`


We have introduced the _Conan_ package manager to acquire the third-party compilation library quickly. However, two large libraries, _Qt_ _5_ and _ VTK_, are still not supported well. Thus these two libraries are installed using other ways.

### GCC
Our environment is Ubuntu, GCC 8.4. Indeed GCC above 5.4 version is also OK.

### Qt5 Installation
_Qt _community provides official pre-built releases for all platforms. We just need to download and install the _Qt_ _5_ libraries. The compilation process of _Qt_ _5_ is too long and requires high-performance computers.

1. Go to http://download.qt.io/ and download _Qt_ _5_ installer, i.e. http://download.qt.io/official_releases/qt/5.12/5.12.5/qt-opensource-windows-x86-5.12.5.run
2. Open a terminal and go to the directory contains _Qt_ _5_ installer. Run the command “chmod 777 qt-opensource-windows-x86-5.12.5.run” and “./ qt-opensource-windows-x86-5.12.5.run” to install Qt5. Qt5 is installed under user home directory, i.e. /home/super/Qt5.12.5/. The _Qt_ Creator is also installed along with _Qt_ _5_ library.
3. Run QtCreator. Open project file named GTree.pro. Use the default configuration to re-configure the GTree project.
4. Edit GTree.pro and set the current header/library files directories.

### VTK Installation
The configuration of _VTK_ should be specified or _VTK_ will be not compatible with Qt5. The APIs of _VTK_ are changed frequently, thus the version of _VTK_ is specified as 8.2.0. Please note that there are many differences between the building process of Windows and Linux.
1. Download _VTK_ 8.2.0 source from https://www.vtk.org/files/release/8.2/VTK-8.2.0.tar.gz.
2. Decompress the archive file to the target directory, i.e. ~/VTK-source/VTK-8.2.0/. **Make a subdirectory ~/VTK-source/VTK-8.2.0/build/, ~/VTK-source/VTK-8.2.0/library/debug and ~/VTK-source/VTK-8.2.0/library/release**.
3. Install _CMake_ by running command “sudo apt install cmake”. User can also download and install _CMake_ from https://cmake.org/download/. 
4. Open a terminal and **go to "~/VTK-source/VTK-8.2.0/build/ "**. Run the command “ccmake ..”. Note the command is _ccmake_ rather than _cmake_.
5. Set the CMAKE_BUILD_TYPE as Release. [Recommend] Set the CMAKE_INSTALL_PREFIX as ~/VTK-source/VTK-8.2.0/library/. **Enable VTK_GROUP_QT**. Ensure the VTK_RENDERING_BACKEND is Opengl2. Press the "c" button to configure.
6. Set the _Qt_ _5__Dir. I.e. ~\Qt5.12.5\5.12.5\gcc_64\lib\cmake\Qt5. Please donot refer to the Qt 5 library of Anaconda/Miniconda. Then Press "c" button to configure again. Wait.
7. If there is no configuration error, Press the "g" button to generate the VTK project. The _VTK_ project is generated under ~/VTK-source/VTK-8.2.0/build/.
8. Go to ~/VTK-source/VTK-8.2.0/build/ and run the command “make”. If there is no error, run the command “make install”.
9. Go to ~/VTK-source/VTK-8.2.0/library/ and move the generated directory into ~/VTK-source/VTK-8.2.0/library/release/.
10. [optional, if need Debug] Open a terminal and go to "~/VTK-source/VTK-8.2.0/build/". Run the command “ccmake ..”. Note the command is _ccmake_ rather than _cmake_. **Set the CMAKE_BUILD_TYPE as Debug**. The following steps are the same as steps 5-9. Go to ~/VTK-source/VTK-8.2.0/library/ and move the generated directory into ~/VTK-source/VTK-8.2.0/library/debug/.
11. Users can move ~/VTK-source/VTK-8.2.0/library/ to any other directory for better management.

**Note**: If showing "CMake Error, X11_Xt_LIB could not be found.  Required for VTK", run command "sudo apt-get install libxt-dev"

## Conan for other third-party libraries
Except for _Qt_ _5_ and _VTK_, GTree requires _eigen3_, _libtiff_, _libsvm_, _hdf5_, _tree.hh_ and _zlib_. These libraries can be acquired by _Conan_, a C++ package manager. The  _libtiff_ and _hdf5_ are acquired by Conan on Linux and rely on other dependencies: _xz_utils_, _libwebp_, _libjpeg_, _jbig_. These libraries will be downloaded by Conan automatically.  
1. Install Miniconda python3 from https://docs.conda.io/en/latest/miniconda.html.
2. Open a terminal and run the command “pip install conan”.
3. Go to ~/.conan directory and edit conan.conf. Go to section [storage] and set the “path=./data” to any other directory for better management, i.e. ~/conan/.
4. Download the _conanfile.txt_ from https://github.com/GTreeSoftware/GTree/tree/master/conan/linux or save the following text as conanfile.txt. **Note**: The version of _libtiff_ is 4.0.9 instead of 4.1.0. There are several bugs in _libtiff_ 4.1.0 Linux version.
```
[requires]
hdf5/1.12.0
libtiff/4.0.9@bincrafters/stable
eigen/3.3.7@conan/stable
libsvm/324
zlib/1.2.11@conan/stable
 ```
5. Open a terminal and go to the directory which contains _conanfile.txt_. Run the command "conan install ." Please note there is a dot after "install" in the command. The corresponding release libraries will be acquired under the specified directory, i.e. ~/conan/. Go to ~/conan/ and copy the “include” and “lib” directory of corresponding library (I.e. ~/conan/hdf5/1.12.0/_/_/package/abcd6e0d515a4c4276ad2833f4c668012847788f/) to other directory for better management, like the following figure. Note that Qt 5 is installed in its specific directory before and no need to change its path.

![library1](https://github.com/GTreeSoftware/GTree/blob/master/images/LibraryDirectory1.jpg)

![Library2](https://github.com/GTreeSoftware/GTree/blob/master/images/LibraryDirectory2.jpg)


6. [Optional, if need Debug] Open a terminal and go to the directory which contains _conanfile.txt_. Run the command “conan install . –s build_type=Debug”. The corresponding debug libraries will be acquired under the specified directory, i.e. ~/conan/. Go to ~/conan/ and copy the “include” and “lib” directory of the corresponding library to other directory for better Debug management.

### Other
1. _Boost_, _PCL_, _GLOG_ libraries are removed.
2. _Tree.hh_ can be downloaded from http://tree.phi-sci.com/.
3. _Inifile_ is a light-weight opensource library for reading and writing .ini files. [Download site](https://github.com/Winnerhust/inifile2). The license allows users to put source code directly into the project. In default, _inifile_ source codes have been put in GTree project.
