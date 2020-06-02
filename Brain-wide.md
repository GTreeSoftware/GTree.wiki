#### GTree’s trace module provides the function to reconstruct a long-range projection neuron in population.

### Brain wide tracing

#### Step 1 
Import image stack: Click the “open” button in the red square to import large volume image stack (mostly over 3GB, “.mostd” format).

![fig 1](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/1.png)

#### Step 2 
Import corresponding reconstruction files: Click the “open” button in the red square (Fig.2) to import reconstruction files (a *.sta file or a series of swc files).

![fig 1](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/2.png)

**Note**： if it is the first time that user reconstructs the image, one can leave the “Stack Path” empty, then apply step 3 to achieve corresponding reconstruction.

**Note**： the “.sta” file records the storage path of the reconstruction. If user revises the name or location of the reconstructs (“.swc” file), one should revise the corresponding “.sta” file. Revise the path in red square (Fig.3) to the current path.

![fig 3](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/3.png)

#### Step 3 
Set image range and achieve corresponding reconstruction:

**a**. Open “Image Range” (red square in Fig.4) in the left panel of GTree. Usershall insert x, y, z coordinates of the interested region (ROI). Then single click on left mouse to import the ROI.

**Note 1** “Level” button applies image display in multiple resolution (from 1 to 8).

**Note 2** The ROI shall include soma of the target neuron(red arrow in Fig.5).

![fig 4](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/4.png)

![fig 5](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/5.png)

**b**.Use [Soma Localization](https://github.com/GTreeSoftware/GTree/wiki/Soma-Localization) and [User Manual](https://github.com/GTreeSoftware/TEST_DATA/releases/download/UserGuide/GTree_UserGuide_20191225.pdf) Step 2 to achieve final reconstruction of the dendrites in current ROI.

![fig 6](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/6.png)

#### Step 4 
Find the axon of the target neuron and add the direction on it. (red square in Fig.7)

![fig 7](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/7.png)

#### Step 5
Trace along the axon neurite: Single click on “Run” button (Shortcut is T) then the neurite is traced in the current ROI

#### Step 6 
Edit the reconstruction in current ROI (see specific details in [Manual Tracing](https://github.com/GTreeSoftware/GTree/wiki/Manual-Tracing) and [Other Functions](https://github.com/GTreeSoftware/GTree/wiki/Other-Functions))

#### Step 7 
Repeat steps 5-6 till no more neurite reconstruction is needed (Fig.8).

![fig 8](https://github.com/tofukuai/GTree-figures/blob/master/figures/wide/8.png)


