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
## Consumable Item
## Furniture
## Pet