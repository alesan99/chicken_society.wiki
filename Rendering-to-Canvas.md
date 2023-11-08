Take a look at **render.js**, it contains all rendering functions.
Rendering functions can be called from DRAW.

Because of how the game loop works, everything is redrawn every frame (usually 60FPS). This means once you call one of these functions, the thing will be immediately rendered at a given position, you cannot go back and change it, you will have to wait until the next frame where it is erased.

The game resolution is 1024 x 576 pixels

## Color

Setting the color will color whatever is rendered next.
```javascript
// This will render a red square
DRAW.setColor( 255, 0, 0 ) // 255, 0, 0 is red in RGB
DRAW.rectangle( 0, 0, 100, 100 ) // Render rectangle at (0,0) with dimensions 100x100 px

```

* **DRAW.setColor**( r, g, b, a=1.0 )

  * r, g, b: Red Green Blue; The color is defined in [RGB](https://www.rapidtables.com/convert/color/hex-to-rgb.html)

  * (Optional) a: the alpha transparency value from 0.0 - 1.0

## Shapes
* **DRAW.rectangle**( x, y, w, h, fill )

  * x, y: the position in pixels from the top left of the screen

  * w, h: the Width and Height respectively

  * (Optional) fill: can be either "fill" or "line". One will be filled in, the other will just be the outline of the shape.

* **DRAW.circle**( x, y, r, fill )

  * r: radius in pixels.

  * (Optional) fill: can be either "fill" or "line". One will be filled in, the other will just be the outline of the shape.
* **DRAW.polygon**( points, fill )

  * points: a list of points in the clockwise order `[ x1,y1, x2,y2, x3,y3 ... ]`

  * (Optional) fill: can be either "fill" or "line". One will be filled in, the other will just be the outline of the shape.

## Images
Images are mainly loaded in assets.js, but you can create them anywhere.

This is how you load a NEW image:
```javascript
IMG.imageName = new RenderImage("assets/image_name.png")
```
After the image is loaded, it can be passed to the following function for rendering.
* **DRAW.image**( img, anim, x, y, r = 0, sx = 1, sy = 1, ox = 0, oy = 0 )

  * img: a RenderImage object; this is the image that will be rendered

  * (Optional) anim: the section of the image that will be drawn: [x, y, width, height] (from the top left of the image; in pixels).

  * (Optional) r: rotation in radians

  * (Optional) sx, sy: the scale horizontally and vertically respectively. 1 is normal, >1 will make it bigger, <1 will make it smaller, negative will flip it.

  * (Optional) ox, oy set the 'center' of the image in percent/100. Default is the top left corner (0, 0). This is useful if you change the rotation or scale of the image around a point rather than the top-left.

## Text
Fonts are mainly created in assets.js. You can also see which fonts I've already made there.
```javascript
FONT.fontName = new RenderFont("Arial", 20)
```

The font can be passed to the setFont function.
* **DRAW.setFont**( font, outline )

  * font: a RenderFont object. If you don't know which font to use then use FONT.caption, its one I already made in assets.js.

  * (Optional) outline: thickness of outline in pixels. This is more expensive to render so avoid it if possible.
* **DRAW.text**( string, x, y, align="left" )

  * string: string to render

  * x, y: Position

  * (Optional) align: How to align the text. Can be "left", "right", or "center"

## Image Animations

Animations have two parts:

A Sprite object: This contains all the frames of an image

An Animation object: This decides which frame will be displayed

### Sprite Object
* new **Sprite**( img, fx=1, fy=1, ox, oy, w, h, ow, oh )

  * img: a RenderImage object, this is the image that will split into different frames
  * fx: Number of frames horizontally
  * fy: Number of frames vertically
  * ox, oy: Where to start splitting the image. Default is (0, 0) top left of the image.
  * w,  h: Width and Height of the frames.
  * ow, oh: Offset Width and Height. This is how far apart each image is, this is usually just the same as width and height of the frame unless your image has borders that you do not want included in your frames.

### Animation Object
* new **Animation**( sprite, fx, fy )

  * sprite: a Sprite object (Remember: the sprite object contains a list of animation frames)
  * (Optional) fx: Initial horizontal frame index (Defaults to 0)
  * (Optional) fy: Initial vertical frame index (Defaults to 0)

* AnimationName.setFrame( fx, fy )

  * fx: The column of the frame you want to see.
  * fy: The row of the frame you want to see.

* AnimationName.getFrame()

  * This returns the section of the image that is the current frame [x, y, w, h]. You can pass this list into DRAW.image() to draw just this section of the image.

* AnimationName.playAnimation( frames, delay, dont_loop )

  * frames: The list of horizontal frame indices. Example: [0, 1, 0] this will play the first frame, second frame, and finally first frame
  * delay: The frame delay or list of frame delays in seconds.
  * (Optional) dont_loop: Set this to the number you want the animation to end at. If you don't set this, the animation will loop infinitely.

* AnimationName.stopAnimation( )

* AnimationName.update( dt )

  You should call this every frame.
  * dt: delta time; all update functions have this so just pass dt

### Playing the animation


```javascript
// Load the image for the first time if you need to.
IMG.imageName = new RenderImage( "assets/image_name.png" )
// Make sprite; split image into 3 horizontal frames. Start at (0,0), each frame is 20x20 pixels, each frame is 20 pixels apart horizontally
mySprite = new Sprite( IMG.imageName, 3, 1, 0,0, 20,20, 20,0 )

myAnimation = new Animation( mySprite )
// Play looping animation in the order frame 1, frame 2, frame 3 with a delay of 1 second
myAnimation.playAnimation( [0,1,2], 1 )

function someUpdateFunction(dt) {
    // Lets assume this function is called every frame
    // Update the animation timer every frame
    myAnimation.update( dt )
}

function someDrawFunction(dt) {
    // Lets assume this function is called every frame
    // Render section of image
    let currentFrameSection = myAnimation.getFrame() // Get section of image [x, y, w, h] in pixels
    DRAW.image( IMG.imageName, currentFrameSection, 0,0 ) // Render IMG.imageName at (0, 0)
}
```

