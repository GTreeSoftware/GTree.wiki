### On-line differences matching and localization in reconstructions of same neuron

In order to reconstruct a brain-wide neuronal morphology with high accuracy, two or more annotators shall trace the same neuron and achieve a ground truth. GTree can fastly locate the differences among the reconstructions and provide the
corresponding local images which include the discrepant reconstructions. Based on the image, user can easily compare and edit the difference among the reconstructions, then achieve a ground truth of the reconstructions.

#### Step 1 
Import the brain dataset (“.mostd”) and the corresponding reconstructions (same as [Brain-wide](https://github.com/GTreeSoftware/GTree/wiki/Brain-wide)). The brain-wide reconstructions (pink and green) are
shown in the visualization window (Fig.1). In “Editor” interface (red arrow in Fig.1), the activate type of the reconstructions (tree 0 and tree 1) are shown. (red square in Fig.1)

![fig 1](https://github.com/tofukuai/GTree-figures/blob/master/figures/Differences-Matching/1.png)

**Note**: if a tree reconstruction is in “active” mode, user can edit any neurite in the reconstruction. Otherwise, the reconstruction will only be saved or deleted as a whole tree structure.

#### Step 2
Choose one reconstruction and single click on right mouse, choose “Toggle Visible” (red square in Fig.2) to display or hide the chosen reconstruction.

![fig 2](https://github.com/tofukuai/GTree-figures/blob/master/figures/Differences-Matching/2.png)

#### Step 3 
Choose tree 0 in “active” status and single click on right mouse on “deactivated” tree 1, choose “Compare” (red arrow in Fig.3)

![fig 3](https://github.com/tofukuai/GTree-figures/blob/master/figures/Differences-Matching/3.png)

#### Step 4 
Apply parameters in “Radius” and “Threshold” for comparison of the two reconstructions (red squares in Fig.4). Then press “ok” button

![fig 4](https://github.com/tofukuai/GTree-figures/blob/master/figures/Differences-Matching/4.png)

**Note** The comparison operation is based on the evaluation method in our previous article (Quan et.al. Nature Methods, 2016). “Radius” represents the distance between a point on one reconstruction and its nearest point on the other reconstruction, the unit of the “Radius” is “μm”; “Threshold” represents the number of consecutive points that are in the set radius. If the consecutive points in the radius are less than “Threshold” value, and this is one difference between two reconstructions. The default value of “Radius” and “Threshold” are “2” and “5”. User can set these two parameters based on the characteristics of their data.

#### Step 5
The differences between two reconstructions are listed in the check list (red square in Fig.5). 

![fig 5](https://github.com/tofukuai/GTree-figures/blob/master/figures/Differences-Matching/5.png)

Furthermore, every difference can be vastly checked and edited under the following procedures.

a.Choose an error in the check list. Single click on right mouse and click “Goto” (red arrow in Fig.6). GTree will show user the corresponding image sub-block and the reconstruction (Fig.7).

![fig 6](https://github.com/tofukuai/GTree-figures/blob/master/figures/Differences-Matching/6.png)
![fig 7](https://github.com/tofukuai/GTree-figures/blob/master/figures/Differences-Matching/7.png)

b.Edit the reconstruction errors in the current block. The specific edit operations can be seen in [User Manual](https://github.com/GTreeSoftware/GTree/blob/master/GTree_UserGuide_20191225.pdf) section 3.6.4

c.Choose the revised error in the check list, Single click on right mouse and click “Toggle Check” to change the checking status. The status of the revised error is “yes” (red square in Fig.8).

![fig 8](https://github.com/tofukuai/GTree-figures/blob/master/figures/Differences-Matching/8.png)

#### Step 6
After comparing the differences in the check list, user shall run step 4 again. And then, new differences will be listed in the check list. Check and revise those differences.

#### Step 7
Repeat step 6 until no more difference occur in the check list.

**Note 1**: GTree only displays the differences at the top level layer of the tree-structure, in case there might be an error involves a long-range neurites. This means, the following adjacent lower layers which start from the error maybe all wrong and the checking work do not need to be continued. Users can revise the error at the high layer and continue to check and revise neurites at the following layer. Repeat this work until there is no error at any layer.

**Note 2**: GTree supports two more reconstructions’ comparison. The user can compare those reconstructions in pairs following the steps 2 to 6, and then derive the ground truth.



