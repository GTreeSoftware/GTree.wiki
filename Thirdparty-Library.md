## Third-party Library
We have introduced the _Conan_ package manager to acquire the third-party compilation library quickly. However, two large libraries, _Qt_ _5_ and _VTK_, are still not supported well. Thus these two libraries are installed using other ways.  *Note*: As static libraries are acquired by _Conan_ in default, the configuration of GTree project is changed from version 1.0.4
## Windows 

For Visual Studio 2017, all Debug/Release prebuilt binary packages, except _Qt_ _5_, can be downloaded from https://github.com/GTreeSoftware/GTree/releases/tag/1.0.4.1. The archive file is only 70 MB.


### Qt 5
_Qt_ _5_ is the cross-platform GUI framework applied in GTree. _Qt_ _5_ is free and open-source for community users and the _Qt_ community provides an official pre-built release for all platforms. So, We can download and install the Qt5 libraries freely. However, the compilation process of _Qt_ _5_  is too long and requires high-performance computer.
1. Install Visual studio 2017 or higher.
2. Go to http://download.qt.io/ and download _Qt_ _5_  installer, i.e. http://download.qt.io/official_releases/qt/5.12/5.12.5/qt-opensource-windows-x86-5.12.5.exe
3. Run _Qt_ _5_ installer and install _Qt_ _5_.
4. Tool menu -> Extensions and Updates, click Online button and search qt. Download and install Qt Visual Studio Tools. Restart Visual Studio.
5. Qt VS Tools menu->Qt Options, add the path of installed Qt. The target path is i.e. “D:\Qt\Qt5.12.5\5.12.5\msvc2017_64”.
6. Open GTree.sln. The _Qt_ _5_  compiling environment is configured automatically.

If user download newer _Qt_, please note that _VTk_ library files bind to the _Qt_ link library files. _VTK _needs to be rebuilt if uses different versions of _Qt_.

### VTK installation
The configuration of _VTK_ should be specified or _VTK_ will be not compatible with __Qt_ _5_._ The APIs of _VTK_ are changed frequently, thus the version of _VTK_ is specified as 8.2.0. 
1. Download _VTK_ 8.2.0 source from https://www.vtk.org/files/release/8.2/VTK-8.2.0.tar.gz.
2. Decompress the archive file to target directory, i.e. D:/VTK-source/. Make sub directory D:/VTK-source/build/, D:/VTK-source/library/debug and D:/VTK-source/library/release.
3. Download cmake from https://cmake.org/download/. Open cmake.
4. Set the source code directory and target directory in CMake. Set the CMake_Install_Prefix as D:/VTK-source/library/.
5. Click configure button and choose the default compiler. *Remember specifying the “optional platform for generator” as x64*. Click OK and wait.
6. Tick VTK_GROUP_QT. Ensure the VTK_RENDERING_BACKEND is Opengl2. The click configure button again.
7. Set the _Qt_ _5_ Dir. I.e. D:\Qt\Qt5.12.5\5.12.5\msvc2017_64\lib\cmake\Qt5. Then click configure button again. Wait.
8. If there is no configuration error, click Generate button. The VTK project is generated under D:/VTK-source/build/.
9. Go to D:/VTK-source/build/ and open VTK.sln. Click Build menu->Batch build. Just tick ALL_BUILD Debug/x64 and build. Wait.
10. If there is no errors, Click Build menu->Batch build. Just tick INSTALL Debug/x64 and build. Go to D:/VTK-source/library/ and move the generated directory into D:/VTK-source/library/debug.
11. Click Build menu->Batch build. Just tick ALL_BUILD Release/x64 and build. Wait.
12. If there is no errors, Click Build menu->Batch build. Just tick INSTALL Release/x64 and build. Go to D:/VTK-source/library/ and move the generated directory into D:/VTK-source/library/release.
13. User can move D:/VTK-source/library/ to any other directory for better management.

