Welcome to the ArbitraryShapedTreePlugin wiki!
# ArbitraryShapedTreePlugin Documentation

## 1. Installation
1. Download the Whole folders from this repository.
2. Copy the entire folder to `YourProject/Plugins/`.
3. Open `.uproject` → if a rebuild prompt appears, click **Yes**.
4. Restart Unreal Engine, then enable **ArbitraryShapedTreePlugin** in  
   `Edit → Plugins → Programming`.

## 2. Quick Start
- Open any Blueprint.
- Create a `Tree` and `TreeNode` object.
- Assign an `LHCode` value to each `TreeNode`.
- Call the `ProcessInformAuto` function on the node to build the tree automatically.

## 3. Common Blueprint Nodes
| Node | Description |
|---|---|
| `ProcessInformAuto` | Adds / processes a node. |
| `UAnyShapedTree::ResetTree` | Rebuilds the entire tree. |
| `UAnyShapedTree::GetAllActivatedChildrenStruct` | Returns all activated child nodes (excluding the built-in root). |

For additional APIs, see  
`Source/ArbitraryShapedTreePlugin/Public/AnyShapedTree.h` and  
`Source/ArbitraryShapedTreePlugin/Public/AnyShapedTreeNode.h`.