# Trace local neuronal population
---
GTree’s trace module automatically provides initial reconstruction of local neuronal population, and then the user can edit the reconstruction result under edit module(see [User Manual](https://github.com/GTreeSoftware/GTree/blob/master/GTree_UserGuide_20191225.pdf) section 3.6 for editing details).
---
### Step 1 
Import image stack: Click the “open” button in the red square shown as below to import image stack (8-bit or 16-bit gray-scale, “.tif” format).

**Note 1** For best visualizing, the size of the image stack should be no more than 2000 voxel in each dimension (x, y and z).

**Note 2** The video memory of the user’s computer determines the maximum image size that can be imported and visualized.

![image 1](https://github.com/tofukuai/GTree-figures/blob/master/figures/single%20image/1.png)


### Step 2 
Input the corresponding image resolution, then click “accept” button.

**Note** the image resolution is determined by the imaging system you applied to acquire image stacks.

![image 2](https://github.com/GTreeSoftware/GTree/blob/master/images/resolution.jpg)

The imported image stack can be visualized, which is shown as below.

![image 3](https://github.com/tofukuai/GTree-figures/blob/master/figures/single%20image/3.png)

### Step 3
If there are somas, localiza somas automatically or manually.(see [Soma Localization](https://github.com/GTreeSoftware/GTree/wiki/Soma-Localization)).

### Step 4 
Modify the binary threshold and click preview button. Check whether the binary segmentation result is best.

### Step 5 
Automatic reconstruction: Single click on “NGTree” button in the Tool bar, and then Single click on “ ![image 4](https://github.com/tofukuai/GTree-figures/blob/master/figures/4.png)” button in the red square shown as below. 

![image 5](https://github.com/tofukuai/GTree-figures/blob/master/figures/single%20image/5.png)

The automatic neuron tracing results are shown as below.

![image 6](https://github.com/tofukuai/GTree-figures/blob/master/figures/single%20image/6.png)

### Step 6 
Although there is no soma, tracing operation can still be processed.

![single-trace](https://github.com/GTreeSoftware/GTree/blob/master/images/single-trace.gif)










