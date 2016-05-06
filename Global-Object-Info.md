#Overview

The "global object," as it has been referred to, is an instance of the _RestaurantStatistics_ class, as defined in _Serializables.cs_. It is created in GlobalController.cs, which is attached to the "GlobalGameController" prefab object. This script checks to ensure there is only one instance regardless of how many GlobalGameController objects are present.

##Requirements
Every scene that reads or alters the globally-stored data MUST have a "GlobalGameController" prefab in the scene.

#Using the Global Instance
##Making a local copy of the global object

Declare the variable at the beginning of the class:

`RestaurantStatistics localPlayerData;`

Then in Start() or Awake() you can get a store a copy of the global instance in it.

`localPlayerData = GlobalControl.Instance.savedPlayerData;`

##Accessing RestaurantStatistics members
Example:

`localPlayerData.currentBalance;`

##Altering data
You can freely alter localPlayerData without it affecting the global instance as long as you don't assign to the global instance again. When you are ready to save back to the global instance, though,  you can do so like this:

`GlobalControl.Instance.savedPlayerData = localPlayerData;`

This will overwrite what is saved globally, so make sure you only do this operation once all the variables you want to change are set and nothing is erroneously or unintentionally changed.