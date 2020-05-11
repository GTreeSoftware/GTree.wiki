## Build On Linux
The environment of the tutorial is CentOS 7, GCC 7

### Install newer GCC 
Run:

`sudo yum install centos-release-scl`

`sudo yum install devtoolset-7` #Install GCC 7

`scl enable devtoolset-7 bash`

Edit ~/.bashrc and add: source /opt/rh/devtoolset-7/enable

### Open Project
Extract GTree source archieve and enter the project directory. Use QtCreator to open "GTree.pro" file. "GTree.pro" file is the project file the same as ".sln" file for visual studio. Open and edit "GTree.pro" file. Set INCLUDE_PATH and LIBS to your library path. Configure other project setting following QtCreator tutorial and then click build.

![snapshot](https://github.com/GTreeSoftware/GTree/blob/master/Linux/20200511114817.png)


## FAQ
#### Q: libjpeg.so.8: cannot open shared object file: No such file or directory

A: Run "sudo yum -y install libjpeg libjpeg-devel". If the installed version is not 8, follow the subsequent steps:
Download jpeg8.zip from http://www.ijg.org/files/. Extract and enter the source directory. Please read the "install.txt" file. If showing "bash: ./configure: /bin/sh^M: error", run "sed -i 's/\r$//' ./*". 

`./configure`

`make`

`make test`

`make install`

Edit ./run_local.sh in GTree directory:

export LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:./:/usr/local/lib

export  HDF5_DISABLE_VERSION_CHECK=1

./GTree

#### Q: `GLIBC_2.18' not found 
A: The reason is that some library files are compiled using different GCC version. User can copy all .so file in GTree_linux.zip to the binary directory.

#### Q:Error while loading shared libraries: libnvidia-tls.so.384.130
A: If the GPU brand of user's computer is NVidia, please install NVidia GPU driver version 384. 
