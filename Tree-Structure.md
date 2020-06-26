GTree saves the tracing result as swc format file, and the neuron has tree structure which is consistent with swc format file.

#### Swc Format File Instruction
In swc files, information such as annotation may be added in the first few lines, and the annotation begin with "#". The annotation information is followed by a series of point data, and each row is the information of one point. Each point has seven parameters, they are n,type,x,y,z,radius and parent.

<table>
      <tr>
        <td>n</td>
        <td>Current point number</td>
      </tr>
      <tr>
        <td>type</td>
        <td>Type of neurite</td>
      </tr>
      <tr>
        <td>x</td>
        <td>X coordinate</td>
      </tr>
      </tr>
      <tr>
        <td>y</td>
        <td>Y coordinate</td>
      </tr>
      </tr>
      <tr>
        <td>z</td>
        <td>Z coordinate</td>
      </tr>
      </tr>
      <tr>
        <td>radius</td>
        <td>neurite radius</td>
      </tr>
      <tr>
        <td>parent</td>
        <td>Parent node number</td>
      </tr>
    </table>

Note: The root's parent node number is -1.

#### Resolution
 The coordination unit of the swc files (x, y, z coordination) imported in GTree is micrometer (um) defaultly, instead of voxel. For example, we have one image of which the size is 100x100x100 voxels, and the voxel resolution is 0.5x0.5x1 um^3/voxel. It means that the space size of the image is 50x50x100 um. The bounding box of the x, y, z coordination in corresponding swc file should be [50,50,100].

#### Tree Structure of Neurites
The structure of neurites is consistent with that of multi-branched trees. We can regard the neuron cell body as the root node of the multi-branch tree, and the branches as sub-nodes. User can select each branch and process. The following is an example of tree structure and a corresponding multi-branch tree.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/tree%20structure/2.png" width="60%" alt="fig 1"/>

Fig.1

<div align=left>

Reference numeral 2 represents the entire purple branch.

We can express the structure of any neurite in the form of a multi-branched tree. The label and depth of each branch can be acquired in GTree.

**Note**: GTree cannot import SWC file which contains multiple neuron tree. Please see [Website](https://github.com/GTreeSoftware/GTree/wiki/Reorganize-SWC) to get the Python script for reorganizing SWC file.

#### Examples in GTree
1.Enter "Choose_Node" mode. Yellow and blue squares represent points, green and red lines represent branches. User can modify the node in current selected neurite. Other neurites will not be changed.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/tree%20structure/3.png" width="60%" alt="fig 2"/>

Fig.2

<div align=left>

2.Enter "Choose_Branch" mode. When selecting a neurite, the whole branch is seleceted. All of the child neurites connected to currect selected neurite will be set as selected and operated, according to the tree structure of the neuron. 

<div align=center>
<img src="https://github.com/GTreeSoftware/GTree/blob/master/images/SelectBranch.png" width="60%" alt="fig 3"/>

Fig.3

<div align=left>

3.Tree structure reconstruction：We can use some functions such as [Set_Tree_Root](https://github.com/GTreeSoftware/GTree/wiki/Tree-Structure-Reconstruction-By-Set-Tree-Root), Sperate_Branch(see [Manual Revision](https://github.com/GTreeSoftware/GTree/wiki/Manual-Revision)), [Merge_2_Trees](https://github.com/GTreeSoftware/GTree/wiki/Merge_Two_Trees) and [Manual Tracing](https://github.com/GTreeSoftware/GTree/wiki/Manual-Tracing) to change tree structure.



