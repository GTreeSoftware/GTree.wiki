# Trace local neuronal population
---
GTree trace module automatically provides the initial reconstruction of the local neuronal population, and then the user can edit the reconstruction result under the edit module(see [User Manual](https://github.com/GTreeSoftware/GTree/blob/master/GTree_UserGuide_20191225.pdf) section 3.6 for editing details).
---

**Note**: In single-image mode, image-level is useless and set as 1, which means the original image.

### Step 1 
Import image stack: Click "OpenImage" under the file menu or "OpenImage" button on the tool bar. An "OpenImage" dialog will appear. Click the “open” button in the red square shown as below to import image stack (8-bit or 16-bit gray-scale, “.tif” format).

**Note 1**: For best visualizing, the size of the image stack should be no more than 2000 voxel in each dimension (x, y and z).

**Note 2**: The video memory of the user’s computer determines the maximum image size that can be imported and visualized.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/single%20image/8.png" alt="fig 1"/>

Fig.1

<div align=left>

### Step 2 
Input the corresponding image resolution, then click the “accept” button.

**Note**: the image resolution is determined by the imaging system you applied to acquire image stacks.

<div align=center>
<img src="https://github.com/GTreeSoftware/GTree/blob/master/images/resolution.jpg" alt="fig 2"/>

Fig.2

<div align=left>

The imported image stack can be visualized, which is shown below.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/single%20image/9.png" alt="fig 3"/>

Fig.3

<div align=left>

### Step 3
If there are somas, localize somas automatically or manually.(see [Soma Localization](https://github.com/GTreeSoftware/GTree/wiki/Soma-Localization)).

### Step 4 
Modify the binary threshold under "NeuroGPS" panel and click the "Preview" button. Check whether the binary segmentation result is best.

### Step 5 
Automatic reconstruction: Click on “NGTree” button in the tool bar, and then Click on “ ![image 4](https://github.com/tofukuai/GTree-figures/blob/master/figures/4.png)” button in the red square shown below. 

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/single%20image/10.png" alt="fig 4"/>

Fig.4

<div align=left>

The automatic neuron tracing results are shown below.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/single%20image/11.png" alt="fig 5"/>

Fig.5

<div align=left>

### Step 6 
Although there is no soma, tracing operation can still be processed. The parameters under panel "NeuroGPS" in the left of GTree, control the location of soma and tracing of a single image. The functions of the parameters can be seen in the user manual https://github.com/GTreeSoftware/GTree/wiki/User-Manual .

<div align=center>
<img src="https://github.com/GTreeSoftware/GTree/blob/master/images/single-trace.gif" alt="fig 6"/>

Fig.6

<div align=left>

### Step 7
User can click the menu "File", "OpenTree" button and import multiple SWC files or one sta file to visualize the traced results.









