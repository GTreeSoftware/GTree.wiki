### WHY HDF5？
In order to do local observation on larger images，whose thickness of picture is more than 512 pixels. GTree can creat HDF5 format data according to tif format data.

#### Step 1
Cut the tif format data from the z direction. The reference codes(python) are as follows.

```python
import tifffile as tf
import numpy as np
import os

filePath = 'C:/Users/xxxx/Desktop/'
savePath = 'C:/Users/xxxx/Desktop/HDF5/'
fileName = 'test.tif'

image = tf.imread(os.path.join(filePath, fileName))
Slice = image.shape
m = Slice[0]
for i in range(0, m):
    imageS = image[i,:,:]
    im_name = 'test_%03d.tif' % (i)
    tf.imsave(os.path.join(savePath, im_name), imageS)
```
#### Step 2
Open GTree software and use creat HDF5 function：click “Creat HDF5” button in the red square.

![fig 1](https://github.com/tofukuai/GTree-figures/blob/master/figures/HDF5/1.png)

#### Step 3
Click the “Select Tiff” button and import the whole obtained pictures in step 1.
![fig 2](https://github.com/tofukuai/GTree-figures/blob/master/figures/HDF5/2.png)

![fig 3](https://github.com/tofukuai/GTree-figures/blob/master/figures/HDF5/3.png)

#### Step 4
Import HDF5 format data(“.h5” format):the same as [local automatica](https://github.com/GTreeSoftware/GTree/wiki/Local-Automatica) step 1. 


#### Step 5
Select image range and apply read：the image range options(blue square) can not exceed original image. At last,we need to click the "Apply Read" button to do local observation.

![fig 4](https://github.com/tofukuai/GTree-figures/blob/master/figures/HDF5/4.png)

**Note**: you can select the image range in advance.

**Note**: HDF5 is not efficiency for large scale data more than hundred GB. Please applying TDat.



