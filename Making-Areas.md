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
* **"to":** "areaName"
    * The area the player will be transported to.
* "fromWarp": "warpName"
    * If the player just got warped to an area from a warp with this name, the player will be placed in front of this current warp.
* "facing": "down"
    * Which direction the warp is facing. Player will be spawned in this direction when warping TO this warp. "up", "down", "left", "right"
* "x"
* "y"
* "w"
* "h"

## "NPCs"
* "profile": {}
* "x"
* "y"
* "facing": "down"
    * Which direction should the NPC be facing at spawn?
* "roamRadius": 50
    * (Optional) NPC will wander around this radius
* "dialogue": ["random line 1", "random line 2"]
    * A list of random dialogue that the NPC will say when the player is close to them.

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
    * If action is "minigame", this minigame will start
* "sprite": {}
    * (Optional) Will create a Sprite (aka image) attached to the trigger. A Trigger Sprite is defined the same way as a normal Sprite.
## "sprites"
Sprite are images that are displayed on top of the background of an Area. These can be animated and/or overlap the player.