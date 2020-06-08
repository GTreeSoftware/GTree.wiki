GTree provides manual and automatic soma localization functions.

### Manually localize soma

#### Step 1
Single click on right mouse button in Visualization Window and choose “2DView”, which is shown as below (red arrow).

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Soma%20Localization/1.png" alt="fig 1"/>

Fig.1

<div align=left>

#### Step 2
In “2DView”, single click on right mouse button in Visualization Window and choose “Choose soma”, which is shown as below (red arrow).

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Soma%20Localization/2.png" alt="fig 2"/>

Fig.2

<div align=left>

#### Step3
In “Choose soma” mode, scroll the middle mouse button to find soma(red square).Single click on left mouse button to apply soma position, which is shown as below(red dot).

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Soma%20Localization/3.png" alt="fig 3"/>

Fig.3

<div align=left>


**Note** if you want to redraw the soma, select it with the left mouse button (the soma dot will become green shown as below). Then click the right mouse button and choose “Delete soma” to delete it. Then you can draw a new one.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Soma%20Localization/4.png" alt="fig 4"/>

Fig.4

<div align=left>


#### Step 4 
Click “Choose soma” and “2Dview” again to quit “Choose soma” and “2DView” mode. The soma position is shown as below(red arrows).

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Soma%20Localization/5.png" alt="fig 5"/>

Fig.5

<div align=left>


### Automatically localize soma
If there are multiple neurons in the image stack, it will be a difficult task to choose all the somas manually. Here, GTree implements the soma localization function in NeuroGPS (Quan et, al., Sci Rep., 2015) to locate soma automatically.

#### Step 1
Choose “Binary Option” in “NeuroGPS” Panel.
You shall input corresponding values and click the “Preview” button, then you can view the binary result of input image stack in the right visualization window.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Soma%20Localization/6.png" alt="fig 6"/>

Fig.6

<div align=left>


If you are satisfied with the binary result, you can run “NeuroGPS” later. The binary value is settled.

**Note** The low threshold set will get the binary result with many background points. When a high threshold is set, a substantial proportion of the neuronal morphologies may vanish.

#### step 2
Choose “NeuroGPS” (red arrow shown below) in maul bar.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Soma%20Localization/7.png" alt="fig 7"/>

Fig.7

<div align=left>

#### Step 3 
Input the parameter of “NeuroGPS"

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Soma%20Localization/8.png" alt="fig 8"/>

Fig.8

<div align=left>


**radius**: Soma with radius under “radius” parameter will be removed. The unit of the radius is μm.

#### Step 4 
Run “NeuroGPS” and the soma locations are acquired (red arrows shown below). You can further save the soma files (“.pbo”) by choosing “save soma” in manubar.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Soma%20Localization/9.png" alt="fig 9"/>

Fig.9

<div align=left>


#### Note
It is suggested that the ratio of x-,y- and z-axis resolution of real neuronal image is small. In this case, the anisotropy of cell body is small and it is better for automatic localization method.


