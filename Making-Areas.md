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
* **"speechBubble":** ["random line 1", "random line 2", ...]
    * A list of random chat bubbles that the NPC will say when the player interacts with them.
* **"shop":** {}
    * (Optional) A list of items the NPC sells. A Buy button will appear when you interact with the NPC.
      * "name": "Shop Name"
        * Name of the shop. This will be displayed on the shop menu.
      * "items": {}
        * List of which items are sold. Write the name and set it to true.
        * ```"ItemName": true ```
* **"dialogue":** {}
    * (Optional) A talk button will appear when you interact with the NPC. See section on dialogue below.
* **"condition":** {}
    * (Optional) The NPC will only appear if this condition is true. See section on conditions below.


## "triggers"
* "x"
* "y"
* "shape": [x1,y1, x2,y2, x3,y3]
    * A list of clockwise points defining the shape of the trigger
* "click": true
    * (Optional) Can you click to activate it?
* "icon": true
    * (Optional) Will make an icon [!] appear above the trigger when the player is over it.
    * To customize it, make it an object:
        * "icon": {"frame": 1, "x": 0, "y": 0}
        * frame - Corresponds to the frames on the image assets/action.png
        * x, y - coordinates relative to the position of the trigger.
* "action": "minigame"
    * What will happen when trigger is activated?
* "minigameName": "name"
    * If action is "minigame", this minigame will start
* "condition": {}
    * (Optional) The Trigger will only appear if this condition is true. See section on conditions below.
* "sprite": {}
    * (Optional) Will create a Sprite (aka image) attached to the trigger. A Trigger Sprite is defined the same way as a normal Sprite.
## "sprites"
Sprite are images that are displayed on top of the background of an Area. These can be animated and/or overlap the player.

## "condition"
This can only be used inside of other objects.
WIP
## "dialogue"
This can only be used inside of other objects.
WIP