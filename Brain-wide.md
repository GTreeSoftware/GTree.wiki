#### GTree’s trace module provides the function to reconstruct a long-range projection neuron in population.

### Brain-wide tracing

#### Step 1 
Import image stack: Click the “open” button in the red square to import large volume image stack (mostly over 3GB, “.mostd” format).

![fig 1](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/1.png)

#### Step 2 
Import corresponding reconstruction files: Click the “open” button in the red square (Fig.2) to import reconstruction files (a *.sta file or a series of swc files).

![fig 1](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/2.png)

**Note**： if it is the first time you reconstruct the image, you can leave the “Stack Path” empty, then apply step 3 to obtain corresponding reconstruction.

**Note**： the “.sta” file records the storage path of the reconstruction. If you change the name or location of the reconstruction (“.swc” file), you should also revise the corresponding “.sta” file. Change the path shown in red square (Fig.3) to the current path.

![fig 3](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/3.png)

#### Step 3 
Set image range and obtain corresponding reconstruction:

**a**. Open “Image Range” (red square in Fig.4) in the left panel of GTree. Input x, y, z boundary coordinates of the region of interest(ROI). Or enable interactive mode to adjust the handle box and the x, y, z boundary coordinates will be generated auotmatically. Then single click "Apply Read" to import the ROI.

**Note 1** “Level” button displays the image in multiple resolution (from 1 to 8).

**Note 2** The ROI should include soma of the target neuron(red arrow in Fig.5).

![fig 4](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/4.png)

![fig 5](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/5.png)
![brain-wide handle](https://github.com/GTreeSoftware/GTree/blob/master/images/brain-wide-handle.gif)

**b**.Use [Soma Localization](https://github.com/GTreeSoftware/GTree/wiki/Soma-Localization) and [User Manual](https://github.com/GTreeSoftware/TEST_DATA/releases/download/UserGuide/GTree_UserGuide_20191225.pdf) Step 2 to obtain final reconstruction of the dendrites in current ROI.

![fig 6](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/6.png)

#### Step 4 
Find the axon of the target neuron and enable the tracing tag on it. (red square in Fig.7; Yellow cicle in the right, there are blue arrow on the end of axon). Near cell body there are dendrites and axon. Axon can project to the far end and distribute in brain-wide. Dendrites are shorter than axon and just distribute near the cell body. Usually the contour of axon is smoother than dendrites.

![fig 7](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/7.png)

#### Step 5
Trace along the axon neurite: Single click on “Run” button (Shortcut: T) then the neurite is traced in the current ROI. User can also select a neurite and trace it at brain-wide.

![continue-trace](https://github.com/GTreeSoftware/GTree/blob/master/images/continue-trace.gif)

#### Step 6 
Edit the reconstruction in current ROI (see specific details in [Manual Tracing](https://github.com/GTreeSoftware/GTree/wiki/Manual-Tracing) and [Manual Revision](https://github.com/GTreeSoftware/GTree/wiki/Manual-Revision))

#### Step 7 
Repeat step 5-6 till no more neurite reconstruction is needed (Fig.8).

![fig 8](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/8.png)

**Note**： GTree also allows you to check and revise the brain-wide scale reconstruction in [Traversal check in brain-wide](https://github.com/GTreeSoftware/GTree/wiki/Traversal-check-in-brain-wide).