### Conan for other third-party libraries.
Except for _Qt_ _5_ and _VTK_, GTree requires _eigen3_, _libtiff_, _libsvm_, _hdf5_ and _zlib_. These libraries can be acquired by _Conan_, a C++ package manager.
1. Install Miniconda python3 from https://docs.conda.io/en/latest/miniconda.html.
2. Open anaconda powershell prompt and run command “pip install conan”.
3. Go to C:\Users\\[username]\\.conan directory and open conan.conf. Go to section [storage] and set the “path=./data” to any other directory for better management, i.e. D:/conan/.
4. Download the conanfile.txt from or save the following text as conanfile.txt:

```
[requires] 
hdf5/1.12.0 
libtiff/4.1.0 
eigen/3.3.7@conan/stable
libsvm/324 
zlib/1.2.11@conan/stable
```

5. Open anaconda powershell prompt and go to the directory which contains conanfile.txt. Run command “conan install .”. The corresponding release libraries will be acquired under the specified directory, i.e. D:/conan/. Go to D:/conan/ and copy the “include” and “lib” directory of corresponding library (I.e. D:\conan\hdf5\1.12.0\_\_\package\abcd6e0d515a4c4276ad2833f4c668012847788f\) to other directory for better Release package management.
6. [Optional, if need debug project] Open anaconda powershell prompt and go to the directory which contains conanfile.txt. Run command “conan install . –s build_type=Debug”. The corresponding debug libraries will be acquired under the specified directory, i.e. D:/conan/. Go to D:/conan/ and copy the “include” and “lib” directory of corresponding debug library to other directory for better Debug package management. Please note that debug and release packages should be saved in different directories.

### Other
1. _Conan_ downloads static library default. In older versions of GTree project, the _hdf5_ library is built as shared library. “H5_BUILT_AS_DYNAMIC_LIB” is added in Project->Properties->C/C++->Preprocessor->Preprocessor Definitions. In the latest version of GTree project, “H5_BUILT_AS_DYNAMIC_LIB” should be removed.
2. _Boost_, _PCL_, _GLOG_ libraries are removed from 1.0.4 version.
3. _Tree.hh_ can be downloaded from http://tree.phi-sci.com/.
4. _Inifile_ is a light-weight opensource library for reading and writing .ini files. [Download site](https://github.com/Winnerhust/inifile2). The license allows users to put source code directly into the project. In default, inifile source codes have been put in GTree project.

## Linux (continue)

### Libtiff 4
Libtiff provides support for the Tag Image File Format (TIFF), a widely used format for storing image data. TIFF supports 3D stack image storage, thus is the main image format introduced in GTree. [SRC](http://download.osgeo.org/libtiff/). We do not recomment users to compile libtiff themselves. For Windows vs 2017, user can get libtiff prebuilt binary package using NuGet. For ubuntu user, user can get libtiff prebuilt binary package by inputing:
`sudo apt-get update -y`

`sudo apt-get install -y libtiff5-dev`

### VTK 8
The Visualization Toolkit (VTK) is open source software for manipulating and displaying scientific data. [Download site](https://vtk.org/download/). The version of current VTK deployed in GTree project is 8.2. VTK open-source installation project is organised with CMAKE. The latest CMAKE is needed and used to configure the VTK installation project. Please read the manual and install document in VTK archive carefully. In our long experience of using VTK, there is few errors occured in VTK building and installation. 

#### Install OpenGL Dependency on Linux
OpenGL development dependencies are needed to install for compiling VTK on Linux. On CentOS, Run

`yum install -y mesa*`

`yum install -y freeglut*`

`yum install -y *GLEW*`

#### Install CMAKE3
Install latest cmake3 for compiling VTK. [Download Site](https://cmake.org/download/). On CentOS, Run: "sudo yum install cmake3"

#### Compiling VTK
Following the README in source directory. In building process, please note:
- In CMAKE configuration, please set "OpenGL backend" to "OpenGL 2"
- Tick "VTK_QT_Support", VTK bind to Qt. Newer VTK version is corresponding to newer Qt version.
- Tick "Build_Shared_Library".

Cmake may shows "Cannot Find Qt5Config.cmake". Find Qt5Config.cmake directory path (for example "/home/user/Qt5.12.8/5.12.8/gcc_64/lib/cmake/Qt5/") and fill in QT5_DIR column.