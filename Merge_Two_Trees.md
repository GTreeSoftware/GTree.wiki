The results of automatic tracking include errors in connection relationships such as fractures. Therefore, GTree provides the function of merging the two trees to correct the connection relationship.

#### Algorithm description：
1.The number of selected trees is two.
2.The root of the first selected tree is connected to the second selected tree. Therefore，we need to set root manually([Set_Tree_Root](https://github.com/GTreeSoftware/GTree/wiki/Tree-Structure-Reconstruction-By-Set-Tree-Root)).
3.Since the distance threshold is set, we cannot connect tree too far away.

#### Step 1 
**Check and set root point**：Check the root of first selected tree. If the root is not ideal, please [reset the root](https://github.com/GTreeSoftware/GTree/wiki/Tree-Structure-Reconstruction-By-Set-Tree-Root).
Merge function can be performed under the conditions shown in the following figure(the green line is the first selected tree and the pink one is the second).

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/merge/7.png" alt="fig 1"/>

Fig.1

<div align=left>

#### Step 2 
**Merge Trees**：Click the "Merge_2_Trees" button in red square,and the selected trees will be merged.

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/merge/8.png" alt="fig 2"/>

Fig.2

<div align=left>

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/merge/9.png" alt="fig 3"/>

Fig.3
<div align=left>

**Note**:If the distance between the root of the first selected tree and the second selected tree exceeds the threshold, merge function will fail. As shown in the following figure.

<div align=left>

<div align=center>
<img src="https://github.com/tofukuai/GTree-figures/blob/master/figures/merge/10.png" alt="fig 4"/>

Fig.4
<div align=left>