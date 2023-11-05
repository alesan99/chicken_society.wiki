Take a look at **render.js**, it contains all rendering functions.
Rendering functions can be called from DRAW.

Because of how the game loop works, everything needs to be redrawn every frame (usually 60FPS).

The game resolution is 1024 x 576 pixels

## Color

Setting the color will tint whatever is rendered next.

* **DRAW.setColor**( r, g, b, a=1.0 )

The color is defined in [RGB](https://www.rapidtables.com/convert/color/hex-to-rgb.html)

a is the alpha transparency value from 0.0 - 1.0

## Shapes
* **DRAW.rectangle**( x, y, w, h, fill )

Fill can be either "fill" or "line". One will be filled in, the other will just be the outline of the shape.
* **DRAW.circle**( x, y, r, fill )

r is radius in pixels.

Fill can be either "fill" or "line". One will be filled in, the other will just be the outline of the shape.
* **DRAW.polygon**( points, fill )

Points is a list of points in the order `[ x1,y1, x2,y2, x3,y3 ... ]`

Fill can be either "fill" or "line". One will be filled in, the other will just be the outline of the shape.

## Images
Images are mainly loaded in assets.js, but you can create them anywhere.
```javascript
IMG.imageName = new RenderImage("assets/image_name.png")
```
After the image is loaded, it can be passed to the following function for rendering.
* **DRAW.image**( img, anim, x, y, r = 0, sx = 1, sy = 1, ox = 0, oy = 0 )

anim is the section of the image that will be drawn: [x, y, width, height]. Put null if you want to draw the entire image.

## Text
Fonts are mainly created in assets.js.
```javascript
FONT.fontName = new RenderFont("Arial", 20)
```
The font can be passed to the setFont function.
* **DRAW.setFont**( font, outline )

Font is a RenderFont object

Set outline to true for a black thick outline. This is more expensive to render.
* **DRAW.text**( string, x, y, align="left" )