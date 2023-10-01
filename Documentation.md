Structure:

* Landing Page (Displays game canvas)
* -> main.js (Controls game loop and renders to game canvas)
* --> **world.js** (Move your character around an environment (area) with collision detection)
* ---> world folder (contains area data, including collision, objects, and graphics information)
* ----> objects folder (contains object subclasses, )
* -----> character (A player or NPC character)
* ------> player (A controllable object that can be hooked to a character)
* -----> door (Teleports a player to an area if touched)
* -----> wall (Collides with characters to stop them from moving)
* ----> Box2DWeb (Library that can possibly used for polygonal collision?)
* ---> **hud.js** (Display useful information and buttons/GUI elements on top of screen)
* ----> HUD folder (Contains different HUD layouts)
* -----> Chat HUD (Input field for typing chat messages and emotes)
* ----> gui.js (Different GUI elements are stored here (buttons, dropdowns, text & number input fields, sliders))
* ---> **menu.js** (A nearly full screen window pop up for stuff (like a login screen) )
* ----> menu folder (Different menu layouts)
* -----> Login (Login screen to save game data (Possibly should be a different webpage?) )
* --> sprite.js (A render-able image, with options to display different frames and animate different states)
* --> Input.js (Library to handle user keyboard, mouse, and touch inputs)
* --> PixiJS (Library that can possibly be used to render stuff)
* -> Netplay (Clients connect to server > Server collects every player's character, position and sends it out to every client)
* --> client.js (connects to a server (TODO: determine who to connect to?))
* --> server.js (collects information from all clients)
* --> relay.js (client sends out player's character data and position; server relays information to all clients)
* --> Socket.io (Library that can be possibly be used for netplay and storing login data)
* Save Data
* -> LocalStorage (Stores player data locally (as strings) to a browser)
* -> Login (Sends player data to a server for back-up)
* -> **Player Data**
* --> Name
* --> Money
* --> Clothes & Customization
* --> House layout
* --> Settings (Volume, etc.)
* Assets
* -> Characters
* --> Chicken
* ---> Clothing Items
* ----> Hats
* ----> Clothes
* -> GUI
* --> Buttons etc.
* -> HUD
* -> World
* --> Lobby
* --> Shop
* --> Minigames?
* --> Player's house