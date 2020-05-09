## Third-party Library
The dependencies of GTree include: Qt 5, Eigen 3, libsvm, hdf5 1.10, tree 3.7, libtiff 4, glog, VTK 8, inifile.
### Qt 5
Qt 5 is the cross-platform GUI framework for GTree. Qt 5 is free and open-source for community users. 
Official Qt 5 installer download site is [here](http://download.qt.io/). The postfix of windows installer is .exe and that of the linux installer is .run. The installer provides pre-built binary package directly.

The latest released GTree deploys Qt 5.11. Recently Qt 5.11 installer has been removed. Users can download Qt 5.11 from baidu netdisk mirror: https://pan.baidu.com/s/11te5382rFt4E7bMsjNGCEw code: zsdq.

If user download newer Qt, please note that VTk library files bind to the Qt link library files. VTK is need to be rebuilt using different version of Qt.

### Eigen 3
Eigen 3 is a famous C++ template library for linear algebra. Due to the C++ template technique, Eigen 3 just includes header files. There is no need to compile to generate link library files. User can download Eigen 3 [here](http://eigen.tuxfamily.org/index.php?title=Main_Page).

### libsvm
libsvm is a famous support vector machine computing library. [Download site](https://www.csie.ntu.edu.tw/~cjlin/libsvm/). Offcial site provide windows pre-built binary package.

### HDF5
HDF5 is a kind of scientific data format standard which makes possible the management of extremely large and complex data collections.[Download Site](https://support.hdfgroup.org/ftp/HDF5/releases/). User can download our pre-built binary package compiled on VS2017: https://pan.baidu.com/s/1hFHMdUsrR_KgeOyxrufo0g code: pviw 

### tree 3.7