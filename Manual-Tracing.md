GTree provides draw mode to draw the branches that are missed in auto tracing. There are two modes：2D and 3D.

### Create a line and Draw: 
If there is not other traced reconstruction, directly draw a new point following the below intruction. GTree will create a new curve. If there are traced reconstructions and one traced curve is set as active, user can just draw a new point near the end of the traced reconstruction. If user want to create a new curve, just set the current active curve as deactive from Tree mode context menu by right clicking mouse.

### Draw a line in 2D: 
1. Single click on right mouse and choose “2DView” .
2. Single click on right mouse and choose “Draw_Line”. 
3. Single click on left mouse to add manual traced points near the end of the traced reconstruction.
4. Quit “Draw_Line” and the drawed lines is generated (Fig.3.6.20 right).

![fig 1](https://github.com/tofukuai/GTree-figures/blob/master/draw%20line/1.png)

### Draw a line in 3D:
1. Single click on right mouse and choose “Draw_Line” .
2. Double click on left mouse near the end of the traced reconstruction (Fig.3.6.21) 
3. rotate the image and double click on left mouse near the red line in Fig.3.6.21 .
4. Repeat the last two steps to generated traced point in 3D .
5. Quit “Draw_Line” and the drawed lines is generated.

![fig 2](https://github.com/tofukuai/GTree-figures/blob/master/draw%20line/2.png)

**Note 1**: When draw line, the first manually traced point should be close to the end of automatically traced line. If you want to undo your manual tracing, press key “U”.

**Note 2**: The “Draw_Line” operation can be helpful when confronted with the problem that the automated tacing cannot successfully tracing such as a prompt in Fig.3.6.22..

![fig 3](https://github.com/tofukuai/GTree-figures/blob/master/draw%20line/3.png)

