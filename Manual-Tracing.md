GTree provides draw mode to draw the neuron fibers. There are two modes：2D and 3D.

**Note**: In big data mode (TDat/Mostd, HDF5), Soma location, tracing and manual editing operation should be performed under level 1, which refers to the original images. Low-resolution images (level 2~N, level N refer to the lowest resolution images. The maximum level can be seen in the mostd directory) are used to locate the region of interest. 

**Note**: Resolution values are bound to the metadata file for TDat/Mostd and HDF5. It is not suggested to modify the resolution values in GTree when import TDat/Mostd and HDF5.

### Create Curve: 
If there is no other traced reconstruction, directly draw a new point following the below instruction. GTree will create a new curve. If there are traced reconstructions and one traced curve is set as active, user can just draw a new point near the end of the traced reconstruction. If user wants to create a new curve, set the current active curve as deactive by right-clicking and clicking the "Toggle_Active" button after entering the "Choose_Tree" mode.

### Draw a curve in 2D: 
1. Single click on the right mouse and choose “2DView” .
2. Single click on the right mouse and choose “Draw_Line”. 
3. Single click on the left mouse to add manual traced points near the end of the traced reconstruction.
4. Quit “Draw_Line” and the drawn curve is generated (Fig.1 right).

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/draw%20line/4.png"  alt="fig 1"/>

Fig.1

<div align=left>


### Draw a curve in 3D:
1. Single click on the right mouse and choose “Draw_Line”.
2. Double click on the left mouse near the end of the traced reconstruction (Fig.2). A red auxiliary line will be generated.
3. rotate the image and double click on the left mouse near the red line in Fig.2. The new point is determined by the intersection of two red auxiliary lines. 
4. Repeat the last two steps to generated traced points in 3D space.
5. Quit “Draw_Line” and the drawn lines are generated.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/draw%20line/5.png"  alt="fig 2"/>

Fig.2

<div align=left>

**Note 1**: When drawing curve connect the active neuron tree, the first manually traced point should be close to the end of the automatically traced line. If you want to undo your manual tracing, press key “U”.

**Note 2**: The “Draw_Line” operation can be helpful when confronted with the problem that the automated tracing fails such as in Fig.3.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/draw%20line/6.png" alt="fig 3"/>

Fig.3

<div align=left>

### Smart semi-auto tracing:
Enabling Smart semi-auto tracing, user can draw two points on the neurite and GTree will generate a curve between the two points. The curve fits the skeleton of the neurite. This function is based on the A-star algorithm and sensitive to the SNR. If the SNR of the target image is low, it is suggested disabling this function. It is not encouraged to draw two points far away, which results in long time computation. 