GTree saves the tracing result as swc format file, and the neuron has tree structure which is consistent with swc format file.

#### Swc format file instruction
In swc files, information such as annotation is usually added in the first few lines, and the annotation begin with "#". The annotation information is followed by a series of point data, and each row is the information of one point. Each point has seven parameters， they are n,type,x,y,z,radius and parent.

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
 The unit of the swc files imported in GTree is micrometer (um) defaultly, instead of voxel. For example, we have a image of which the size is 100x100x100 voxels, and the voxel resolution is 0.5x0.5x1 um/voxel. It means that the space size of the image is  50x50x100 um. The coordination bounding box of corresponding swc file is [50,50,100].

#### Tree structure of neurites
The structure of neurites is consistent with that of multi-branched trees. We can regard the neuron cell body as the root node of the multi-branch tree, and the branches as sub-nodes. We can label each branch and process the data. The following is an example of tree structure and a corresponding multi-branch tree.

<center>
    <img style="border-radius: 0.3125em;
    box-shadow: 0 2px 4px 0 rgba(34,36,38,.12),0 2px 10px 0 rgba(34,36,38,.08);" 
    src="https://github.com/tofukuai/GTree-figures/blob/master/figures/tree%20structure/2.png">
    <br>
    <div style="color:orange; border-bottom: 1px solid #d9d9d9;
    display: inline-block;
    color: #999;
    padding: 2px;">Fig.1</div>
</center>

<center>
<img style="border-radius: 0.3125em;
box-shadow: 0 2px 4px 0 rgba(34,36,38,.12),0 2px 10px 0 rgba(34,36,38,.08);" 
src="assets/20160727163519029">
<br>
<div style="color:orange; border-bottom: 1px solid #d9d9d9;
display: inline-block;
color: #999;
padding: 2px;">线程</div>
</center>


Reference numeral 2 represents the entire purple branch.

We can express the structure of any neurite in the form of a multi-branched tree, and the label and depth of each branch are known information.

#### Examples in GTree
1.Enter Choose_Node mode. Yellow and blue squares represent points, green and red lines represent branches. User can modify the node in current selected neurite. Other neurites will not be changed.

![fig 2](https://github.com/tofukuai/GTree-figures/blob/master/figures/tree%20structure/3.png)

2.Enter Choose_Branch mode. When selecting a neurite, the whole branch is seleceted. All of child neurites connected to currect selected neurite will be set as selected and operated, according to the tree structure of the neuron. 

![fig 3](https://github.com/GTreeSoftware/GTree/blob/master/images/SelectBranch.png) 

3.Tree structure reconstruction：We can use some functions such as [Set_Tree_Root](https://github.com/GTreeSoftware/GTree/wiki/Tree-Structure-Reconstruction-By-Set-Tree-Root), Sperate_Branch(see [Manual Revision](https://github.com/GTreeSoftware/GTree/wiki/Manual-Revision)), [Merge_2_Trees](https://github.com/GTreeSoftware/GTree/wiki/Merge_Two_Trees) and [Manual Tracing](https://github.com/GTreeSoftware/GTree/wiki/Manual-Tracing) to change tree structure.



