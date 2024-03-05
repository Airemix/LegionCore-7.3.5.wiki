### SceneScriptText.db2
**Column**|**Description**
:-----:|:-----:
ID|The ID of a member.
Name|The name of a member. Not used in-game.
Script|The Lua script executed.

### SceneScriptGlobalText.db2
Some of these members are also contained in SceneScriptText.
**Column**|**Description**
:-----:|:-----:
ID|The ID of a member.
Name|The name of a member. Not used in-game.
Script|The Lua script executed.

### SceneScript.db2
(I'm unsure how this table interacts with SceneScriptPackageMember.OrderIndex.)
**Column**|**Description**
:-----:|:-----:
ID|ID of a member. Refers to the column ID in SceneScriptText.
FirstSceneScriptID|The ID of a member that comes first in a sequence. 
NextSceneScriptID|The ID of the member that comes next in the sequence.

### SceneScriptPackageMember
**Column**|**Description**
:-----:|:-----:
ID|The ID of the assignment. (Unsure if the game uses this.)
SceneScriptPackageID|The ID of the package to which the member is assigned.
ChildSceneScriptPackageID|Package ID of any non-global members that have needed functions. 
SceneScriptID|The ID of a member. Refers to the column ID in SceneScriptText.
OrderIndex|The order in which members should be played. (Unsure how this interacts with SceneScript.)

### SceneScriptPackage
**Column**|**Description**
:-----:|:-----:
ID|The ID of the package.
Name|The name of the package.