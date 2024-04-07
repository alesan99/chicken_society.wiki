Getting user inputs is how you allow the player to control the game or minigame.  
All input listeners are specified in engine/input.js

# Mouse
## getMousePos()
Returns the x, y coordinates of the current mouse location.
```js
let [mouseX, mouseY] = getMousePos();
```
## mouseClick(button, x, y)
This will be automatically called when the user clicks down on a mouse button or touches their screen.
* **button:** integer
  * This is the button the user pressed.
  * **0:** Left mouse button
  * **1:** Middle wheel mouse button
  * **2:** Right mouse button
* **x, y**
  * This is where the click happened. These are the x,y coordinates in pixels from the top-left of the game.
## mouseRelease(button, x, y)
This will be automatically called when the user lets go of a mouse button or takes their finger off their screen.
* **button:** integer
  * This is the button the user let go of.
  * **0:** Left mouse button
  * **1:** Middle wheel mouse button
  * **2:** Right mouse button
* **x, y**
  * This is where the click stopped. These are the x,y coordinates in pixels from the top-left of the game.
## mouseScroll(dy)
Currently not enabled for minigames.  
This will be automatically called when the user uses the scroll wheel on their mouse.
* **dy:** integer
  * This is how far the user scrolled. The faster they scroll, the higher this number is.

# Keyboard
## keyPress(key)
This will be automatically called when the user presses down on a key on the keyboard.
* **key:** string
  * Name of the key that was pressed. To see a list of all the key names, look [here](https://developer.mozilla.org/en-US/docs/Web/API/UI_Events/Keyboard_event_key_values).
## keyRelease(key)
This will be automatically called when the user lets go of a key on the keyboard.
* **key:** string
  * Name of the key that was pressed. To see a list of all the key names, look [here](https://developer.mozilla.org/en-US/docs/Web/API/UI_Events/Keyboard_event_key_values).