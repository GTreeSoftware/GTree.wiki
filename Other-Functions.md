#### GTree can edit the neuron reconstruction under several operands, including node, branch and tree. We will introduce the specific details of the above operands.

### Operand: Node
Single click on right mouse in visualization window, and choose “Choose_Node” (red arrow in Fig.3.6.1 left). The neurite in the reconstruction will displayed as a series of blue node, single click on left mouse to select one node, which is highlighted in yellow (yellow circle in Fig.3.6.1 right).

fig 1

1.**Show_position**: show node’s coordinate in the image (global means the coordinate in the large volume dataset, local means the coordinate in a sub-block from the large volume dataset), node’s position in the tree structure (layer id and branch
number), signal intensity value (see Fig.3.6.2).

fig 2

2.**Cut_line** : separate the branch apart at the selected node.

3.**Annotate**: record the position information of the selected node and visualize a marker in the reconstruction (a marker is the yellow circle in Fig.3.6.3).

fig 3

4.**Undo_Annotate**: Cancel the recordation of the selected node.

5.**Insert_point**: Insert a new node between the selected node and its parent node.

6.**Remove_point**: delete the selected node.

7.**Move_point**: pin the middle mouse and move the selected node (yellow square in Fig.3.6.4) to a new position (red square in Fig.3.6.4). After the operation, quit “Move_point” with shortcut key M.

fig4

8.**Recon_parent**: reconnect the selected node from its former parent node to a new parent node.

**Note** the selected node should not be the head node of a branch.

### Operand: Branch

Single click on right mouse in visualization window, and choose “Choose_Line” (red arrow in Fig.3.6.5). Single click on left mouse on the selected neurite (branch), the neurite is highlighted in red.

fig5

1.**Toggle_Trace**: User can decide whether to trace the selected branch or not. If the current branch is selected to be traced, a blue arrow is shown (yellow circle in Fig.3.6.6) by choosing “Toggle_Trace”. Otherwise, if user decide not to trace the branch with blue arrow, then choose “Toggle_Trace” to cancel the procedure.

fig 6

2.**Delete_Branch**: Delete the selected neurite. Shortcut Key : “D”

3.**Sperate_Branch**: The operating type of the selected neurite will be changed to “Tree” type.

4.**Undo**: Withdraw the last operation.

**Note** The operation can only be withdrawn once.

5.
