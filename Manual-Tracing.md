GTree provides draw mode to draw the neuron fibers. There are two modes：2D and 3D.

### Create curve: 
If there is not other traced reconstruction, directly draw a new point following the below intruction. GTree will create a new curve. If there are traced reconstructions and one traced curve is set as active, user can just draw a new point near the end of the traced reconstruction. If user want to create a new curve, set the current active curve as deactive from Tree mode context menu by right clicking mouse.

### Draw a curve in 2D: 
1. Single click on right mouse and choose “2DView” .
2. Single click on right mouse and choose “Draw_Line”. 
3. Single click on left mouse to add manual traced points near the end of the traced reconstruction.
4. Quit “Draw_Line” and the drawed curve is generated (Fig.1 right).

![fig 1](https://github.com/tofukuai/GTree-figures/blob/master/figures/Manual-Tracing/1.png)

### Draw a curve in 3D:
1. Single click on right mouse and choose “Draw_Line” .
2. Double click on left mouse near the end of the traced reconstruction (Fig.2). A red auxiliary line will be generated.
3. rotate the image and double click on left mouse near the red line in Fig.2. The new point is determined by the intersection of two red auxiliary lines. 
4. Repeat the last two steps to generated traced point in 3D .
5. Quit “Draw_Line” and the drawed lines is generated.

![fig 2](https://github.com/tofukuai/GTree-figures/blob/master/figures/Manual-Tracing/2.png)

**Note 1**: When draw line, the first manually traced point should be close to the end of automatically traced line. If you want to undo your manual tracing, press key “U”.

**Note 2**: The “Draw_Line” operation can be helpful when confronted with the problem that the automated tacing cannot successfully tracing such as a prompt in Fig.3.

![fig 3](https://github.com/tofukuai/GTree-figures/blob/master/figures/Manual-Tracing/3.png)

### Smart semi-auto tracing:
Enabling Smart semi-auto tracing, user can draw two points on the neurite and GTree will generate a curve between the two points. The curve fit the skeleton of neurite. This function is based on A-start algorithm and sensitive to the SNR. If the SNR of target image is low, it is suggested disabling this function. It is not encouraged to draw two points far away, which results in long time computation. 