## TDat
TDat is a type of big data format for neuron image. We have not acquire the full authorization to generate TDat data. Now GTree can only read TDat data. Please contact 1109220518@qq.com.

#### TDat creator
TDat creator is easy to use. 

1.Edit configuration file "para_for_creat.dat":

E:/CropImg_mostd/SRC // 2D tiff image source director

E:/CropImg_mostd/Dest // TDat save director

TEST2.mostd // TDat metadata

1 //x resolution

1 //y resolution

1 //z resolution

2 // data type, 1: 8bit tiff; 2: 16bit tiff

1 //image block size is 512x512x512

src path //just comment text

dst path //just comment text

TDat name //just comment text

rez_x //just comment text

rez_y //just comment text

rez_z //just comment text

image type //just comment text

block type //just comment text

2. Open command line prompt and enter TDat creator execute directory. Input execute file name and enter. Just wait.

3. TDat creator is based on OpenMP. The generating speed will be improved after equiping with high speed CPU, SSD/RAID.

4. The TDat creator can be run on PC(windows) and distributed computing system(linux).


1. Y. Li, H. Gong, X. Yang, J. Yuan, T. Jiang, X. Li, Q. Sun, D. Zhu, Z. Wang, Q. Luo, A. Li, TDat: An Efficient Platform for Processing Petabyte-Scale Whole-Brain Volumetric Images, Frontiers in Neural Circuits, 11 (2017) 51.