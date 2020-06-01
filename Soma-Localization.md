There are manual and automatic methods for soma localization .

### Manually localize soma

#### Step 1
Single click on right mouse button in Visualization Window and choose “2DView”, shown in the following figure (red arrow).

![figure 1](https://github.com/tofukuai/GTree-figures/blob/master/figures/soma-d/1.png)

#### Step 2
In “2DView”, single click on right mouse button in Visualization Window and choose “Choose soma”, shown the following figure (red arrow).

![figure 2](https://github.com/tofukuai/GTree-figures/blob/master/figures/soma-d/2.png)

#### Step3
In “Choose soma” mode, scroll the middle mouse button and find soma(red square).Single click on left mouse button to apply soma position (red dot). As shown in the following figure.

![figure 3](https://github.com/tofukuai/GTree-figures/blob/master/figures/soma-d/3.png)

**Note** if you want to redraw the soma, select it with the left mouse button (the soma dot will be green, see the following figure). Then click the right mouse button and choose the “Delete soma” button to delete it. Then you can draw a new one.

![figure 4](https://github.com/tofukuai/GTree-figures/blob/master/figures/soma-d/4.png)

#### Step 4 
Click the “Choose soma” and “2Dview” button again to quit “Choose soma” and “2DView” mode. The soma position is shown in the following figure (red arrows).

![figure 5](https://github.com/tofukuai/GTree-figures/blob/master/figures/soma-d/5.png)

### Automatically localize soma
If there are multiple neurons in the image stack, it will be a difficult task to choose all the soma manually. Here, GTree implemented the soma location function in NeuroGPS (Quan et, al., Sci Rep., 2015) to locate soma automatically.

#### Step 1
Choose “Binary Option” in “NeuroGPS” Panel.
You shall input corresponding values and click the “Preview” button, then you can view the binary result of input image stack in the right visualization window.

![figure 6](https://github.com/tofukuai/GTree-figures/blob/master/figures/soma-d/6.png)

If you are satisfied with the binary result, you can run “NeuroGPS” later. The binary value is settled.

**Note** The low threshold set will cause the binary result with many background points. When the high threshold is set, a substantial proportion of the neuronal morphologies will be disregarded.

#### step 2
Choose “NeuroGPS” (red arrow in the following figure) in maul bar.

![figure 7](https://github.com/tofukuai/GTree-figures/blob/master/figures/soma-d/7.png)

#### Step 3 
Input the parameter of “NeuroGPS"

![figure 8](https://github.com/tofukuai/GTree-figures/blob/master/figures/soma-d/8.png)

**radius**: Soma with radius under “radius” parameter will be removed. The unit of the radius is μm.

#### Step 4 
Run “NeuroGPS” and the soma locations are acquired (red arrows in the following figure). You can further save the soma files (“.pbo”) by choosing “save soma” in manubar.

![figure 9](https://github.com/tofukuai/GTree-figures/blob/master/figures/soma-d/9.png)

#### Note
It is suggested that the ratio of x-,y- and z-axis resolution of real neuronal image is small. In this case, the anisotropy of cell body is small and it is better for automatic localization method.


