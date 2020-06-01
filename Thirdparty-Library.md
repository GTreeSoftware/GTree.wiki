## Third-party Library
The dependencies of GTree include: Qt 5, Eigen 3, libsvm, hdf5 1.10, tree.hh, libtiff 4, glog, inifile, VTK 8. Most of them are not need to be pre-compiled to generate link library files. 
### Qt 5
Qt 5 is the cross-platform GUI framework for GTree. Qt 5 is free and open-source for community users. 
Official Qt 5 installer download site is [here](http://download.qt.io/). The postfix of windows installer is .exe and that of the linux installer is .run. The installer provides pre-built binary package directly.

The latest released GTree deploys Qt 5.11. Recently Qt 5.11 installer has been removed. Users can download Qt 5.11 from baidu netdisk mirror: https://pan.baidu.com/s/11te5382rFt4E7bMsjNGCEw code: zsdq.

If user download newer Qt, please note that VTk library files bind to the Qt link library files. VTK is need to be rebuilt if use different version of Qt.

### Eigen 3
Eigen 3 is a famous C++ template library for linear algebra. Due to the C++ template technique, Eigen 3 just includes header files. There is no need to compile to generate link library files. User can download Eigen 3 [here](http://eigen.tuxfamily.org/index.php?title=Main_Page).

### libsvm
libsvm is a famous support vector machine computing library. [Download site](https://www.csie.ntu.edu.tw/~cjlin/libsvm/). Offcial site provide windows pre-built binary package. User can put svm.cpp into the project directly without pre-compiling libsvm.lib, if under authorization. That also works well.

### HDF5
HDF5 is a kind of scientific data format standard which makes possible the management of extremely large and complex data collections.[Download Site](https://support.hdfgroup.org/ftp/HDF5/releases/). User can download our pre-built binary package compiled on VS2017: https://pan.baidu.com/s/1hFHMdUsrR_KgeOyxrufo0g code: pviw 

### tree.hh
The tree.hh library for C++ provides an STL-like container class for n-ary trees, templated over the data stored at the nodes.[Download Site](http://tree.phi-sci.com/). Owing to C++ template technique, tree.hh just includes header files. Defaultly tree.hh has been import to C++ project directly.

### Libtiff 4
Libtiff provides support for the Tag Image File Format (TIFF), a widely used format for storing image data. TIFF supports 3D stack image storage, thus is the main image format introduced in GTree. [SRC](http://download.osgeo.org/libtiff/). We do not recomment users to compile libtiff themselves. For Windows vs 2017, user can get libtiff prebuilt binary package using NuGet. For ubuntu user, user can get libtiff prebuilt binary package by inputing:
`sudo apt-get update -y`

`sudo apt-get install -y libtiff5-dev`

### Glog
Glog is the C++ implementation of the Google logging module.[Download Site](https://github.com/google/glog). For ordinary user, logging module is useless. User can comment the code lines in GTree which start with prefix "google::" or "LOG(". If do so, Glog can be removed from the project.

### Inifile
Inifile is a light-weight opensource library for reading and writing .ini files. [Download site](https://github.com/Winnerhust/inifile2). The license allows users to put source code directly into the project. Defaultly, inifile source codes have been put in GTree project.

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