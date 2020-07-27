## SWC Reorganization

#### Background
GTree reconstructs the neuron tree in tree topology and save each neuron tree data into the corresponding SWC file. One SWC file just contains one neuron tree. This strategy is suitable for subsequent analysis.

However, some existed neuron reconstruction tools export multiple neuron reconstruction results into one SWC file. And more, these tools do not reorganize the neuron reconstruction data into tree topology. The order of traced skeletons and connection information are chaotic. And there may be large gaps between the connected traced skeletons in SWC files exported by some existed neuron reconstruction tools. **GTree cannot import this type of SWC files and will report an error.**

#### Separate Neuron Tree

We provide Python script ( [Download](https://github.com/GTreeSoftware/GTree/blob/master/ReorganizeSWC/BreakAndClusterOtherSwc.py) ) to separate neuron reconstruction results in one SWC file. User can modify the Python script file and set the target directory which contains the target SWC files, and the prefix name of the saved SWC files. The Python script will make a new directory under the target directory and save the separated neuron reconstruction results into multiple SWC files.


#### Reorganize Tree Topology of SWC
Continue...

#### Other
Some existed neuron reconstruction tools export SWC files in chaotic order(Fig 1). We suggest importing the SWC files into Amira software and saving as new SWC files. The exported SWC files will be rebuilt according to SWC criterion.

![Chaotic order in swc](https://github.com/GTreeSoftware/GTree/blob/master/images/chaoticswc.jpg)

Fig 1 The SWC exported by other neuron reconstruction tool is chaotic.

#### LICENSE
All python codes are under MIT license.