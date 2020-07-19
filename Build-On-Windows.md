## Build On Windows

Following is the instruction to build 64-bit new GTree version. The compiling environment is Visual Studio 2017(VS2017) with QT VS tools. Please select Tools > Extensions and Updates > Online to install or update Qt VS Tools.

### Prerequisites
+ Microsoft Visual Studio 2017 or later version - Free community version can be downloaded [here](https://download.visualstudio.microsoft.com/download/pr/dfb60031-5f2b-4236-a36b-25a0197459bc/789aa74d8838804c37e2d0ea484e5d9a4958bc5cc5d2f6132542f2b637b9c17d/vs_Community.exe).
+ [Qt5 source](https://download.qt.io/archive/qt/) - After download, click Tools Menu-->Extesions and Updates, search and install Qt VS Tools in Visual Studio. Restart Visual Studio and click Qt VS Tools --> Qt Options, and then add the path to the installed Qt 5.

![qtoption](https://github.com/GTreeSoftware/GTree/blob/master/images/qtoption.jpg)

+ Third-party libraries. [help](https://github.com/GTreeSoftware/GTree/wiki/Thirdparty-Library)

+ Windows SDK Kits. The GTree project introduces the latest Windows 10 SDK 10.0.17763.0. If user does not install this SDK version, Visual Studio will warn "stdio.h, io.h, et. al, not found". Please click Project-->Properties--->General-->Windows SDK Versions and set the installed SDK version.

### Acquire GTree Source
Click [here](https://github.com/GTreeSoftware/GTree/tree/master/Windows) for more details. 

### Open Project
Extract GTree source archieve and enter the project directory. Open GTree_vs2017.sln file and start environmental configuration. The environment is already configured to disk D by default.

If user install Qt 5 under new path, Visual Studio will inform that Qt library files cannot be found. Please right click on the "Solution GTree_VS2017" and click "Change solution's Qt version" to set the new Qt 5. 

### Windows compilation

1.Open GTree.sln in Visual Studio 2017

2.Change including path

   a.Open the properties of GTree project by short cut "alt + Enter"

   b.Change the default path to corresponding path.
![fig 1](https://github.com/tofukuai/GTree-figures/blob/master/figures/windows/1.png)

![fig 2](https://github.com/tofukuai/GTree-figures/blob/master/figures/windows/2.png)

3.Change linker path(similar to including path). 3rd libaries are the same as Linux version needs.

![fig 3](https://github.com/tofukuai/GTree-figures/blob/master/figures/windows/3.png)

4. Set build type as x64/Release. Click Build-->Build Solution to compile GTree.

5. If user introduce other version of libraries, please check Project Properties-->Linker-->Input->Additional Dependencies and change the name of imported library files.


### Make Portable Package [option]

User can run GTree from Visual Studio directly, but may fail to run GTree by open GTree.exe in Visual Studio x64/Release directory. The dynamic library files (.dll) are not put into the start-up directory. User can make a new directory and put GTree.exe and the corresponding dynamic library files (.dll) into the directory. Then user can open GTree.exe in the new directory directly, which is regard as the GTree portable package. As Conan provide static link library rather than dynamic library, some 3rd dymnamic library files are not in need. The corresponding dynamic library files required by latest GTree are:

1. VTK dynamic library files. I.e. they are located under D:\Library\VTK-8.2.0\library\release\bin\ .
2. Qt5Core.dll, Qt5Gui.dll, Qt5Widgets.dll. I.e. they are located under D:\Qt\Qt5.12.5\5.12.5\msvc2017_64\bin\
3. "platforms" directory. Please copy the entire directory into the start-up directory rather than copy the library files. I.e. It is located under D:\Qt\Qt5.12.5\5.12.5\msvc2017_64\plugins

**Note**:

1 Debug and release configuration requires corresponding 3rd link library files. i.e. there are Debug and Release modes when compiling VTK. Debug and Release link library files will be generated seperately. If configuring GTree Debug mode, please set path to VTK debug directory and fill corresponding debug link library files.

2 Conan downloads static library default. In older versions of GTree project, the hdf5 library is built as shared library. “H5_BUILT_AS_DYNAMIC_LIB” is added in Project->Properties->C/C++->Preprocessor->Preprocessor Definitions. If introduce the hdf5 library acquired by Conan, “H5_BUILT_AS_DYNAMIC_LIB” should be removed.
