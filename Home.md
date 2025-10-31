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

## 5.A complete example demonstrating the basic functionality.
1. First, create a variable of type UAnyShapedTree (named `Tree`; it appears as AnyShapedTree type in Blueprints) inside a class, and assign a value to it in Blueprints (as shown in the image below).
![compresskaru_781e8e4a5fb1f814e899f36c351d58a2_1920x1080](https://github.com/user-attachments/assets/dfd84da2-662e-46a4-b6c4-458e4f5e18c7)

2. Second, create a variable of type AnyShapedTreeNode (named `TreeNode`) in the Blueprint where you need it, assign a value to it, and initialize its LHCode.
![compresskaru_e525c96b327058537592370bf5b59e78_1920x1080](https://github.com/user-attachments/assets/8c5c48e9-f048-46e7-982a-4bfde1899d2a)

3. Third, call the ProcessInformAuto function on all TreeNode instances that you want to include in the tree construction. They will then automatically build a complete tree and notify you if any duplicate LHCode values are detected.
<img width="1257" height="617" alt="db698e305b56ca5b498b508cf411db8f" src="https://github.com/user-attachments/assets/82c41fc9-ef19-461d-ae25-1a7d51817850" />

LHCode:
![compresskaru_3a394ae22f70f618251d658e54d13e27_1920x1080](https://github.com/user-attachments/assets/43353acb-6dcf-49dc-a9fd-dcdc0890916c)

If you change "020" to "02", it will automatically detect the issue and report an error, as illustrated in the image below.
Error in Blueprint:
<img width="1223" height="49" alt="image" src="https://github.com/user-attachments/assets/ae8bfc27-b215-47e0-b6c2-e50af348e001" />

Error in console:
<img width="1805" height="190" alt="image" src="https://github.com/user-attachments/assets/6410b143-968c-4329-882c-0e5192175be1" />

5.Save to savegame (or save to archive).

<img width="572" height="319" alt="image" src="https://github.com/user-attachments/assets/047455c9-4255-4592-819b-e656d05b7e23" />

6.Load from savegame.

<img width="627" height="339" alt="image" src="https://github.com/user-attachments/assets/a8b4998f-6808-4d18-b563-9feaa588f8ee" />





For additional APIs,Such as For example, adding custom data and filtering nodes based on specific conditions, see  
`Source/ArbitraryShapedTreePlugin/Public/AnyShapedTree.h` and  
`Source/ArbitraryShapedTreePlugin/Public/AnyShapedTreeNode.h`.

Unreal® Engine and its logo are trademarks of Epic Games, Inc.
Screenshots in this wiki are edited to remove trademarked elements and are provided for educational purposes only.
