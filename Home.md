# Welcome to the GTree wiki!

## Introduction
Global Tree Reconstruction System (GTree) is a fast, cross-platform (Windows, Linux) and freely available neuronal image visualization & analysis software for neuroscience academic research. GTree can reconstruct neuronal population from a single image or TB-size brain-wide image stacks precisely. GTree is also a powerful integrated software including soma localization, automatic/manual neuron tracing, neurite shape reconstruction, and manual revision functions, etc. A laptop and a mobile hard disk with the capacity of tens of TBs are only required in the brain-wide reconstruction with GTree.

The detailed installation and usage instructions can be found in Wiki. For any questions, feedback and comments in the usage of GTree, please contact the authors. (Github project collaborators' Email addresses are valid)

## How to Run GTree

### Prerequisite
1. On Windows and Linux, please install the latest GPU driver software according to the user's GPU model. Discrete GPU is required by GTree for 3D volume image rendering. The system requirement can be found on https://github.com/GTreeSoftware/GTree/wiki/System-Requirement .
2. Download GTree executable package from https://github.com/GTreeSoftware/GTree/releases . The corresponding packages are named as "GTree_Linux_Portable_XXX" and "GTree_Windows_Portable_XXX"

### Windows
1. Install **Microsoft VC++ 2017 x64 redistribution is installed**. **Microsoft VC++ 2017 x64 redistribution** can be downloaded from https://support.microsoft.com/en-us/help/2977003/the-latest-supported-visual-c-downloads. We also provide the corresponding VC++ runtime installer "vcredist_msvc2017_x64.exe" in GTree windows release archive file above 1.0.4 version (i.e. https://github.com/GTreeSoftware/GTree/releases/tag/1.0.4.3). If the error still occurs, install VC++ 2008-2019 together. This package is also important for Windows programs such as 3D game, Autocad, 3Ds-Max, et al.

2. Just double click GTree.exe and open GTree.

### Linux
1. Install the corresponding GPU driver on the user's computer. Run command "glxinfo | grep OpenGL" to check whether GPU driver is installed correctly. 
2. Go to GTree directory, open terminal and run "sh ./run_local.sh". 
3. If showing "GTree: permission denied", please run the command "sudo chmod 777 ./GTree" to acquire the executable permission. 

The GTree has passed test on Ubuntu 16.04 and 18.04. The minimum GLIBC (C base Runtime library of Linux) version is 2.23, refering to Ubuntu 16.04.

### Note for SWC
In GTree, one SWC file can just store one neuron. This strategy is helpful for the subsequent analysis. If one SWC file includes multiple neurons, It will cause problems in GTree. We provide python script to split the SWC file into multiple SWC files which just include one neuron. It can be downloaded on https://github.com/GTreeSoftware/GTree/tree/master/ReorganizeSWC. More information can be found on https://github.com/GTreeSoftware/GTree/wiki/Tree-Structure.

### FAQ
Please turn to https://github.com/GTreeSoftware/GTree/wiki/FAQ for more information.

## License
GTree used Revised MIT LICENSE for academic research.

## Technique Help
263699527@qq.com
690110954@qq.com
1063008382@qq.com

## Authorization Contact
zhou_hang@hust.edu.cn 
quantingwei@hust.edu.cn

## Discussion Forums
* [Help Discussion Forum](https://www.nitrc.org/forum/?group_id=1442)
* [Bug Tracking](https://www.nitrc.org/tracker/?group_id=1442)
* [Feature Request](https://www.nitrc.org/tracker/?group_id=1442)

