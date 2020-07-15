## Build On Windows

Following is the instruction to build 64-bit new GTree version. The compiling environment is Visual Studio 2017(VS2017) with QT VS tools. Please select Tools > Extensions and Updates > Online to install or update Qt VS Tools.

### Prerequisites
+ Microsoft Visual Studio 2017 or later version - Free community version can be downloaded [here](https://download.visualstudio.microsoft.com/download/pr/dfb60031-5f2b-4236-a36b-25a0197459bc/789aa74d8838804c37e2d0ea484e5d9a4958bc5cc5d2f6132542f2b637b9c17d/vs_Community.exe).
+ [Qt5 source](https://download.qt.io/archive/qt/) - After download, [configure the environment](https://blog.csdn.net/yxy244/article/details/94971602?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522158908809219725256753921%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=158908809219725256753921&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~baidu_landing_v2~default-2-94971602.nonecase&utm_term=VS2017+Qt).
+ Third-party libraries. [help](https://github.com/GTreeSoftware/GTree/wiki/Thirdparty-Library)

### Acquire GTree Source
Click [here](https://github.com/GTreeSoftware/GTree/tree/master/Windows) for more details. 

### Open Project
Extract GTree source archieve and enter the project directory. Open GTree_vs2017.sln file and start environmental configuration. The environment is already configured to disk D by default.

Windows compilation

1.Open GTree.sln in Visual Studio 2017

2.Change including path

   a.Open the properties of GTree project by short cut "alt + Enter"

   b.Change the default path to corresponding path.
![fig 1](https://github.com/tofukuai/GTree-figures/blob/master/figures/windows/1.png)

![fig 2](https://github.com/tofukuai/GTree-figures/blob/master/figures/windows/2.png)

3.Change linker path(similar to including path)

![fig 3](https://github.com/tofukuai/GTree-figures/blob/master/figures/windows/3.png)

4.Just compile in x64 compilation mode.

5.3rd libaries are the same as Linux version needs.

**Note**:

1 Debug and release configuration requires corresponding 3rd link library files. i.e. there are Debug and Release modes when compiling VTK. Debug and Release link library files will be generated seperately. If configuring GTree Debug mode, please set path to VTK debug directory and fill corresponding debug link library files.

2 Conan downloads static library default. In older versions of GTree project, the hdf5 library is built as shared library. “H5_BUILT_AS_DYNAMIC_LIB” is added in Project->Properties->C/C++->Preprocessor->Preprocessor Definitions. If introduce the hdf5 library acquired by Conan, “H5_BUILT_AS_DYNAMIC_LIB” should be removed.
