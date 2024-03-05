# Scene Scripts

Scene scripts are chunks of Lua code executed on demand. They can do many things, from creating cinematics to spell effects. One example is the Legion's Fel Mortar in the Battle for the Broken Shore scenario. Scene scripts can be executed entirely client-side, or they can interact with server-side effects.

A scene script consists of individual code chunks. Each chunk is called a _member_. Members are ordered and grouped together into scene script _packages_. When a package is called, it invokes each member in sequence.

Scene script packages can be called by spell (example) or in code via SendSceneScript(). (Note that the value given to both spell and code is the MiscValue for the package in scene_scripts, _not_ the package ID.)

Scene scripts may contain functions that are used in other scene scripts. They can also contain keywords that activate custom serverside code.

Note that just because a scene script is in the db2 does _not_ mean it is used in-game, or even finished! Some have bugs that can only be recovered from by restarting the client.

### Structure

* Most (all?) members are contained in SceneScriptText
* Some members defining functions used in other members are contained in SceneScriptGlobalText
* Members are ordered in SceneScript or SceneScriptPackageMember (not sure which takes precedence)
* Members are assigned to packages in SceneScriptPackageMember
* Packages are given names in SceneScriptPackage (not sure where this is used)
* Packages are assigned MiscValues, which are used to activate each package, in scene_scripts. 
* Also in scene_scripts, packages may be assigned a script that runs when the package code sends certain keywords to the server.

Descriptions of all the DB2 files are available here.

### Activating

* Spells with aura 195 (SPELL_EFFECT_ACTIVATE_SCENE)
* Player::SendSpellScene()

TODO: 

Discuss keywords

Discuss the other scene-handling functions in Player