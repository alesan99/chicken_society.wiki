## "name"
This is the pretty name of the quest.
```json
"name": "Mafia: The first quest."
```
## Progress
The progression of a quest is kept track of by the progress lists.  
Progress lists are lists of numbers. If any of these numbers become equal or greater than the progressFinish list, then the quest will be completed.  
The values of the progress list can be changed by triggers and NPCs in the area file, or by "progressEvents" in this quest file.
```json
"progressDescription": [
    "Learn how to read."
    "Read four books."
]
"progressStart": [
    0,
    0
],
"progressFinish": [
    1,
    4
]
```
## "progressEvents"
(Optional) Unlike using triggers in area files, these events will progress the quest automatically once you do certain things.
* **"type":** eventType
    * **"area"**
      * The quest will progress if you visit an area. You need to specify an area with another property.
    * **"talk"**
      * The quest will progress if you interact with an NPC. You need to specify the NPC with another property.
    * **"clothes"**
      * The quest will progress if you wear certain clothes. You need to specify the NPC with another property.
    * **"nuggets"**
      * The quest will progress if you reach a certain amount of nuggets. You need to specify the nuggets with another property.
    * **"minigame"**
      * The quest will progress if you play a minigame. You can specify the minigame with another property.
    * **"minigameScore"**
      * The quest will progress if you reach a minigame score. You need to specify the minigame and score with another property.
* **"questTaskSet":** 1
    * (Optional) Set the quest progression task to this value.
* **"questTaskAdd":** 1
    * (Optional) Increase the quest progression task by this value.
* **"questTaskDefault":** 0
    * (Optional) If the event isn't satisfactory, the value will be reset to this value. For example, if you need to wear expensive 
* **"condition":** {}
    * (Optional) This event can only occur if this condition is true. See section on [conditions](https://github.com/alesan99/chicken_society/wiki/Making-Areas#condition) below.
* **"area":** areaName
    * (Optional) If you set the type to "area", this will be the area you need to visit to progress.
* **"name":** profileName
    * (Optional) If you set the type to "talk", this will be the NPC you need to interact with to progress.
* **"costGreater":** 0
    * (Optional) If you set the type to "clothes", this is how expensive your clothes need to be.
* **"nuggetsGreater":** 0
    * (Optional) If you set the type to "nuggets", this is how many nuggets you need.
* **"minigame":** minigameName
    * (Optional) If you set the type to "minigameHighscore", this will be the minigame you need to interact with to progress.
* **"score":** minigameScore
    * (Optional) If you set the type to "minigameHighscore", this will be the highscore you need to reach to progress.
```json5
"progressDescription": [
    "Learn how to read."
    "Read four books."
]
"progressStart": [
    0,
    0
],
"progressFinish": [
    1,
    4
],
"progressEvents": [
    { // This will affect the first progress task. As seen above, quest task #1 needs to have the value 1 to be finished.
        "type": "talk",
        "name": "Literacy Teacher", // If you talk to the teacher, you will learn to read.
        "questTaskSet": 1 // Set to 1, the requirement for this quest task to be finished.
    },
    false // There is no progress event that should affect the second task in the progress list. Instead, you should make triggers in the area file.
}
```
## "priority"
(Optional) Is this a story quest? If so, an (!) will appear by the quest name in the quest menu and it will appear at the top of the list.
```json
"priority": true
```
## "hidden"
(Optional) Should this quest be hidden from the quest menu and without notifications?
```json
"hidden": true
```
## "progressDescriptionTaskRequirement"
(Optional) Hides the corresponding progressDescription if progress task hasn't reached the corresponding requirement
```json
"progressDescriptionTaskRequirement": [
	false,
	1
],
```