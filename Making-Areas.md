# Area Files
All areas must have at least two files:  
**areaname.png** (The background of the area)  
**areaname.json5** (The configuration file of the area)  

# Configuration File (.json5)
## "name"
The proper name of the Area that will be shown in the Map menu in-game.
```json
"name": "Town Square"
```
## "mapLocation"
X and Y coordinates from the top-left of the Map of where the player will appear in the Map Menu. Can be set to false if you don't want their location to be displayed.
```json5
// Location of the Town Square on the map
"mapLocation": [261, 196]
```
## "music"
Name of music track to play when the area is loaded. Do not put the full path or file extension of the music track.  
Currently the music track must be loaded beforehand in assets.js, this may change.  
```json
"music": "music_file_name"
```

## "walls"
Walls are the boundaries of the area, players will not be allowed to walk in these areas. These are defined as a list of [convex polygons](https://en.wikipedia.org/wiki/Convex_polygon).  
Each list inside the "walls" list has points (x,y) in clockwise order making up a polygon.  
Protip: Type the command "/debug" in-game and the coordinates of your cursor will appear on screen.  
```json
"walls": [
    [0,0, 500,0, 500,20, 0,20],
    [0,400, 500,400, 500,420, 0,420]
]
```

## "warps"
A warp is a rectangular region that when touched will teleport the player to another area. Used for doorways and the like.

* **"to":** "area_name"
    * The file name of the area the player will be transported to.
* **"fromWarp"**: "warp_name"
    * (Optional) If the player just got warped to an area from a warp with this name, the player will be placed in front of this current warp.
* **"facing"**: direction
    * "up", "down", "left", or "right". Which direction the warp is facing. Player will be spawned in this direction when warping TO this warp.
* **"x", "y", "w", "h"**
    * **(x, y)** coordinates in pixels.
    * **w** and **h** are the width and height of the rectangular warp in pixels respectively. Use the /debug command to see how it looks in-game.

```json5
"warps": {
    "warpName": {
        "to": "area_name", // Warp to area with file name "area_name"
        "fromWarp": "warp_name_from", // If the player came from the warp "warp_name_from", they will spawn in front of this one.
        "facing": "down" // up, down, left, right.
        "x": 100,
        "y": 100,
        "w": 40, // 40px width
        "h": 40 // 40px height
    }
}
```

## "NPCs"
* **"profile"**: {}
    * The profile determines the appearance of the NPC
      * **"name"**: "NPC Name"
        * The name that will be displayed under the NPC.
      * **"color"**: "#FFFFFF"
        * The color of the NPC in [HEX color code](https://www.color-hex.com/).
      * **"head"**: "itemName" or false
        * Head item that NPC is wearing. Set to false to wear nothing.
      * **"face"**: "itemName" or false
        * Face item that NPC is wearing. Set to false to wear nothing.
      * **"body"**: "itemName" or false
        * Body item that NPC is wearing. Set to false to wear nothing.
* **"x", "y"**
    * (x, y) coordinates in pixels.
* **"facing":** "down"
    * (Optional) "up", "down", "left", or "right". Which direction should the NPC be facing at spawn?
* **"roamRadius":** 50
    * (Optional) NPC will wander around randomly in this radius (In pixels)
* **"interactRange:"** number or [x,y, ...]
    * (Optional) The area relative to the NPC where you can interact with them with keyboard controls.  
The default range radius is 50px.
If you want a more precise region, you can define a shape with a list of coordinates.
* **"speechBubble":** ["random line 1", "random line 2", ...]
    * A list of random chat bubbles that the NPC will say when the player interacts with them.
* **"shop":** {}
    * (Optional) A list of items the NPC sells. A Buy button will appear when you interact with the NPC.
      * "name": "Shop Name"
        * Name of the shop. This will be displayed on the shop menu.
      * "items": {}
        * List of which items are sold. Write the name and set it to true.
        * ```"ItemName": true ```
          * You can set ItemName to a number to specify a specific nugget price, or make it an object {"items": {"gold":1,"silver":20}} to require items in order to buy instead of nuggets
      * "sell": false
        * (Optional) Set this to true to sell items from your inventory. This will disable buying items, and the items list will instead be used to determine which items can be sold and what you get for selling the items.
      * "percentage": 0.75
        * (Optional) For selling, this is how much % of the item's original price you get back for selling the item.
      * "condition": {}
        * Name of the shop. This shop will only appear if this condition is true. See section on [conditions](https://github.com/alesan99/chicken_society/wiki/Making-Areas#condition).
* **"dialogue":** {}
    * (Optional) A talk button will appear when you interact with the NPC. See section on [dialogue](https://github.com/alesan99/chicken_society/wiki/Making-Areas#dialogue) below.
* **"condition":** {}
    * (Optional) The NPC will only appear if this condition is true. See section on [conditions](https://github.com/alesan99/chicken_society/wiki/Making-Areas#condition) below.
```json5
"NPCs": {
    "npcName": {
        // This is a white chicken named "Chicken"
        "profile": {
            "name": "Chicken",
            "color": "#FFFFFF",
            "head": false,
            "face": false,
            "body": false
        }
        "x": 100, // At x coordinate 100
        "y": 100, // At y coordinate 100
        "speechBubble": ["Hello!"], // They will say Hello! when you click on them.
        // When you click the talk button, a dialogue will appear:
        "dialogue": [
            {
                "text": [
                    "I am saying this sentence. I have a lot to say.",
                    "I have more things to say.",
                    "I am finished talking."
                ]
            }
        ]
    }
}
```

## "triggers"
A Trigger is an interactive part of the area. This can be something you can click on or stand on top and press a button.  
These can be used to activate dialogue, to represent an element that progresses a quest, or to start a minigame.
* **"x", "y"**
    * (x, y) coordinates in pixels.
* **"shape":** [x1,y1, x2,y2, x3,y3, ...]
    * A list of clockwise points defining the shape of the trigger
* **"clickable":** true
    * (Optional) Can you click to activate it?
    * Optionally, this can be a shape [x1,y1, x2,y2, x3,y3, ...].
* **"wall":** true
    * (Optional) Should this trigger be solid (aka does it collide with the player)?
* **"icon":** true
    * (Optional) Will make an icon [!] appear above the trigger when the player is over it.
    * To customize it, make it an object:
        * "icon": {"frame": 1, "x": 0, "y": 0}
        * frame - Corresponds to the frames on the image assets/action.png
        * x, y - coordinates relative to the position of the trigger.
* **"action":** actionName
    * What will happen when trigger is activated?
        * "warp"
           * Warps the player to an area. Needs the "area" property as well.
        * "item"
           * Give the player an item. Needs the "item" property as well.
        * "dialogue"
           * Brings up a dialogue prompt. Needs the "dialogue" property as well.
        * "minigame"
           * Starts a minigame. Needs the "minigameName" property as well.
        * "quest"
           * Affects a quest. Needs quest related properties as well.
        * "shop"
           * Opens up a shop for buying items. See dialogue documentation for details.
* **"area":** "areaName"
    * (Optional) If action is "warp", the player will be warped to this area.
* **"item":** "itemName"
    * (Optional) If action is "item", the player will receive one of this item.
* **"minigameName":** "minigameName"
    * (Optional) If action is "minigame", this minigame will start.
* **"dialogue":** {}
    * (Optional) A talk button will appear when you interact with the NPC. See section on [dialogue](https://github.com/alesan99/chicken_society/wiki/Making-Areas#dialogue) below.
* **"questTask":** 0
    * (Optional) The index of the quest's progress list that will be modified.
* **"questTaskAdd":** 1
    * (Optional) The progress at this index of quest "questName" will be increased by this number.
* **"questTaskSet":** 1
    * (Optional) The progress at this index of quest "questName" will be set to this number.
* **"condition":** {}
    * (Optional) The Trigger will only appear if this condition is true. See section on [conditions](https://github.com/alesan99/chicken_society/wiki/Making-Areas#condition) below.
* **"sprite":** {}
    * (Optional) Will create a Sprite (aka image) attached to the trigger. A Trigger Sprite is defined the same way as a normal Sprite.
```json5
"triggers": {
	"examineBookshelf": {
		"x": 200,
		"y": 200,
		"shape": [0,0, 100,0, 100,100, 0,100], // A 100x100px box.
		"clickable": true, // You can click on this trigger to activate it.
		"action": "dialogue",
		"dialogue": [
			{"text": ["(It's a bookshelf. There are many books to read.)"]}
		]
	}
}
```

## "sprites"
Sprite are images that are displayed on top of the background of an Area. These can be animated and/or overlap the player.
* **"image":** "image_name.png"
    * Name
* **"framesx":** 1
    * (Optional) Number of horizontal animation frames.
* **"framesy":** 1
    * (Optional) Number of vertical animation frames.
* **"ox":** 0,
    * (Optional) X coordinate of the first frame inside the image file.
* **"oy":** 0,
    * (Optional) Y coordinate of the first frame inside the image file.
* **"w", "h"**
    * Dimensions of the animation frame/image.
* **"x", "y"**
    * (x, y) coordinates where the image will be displayed in the area.
* **"worldy"**
    * Y coordinate of the bottom of the image. This allows stuff to appear over or underneath this image.
```json5
"sprites": {
	"railingLayer": {
		"image": "railing.png",
		"w": 400, // The image is 400px wide
		"h": 100, // The image is 400px tall
		"x": 200, // The image should be rendered at these coordinates.
		"y": 200,
                "worldy": 300 // This is where the bottom of the railing is in the area. The railing will appear over the player after this point.
	}
}
```

## "condition"
A condition determines if an object (or other things like dialogue) should appear or not. For example: "egg1" should only appear if the quest "egg_hunt" is active and if egg1 hasn't been collected yet.  
This can only be used inside of something that supports conditions, like objects and dialogue.
Multiple conditions can be used if you put them into a list like this: `[{"item": "item1"}, {"item": "item2"}, ...]`
* **"quest":** "questName"
    * This is the name of the quest that will be checked.
* **"questTask":** 0
    * (Optional) The index of the quest's progress list that will be checked.
    * This can also be a list of multiple indices [0, 1, ...]. All of these tasks will be checked.
* **"questTaskValue":** 1
    * (Optional) the progress value in the "questTask" must be equal to this.
    * This can also be a list of multiple values [1, 1, ...]. All of the tasks defined above have to match these values.
* **"questTaskValueLessThan":** 1
    * (Optional) the progress value in the "questTask" must be less than this.
    * This can also be a list of multiple values [1, 1, ...]. All of the tasks defined above have to be less than these values. You can skip a value by putting in false.
* **"questTaskValueGreaterThan":** 1
    * (Optional) the progress value in the "questTask" must be greater than this.
    * This can also be a list of multiple values [1, 1, ...]. All of the tasks defined above have to be greater than these values. You can skip a value by putting in false.
* **"questCompelete":** true
    * (Optional) The object will only appear if the quest is complete.
    * If you set this to false, then the object will only appear if the quest ISN'T complete.
* **"questActive":** true
    * (Optional) The object will only appear if the quest is active.
    * If you set this to false, then the object will only appear if the quest ISN'T active.
* **"item":** "itemName"
    * (Optional) The object will only appear if the player has this item.
* **"isResponse":** true
    * (Optional) This condition will never be true. This is used for dialogue responses because you don't want them to show up ever, unless you go explicitly activate that specific response.
* **"hasPet":** true
    * (Optional) The object will only appear if the player current has a pet following them. Setting this to false will do the opposite.
* **"petRaceStarted":** true
    * (Optional) The object will only appear if a pet race has started.
* **"optional":** true
    * (Optional) Used when you have multiple conditions. This specific condition isn't required for the overall condition to be evaluated as true.
```json5
"triggers": {
	"examineBookshelf": {
		"x": 200,
		"y": 200,
		"shape": [0,0, 100,0, 100,100, 0,100], // A 100x100px box.
		"clickable": true, // You can click on this trigger to activate it.
		"action": "dialogue",
		"dialogue": [
			{"text": ["(It's a bookshelf. There are many books to read.)"]}
		],
		// You should only be able to read bookshelf if you learned how to read.
		"condition": {
			"quest": "learn_to_read",
			"questComplete": true
		}
	}
}
```

## "dialogue"
Dialogue is a list of possible text sequences. Dialogue at the top of the list has the highest priority when the game is choosing what to display.
This can only be used inside of other objects.
* **"text":** ["This is sentence 1.", "This is sentence 2", ...]
    * This is the name of the quest that will be checked.
* **"condition":** {}
    * (Optional) The dialogue will only activate if this condition is true. See section on [conditions](https://github.com/alesan99/chicken_society/wiki/Making-Areas#condition) below.
* **"quest"**: "questName"
    * (Optional) This quest's progress will be modified.
* **"questTask":** 0
    * (Optional) The index of the quest's progress list that will be modified.
* **"questTaskAdd":** 1
    * (Optional) The progress at this index of quest "questName" will be increased by this number.
* **"questTaskSet":** 1
    * (Optional) The progress at this index of quest "questName" will be set to this number.
* **"startQuest":** "questName"
    * (Optional) This quest will be started after text is finished being displayed.
* **"warp":** "areaName"
    * (Optional) The player will be warped to this area.
* **"warpFrom":** "warpFromId"
    * (Optional) This warp will have use this id. Useful if you want the player to spawn in a particular spot.
* **"randomDialogue":** true
    * (Optional) A random line will be chosen from the list of text.
* **"responses":** []
    * (Optional) A list of responses that will open up another dialogue sequence depending on what you choose.
    * Each response in the list is an array with the following properties:
        * "text": "Yes"
           * The text that will be dislayed on the response button.
        * "to": "dialogueID"
           * Choosing this response will send you to the dialogue block with this ID.
        * "condition": {}
           * (Optional) This response will only appear if this condition is met. See section on [conditions](https://github.com/alesan99/chicken_society/wiki/Making-Areas#condition).
        * "addToServerMessage": any
           * (Optional) This value will be added to the server message currently being built. The message needs to be sent separately.
* **"id"**: "string"
    * (Optional) This will be used as an identifier for responses.
* **"to"**: "string"
    * (Optional) Jump to this dialogue block after the current one is finished. Useful for having different speakers during a conversation.
* **"serverMessage"**: any
    * (Optional) This value will be sent to the server. Currently only used for interacting with pet races (which are server-side).
* **"serverMessageHeader"**: string
    * (Optional) Describes the contents of the serverMessage
* **"sendServerMessage"**: true
    * (Optional) Sends the server message now. 
    
```json5
"triggers": {
    "examineBookshelf": {
        "x": 200,
        "y": 200,
        "shape": [0,0, 100,0, 100,100, 0,100], // A 100x100px box.
    	"clickable": true, // You can click on this trigger to activate it.
    	"action": "dialogue",
    	"dialogue": [
    	    // This dialogue will only be activated if you completed the "learn_to_read" quest.
    	    {
    	    	"text": ["(I know how to read! I am going to read one of these books.)"]
    	    	// Check if you have learned how to read.
    	    	"condition": {
    	    	    "quest": "learn_to_read",
    	    	    "questComplete": true
    	    	},
    	    	// After this dialogue is done, start the "read_a_book" quest.
    	    	"startQuest": "read_a_book"
            },
    	    // Otherwise, display this dialogue
    	    {
    	    	"text": ["(I don't know how to read.)"]
    	    }
        ]
    }
}
```