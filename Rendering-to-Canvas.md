Take a look at render.js.
Rendering functions can be called from DRAW.

### Color
* DRAW.setColor(r,g,b,a=1.0)

### Shapes
* DRAW.rectangle(x, y, w, h, fill)
* DRAW.circle(x, y, r, fill)
* DRAW.polygon(points, fill)

### Images
Images are mainly loaded in assets.js, but you can create them anywhere.
`IMG.chicken = new RenderImage("assets/chicken.png")`

* DRAW.image(img, anim, x, y, r = 0, sx = 1, sy = 1, ox = 0, oy = 0)

### Text
* DRAW.setFont(font, outline)
* DRAW.text(string, x, y, align="left")