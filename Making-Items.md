# Item files
Items are located in `website/assets/items`.

All items must have the following files:  
**itemname.png** (The item image)  
**itemname.json** (The configuration file of the item)  

The name you use for these files will be the `id` of the item. Therefore, it should not contain spaces or capitals.

Everytime you add a new item you must start the server first so it is added to the list of items. OR you can add it yourself in `website/assets/items/list.json`

# Image

![tophat](https://github.com/alesan99/chicken_society/assets/8108710/2d49cc13-fd03-4980-871c-4e5a4a36e796)

The image of an item should contain three frames:  
* Front  
* Right  
* Back  

The image will be flipped to represent the Left direction.  
Each frame should be of equal size and vertically separated by 1px.

Note: Pets use a different set of frames

![pillbug](https://github.com/alesan99/chicken_society/assets/8108710/83ac2d31-808d-406d-8a1e-298e37d338e8)


# Configuration file (.json)
Example File:  
```json
{
    "name": "Top Hat",
    "description": "Watch for doorways.",
    "cost": 10,

    "center": [
        [38,44],
        [38,47],
        [38,47]
    ]
}
```
## Basics
### Name
```json
"name": "Name of Item"
```
This is the neat name of the item. This will always be displayed in-game rather than the id (the name of the file).
### Description
```json
"description": "This is text that describes the item."
```
A description of the item. This is displayed when shopping or looking at the item in your inventory.
### Cost
```json
"cost": 1
```
How much this item costs at a shop. This value will also be used to calculate the sell price.

## Clothing
### Center
```json
"center": [
     [32,32],
     [32,32],
     [32,32]
]
```
This is the base/center of the item (as (x,y) coordinate pairs in pixels) for the Front, Right, and Back frame.
This should -not- be the center of the image, it should be the point where the clothing item should be placed on a chicken. For example, the center of a top hat should be the base of the hat.
## Item
### Consumable Item
```json
"consumable": true
```
### Status Effects
```json
"statusEffect": "drunk",
"statusEffectChance": 1.0,
"statusEffectDuration": 30.0
```
Status effects will be activated upon consuming an item (which can be done by equipping it.)
Status effects include:
* "caffeinated" - Makes you walk faster.
* "dead" - Makes you drop dead and immobile for a few seconds.
* "drowsy" - Makes you walk slower.
* "drunk" - Makes it so you can't walk straight.
### Consumable Pet Item
```json
"food": 0.05,
"disease": "addiction"
```
How much this item fill a pet's health bar (out of 1.0) when fed to it.
### Dialogue
You can define a dialogue sequence that shows up when you use the item. Functions the same as [dialogue in areas](https://github.com/alesan99/chicken_society/wiki/Making-Areas#dialogue).

## Furniture
```json
"shape": [-80,-60, 80,-60, 80,60, -80,60],
```
This is the collision shape of the furniture item. It is a [convex polygon](https://en.wikipedia.org/wiki/Convex_polygon) defined as a clockwise list of x,y coordinate pairs.
```json
"shape": [
    [-80,-60, 80,-60, 80,60, -80,60],
    [-80,-60, 80,-60, 80,60, -80,60],
    [-80,-60, 80,-60, 80,60, -80,60]
]
```
(Optional) You can also define separate shapes for each direction.
### Solid
```json
"solid": true,
```
(Optional) Determines if the player should be able to collide with the furniture. Useful for things like beanbags. True by default.
### Wall Item
```json
"walls": true
```
This is a furniture item that can only be placed on a wall.
### Table
```json
"table": true,
"height": 60,
```
This is a furniture item that allows tabletop items to be placed on top of it.
The height is how tall the table is. This value will be used to calculate how high tabletop items will appear on top of it.
### Tabletop Item
```json
"tabletops": true
```
This is a furniture item that can be placed on top of a table.
### Rug
```json
"rug": true
```
This is a furniture item that can only be placed on the floor and can also go under other furniture items.
### Coop Theme
```json
"coopTheme": "coops/blue"
```
This is an item that changes the background of your Coop when it is equipped.
"coopTheme" should point to the image of the background, relative from the `website/assets/areas/` folder.

## Pet
Currently there are no special pet properties.
Make sure you are using right number of pet frames in its image, though.