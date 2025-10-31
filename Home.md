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
- Create a Create a variable of type UAnyShapedTree, for example, `Tree`.
 and A variable of type UAnyShapedTreeNode, for example, `TreeNode` object.
- Assign an `LHCode` value to each `TreeNode`.
- Call the `ProcessInformAuto` function on the node to build the tree automatically.

## 3. Common Blueprint Nodes
| Node | Description |
|---|---|
| `ProcessInformAuto` | Adds / processes a node. |
| `UAnyShapedTree::ResetTree` | Rebuilds the entire tree. |
| `UAnyShapedTree::GetAllActivatedChildrenStruct` | Returns all activated child nodes (excluding the built-in root). |

## 4. Serialization and Deserialization
Serialization: Get the `AlreadyRecorded` array from the Tree variable and save it directly— all your data is contained within this array.
Deserialization: Call the Tree's `ResetTree()` function to reset and deserialize the tree. Simply pass it an array of type `FTreeNodeDescription` (the elements of the `AlreadyRecorded` array are of this type).

## 5.A complete project example.
First, create a variable of type UAnyShapedTree (named Tree; it appears as AnyShapedTree type in Blueprints) inside a class, and assign a value to it in Blueprints (as shown in the image below).
<img width="1544" height="811" alt="781e8e4a5fb1f814e899f36c351d58a2" src="https://github.com/user-attachments/assets/1e83b37e-f8f8-40e2-b496-57c106de54c6" />



For additional APIs, see  
`Source/ArbitraryShapedTreePlugin/Public/AnyShapedTree.h` and  
`Source/ArbitraryShapedTreePlugin/Public/AnyShapedTreeNode.h`.