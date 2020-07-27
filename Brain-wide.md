#### GTree trace module provides the function to reconstruct a long-range projection neuron in population.

**Note**: In big data mode (TDat/Mostd, HDF5), Soma location, tracing and manual editing operation should be performed under level 1, which refers to the original images.  Image level number N, refers to 2^(N-1) downsampled images. Image level 1 refers to the original images. Low-resolution images (level 2~N, level N refer to the lowest resolution images. The maximum level can be seen in mostd directory) are only used to locate the region of interest. 

**Note**: Resolution values are bound to the metadata file for TDat/Mostd and HDF5. It is not suggested to modify the resolution values in GTree when import TDat/Mostd and HDF5.

### Brain-wide tracing

#### Step 1 
Import image stack: Click "OpenImage" under the file menu or "OpenImage" button on the tool bar. An "OpenImage" dialog will appear. Click the “open” button in the red square to import a large volume image stack (mostly over 3GB, “.mostd” format).

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Brain%20Wide/1.png" alt="fig 1"/>

Fig.1

<div align=left>

#### Step 2 
Import corresponding reconstruction files: Click the “open” button in the red square (Fig.2) to import reconstruction files (a *.sta file or a series of SWC files).

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Brain%20Wide/2.png" alt="fig 2"/>

Fig.2

<div align=left>

**Note**： if it is the first time you reconstruct the image, you can leave the “Stack Path” empty, then apply step 3 to obtain the corresponding reconstruction.

**Note**： the “.sta” file records the storage path of the reconstruction. If you change the name or location of the reconstruction (“.swc” file), you should also revise the corresponding “.sta” file. Change the path shown in the red square (Fig.3) to the current path.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Brain%20Wide/3.png" alt="fig 3"/>

Fig.3

<div align=left>

#### Step 3 
Set image range and obtain the corresponding reconstruction:

**a**. Open “Image Range” (red square in Fig.4) in the left panel of GTree. Input x, y, z boundary coordinates of the region of interest(ROI). Or enable interactive mode to adjust the handle box and the x, y, z boundary coordinates will be generated automatically. Then single click "Apply Read" to import the ROI.

**Note 1** “Level” button displays the image in multiple-resolution (from 1 to 8).

**Note 2** The ROI should include soma of the target neuron(red arrow in Fig.5).

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Brain%20Wide/4.png" alt="fig 4"/>

Fig.4

<div align=left>

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Brain%20Wide/5.png" alt="fig 5"/>

Fig.5

<div align=left>

<div align=center>
<img src="https://github.com/GTreeSoftware/GTree/blob/master/images/brain-wide-handle.gif" alt="brain-wide handle"/>

Fig.6

<div align=left>


**b**.Use [Soma Localization](https://github.com/GTreeSoftware/GTree/wiki/Soma-Localization) and [User Manual](https://github.com/GTreeSoftware/TEST_DATA/releases/download/UserGuide/GTree_UserGuide_20191225.pdf) Step 2 to obtain the final reconstruction of the dendrites in current ROI.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Brain%20Wide/7.png" alt="fig 7"/>

Fig.7

<div align=left>

#### Step 4 
Find the axon of the target neuron and enable the tracing tag on it. (red square in Fig.8; Yellow circle in the right, there are blue arrow on the end of the axon). Near the cell body, there are dendrites and axons. Axon can project to the far end and distribute at brain-wide. Dendrites are shorter than axons and just distribute near the cell body. Usually the contour of the axon is smoother than dendrites.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Brain%20Wide/8.png" alt="fig 8"/>

Fig.8

<div align=left>

#### Step 5
Trace along the axon neurite: Single click on the “Run” button (Shortcut: T) then the neurite is traced in the current ROI. User can also select a neurite and trace it at brain-wide. The parameters under the "Axon" panel on the left of GTree control the brain-wide tracing. The functions of the parameters can be seen in the user manual https://github.com/GTreeSoftware/GTree/wiki/User-Manual .

<div align=center>
<img src="https://github.com/GTreeSoftware/GTree/blob/master/images/continue-trace.gif" alt="continue-trace"/>

Fig.9

<div align=left>

#### Step 6 
Edit the reconstruction in current ROI (see specific details in [Manual Tracing](https://github.com/GTreeSoftware/GTree/wiki/Manual-Tracing) and [Manual Revision](https://github.com/GTreeSoftware/GTree/wiki/Manual-Revision))

#### Step 7 
Repeat steps 5-6 till no more neurite reconstruction is needed (Fig.10).

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/Brain%20Wide/10.png" alt="fig 10"/>

Fig.10

<div align=left>

**Note**： GTree also allows you to check and revise the brain-wide scale reconstruction in [Traversal check in brain-wide](https://github.com/GTreeSoftware/GTree/wiki/Traversal-check-in-brain-wide).

**Note**： The tiff image does not contain the information of the global position. Thus the tiff image saved from GTree is just a single image, though in brain-wide tracing mode.


