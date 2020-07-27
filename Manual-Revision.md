#### GTree can edit the neuron reconstruction under several operands, including node, branch and tree. We will introduce the specific details of the above operands. The following are instructions for some important functions. More details for [User Manual](https://github.com/GTreeSoftware/TEST_DATA/releases/download/UserGuide/GTree_UserGuide_20191225.pdf) section 3.6. 

**Note**: In big data mode (TDat/Mostd, HDF5), Soma location, tracing and manual editing operation should be performed under level 1, which refers to the original images. Low-resolution images (level 2~N, level N refer to the lowest resolution images. The maximum level can be seen in mostd directory) are used to locate the region of interest. 

### Operand: Tree
Single click on the right mouse in the visualization window, and choose “Choose_Tree” (red arrow in Fig.1). Single click on the left mouse on the selected tree, and toggle the "Toggle_Active" context button by right-clicking. The active neurite is highlighted in green while deactive trees are in pink. Only the active tree in green can be revised.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/Manual-Revision/1.png" alt="fig 1"/>

Fig.1

<div align=left>

1. **Show_Root**: Display the root node of the current tree (red arrow in Fig.2).

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/Manual-Revision/2.png" alt="fig 2"/>

Fig.2

<div align=left>

2. **Toogle_active**: Set the chosen tree to “active” or “deactivate”. If the current tree is “active”, user can edit any node or branch of it. Otherwise, the deactivate tree can only be operated as a “tree”.

3. **Merge_2_Trees**：If a distance between the root node of a tree and a branch of another tree is less than 2-3 voxels. The branch can be assigned to the former tree. As a result, two trees are merged as a single tree(see [Merge_2_Trees](https://github.com/GTreeSoftware/GTree/wiki/Merge_Two_Trees)).



### Operand: Branch
Single click on the right mouse in the visualization window, and choose “Choose_Line” (red arrow in Fig.3). Single click on the left mouse on the selected neurite (branch), the neurite is highlighted in red.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/Manual-Revision/3.png" alt="fig 3"/>

Fig.3

<div align=left>

1. **Toggle_Trace**: User can decide whether to trace the selected branch or not. If the current branch is selected to be traced, a blue arrow is shown (yellow circle in Fig.4) by choosing the “Toggle_Trace”. Otherwise, if user decides not to trace the branch with a blue arrow, then choose “Toggle_Trace” to cancel the procedure.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/Manual-Revision/4.png" alt="fig 4"/>

Fig.4

<div align=left>

2. **Sperate_Branch**： The selected branch will be separated from the initial tree and become an independent tree.

3. **Conj_Child_Curve**: Connect two separate neurites (end to end) to a single neurite.

4. **Set_Head_As_Root**: Set the head node of the selected neurite’s head as the root of the current tree. [Details](https://github.com/GTreeSoftware/GTree/wiki/Tree-Structure-Reconstruction-By-Set-Tree-Root)

5. **Set_Tail_As_Root**: Set the tail node of the selected neurite’s tail as the root of the current tree.[Details](https://github.com/GTreeSoftware/GTree/wiki/Tree-Structure-Reconstruction-By-Set-Tree-Root)

6. **Smooth_Curve**: GTree automatically smoothed the selected branch, which adjusted the branch to the optimal position in the image. More details for [User Manual](https://github.com/GTreeSoftware/TEST_DATA/releases/download/UserGuide/GTree_UserGuide_20191225.pdf) section 3.6.4. 

### Operand: Node
Single click on the right mouse in the visualization window, and choose “Choose_Node” (red arrow in Fig.5 left). The neurite in the reconstruction will be rendered as a series of blue node, single click on the left mouse to select one node, which is highlighted in yellow (yellow circle in Fig.5 right)

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/Manual-Revision/5.png" alt="fig 5"/>

Fig.5

<div align=left>

1. **Show_position**: show node’s coordinate in the image (global means the coordinate in the large volume dataset, local means the coordinate in a sub-block from the large volume dataset), node’s position in the tree structure (layer id and branch number), signal intensity value (see Fig.6).

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/Manual-Revision/6.png" alt="fig 6"/>

Fig.6

<div align=left>

2. **Move_point**: pin the middle mouse and move the selected node (yellow square in Fig.7) to a new position (red square in Fig.7). After the operation, quit “Move_point” with shortcut key M.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/Manual-Revision/7.png" alt="fig 7"/>

Fig.7

<div align=left>

3. **Recon_parent**: reconnect the selected node from its former parent node to a new parent node.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/other%20function/recon_parent.gif" width="60%" alt="fig 8"/>

Fig.8

<div align=left>

**Note**: the selected node should not be the head node of a branch.