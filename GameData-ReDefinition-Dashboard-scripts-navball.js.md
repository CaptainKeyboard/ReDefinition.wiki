# GameData/ReDefinition/Dashboard/scripts/navball.js

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js)

### script `GameData/ReDefinition/Dashboard/scripts/navball.js`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L1)

Navball: a sphere seen from the front, turned by the vessel's attitude.
Directions are [north, east, up] unit vectors in the vessel's local frame, as ReDefinition
sends them. The look follows KSP's ball: a thin horizon, the north meridian in orange,
thin meridians every 45 degrees, short pitch ticks every 5 degrees on meridians every 22.5, and
pitch numbers painted on the ball between the meridians.

Everything painted on the ball is drawn once into a texture (an equirectangular map: longitude
across, latitude down). Each frame the graphics card lays that texture onto the turned sphere
(WebGL 2); without WebGL the same texture is looked up per pixel on the CPU. What stands upright
to the player (heading numbers, markers, the vessel's own marker) is drawn on a 2D canvas on top.
Nothing is drawn again while the attitude and the markers stay the same.

### function `dot`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L33)

The dot product of two 3-vectors.

### function `valid`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L35)

Whether v is a 3-vector of finite numbers, as every direction the mod sends must be to be drawn.

### function `rgb`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L37)

A colour [r, g, b] as a CSS rgb() string.

### function `direction`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L40)

The unit vector [north, east, up] at a latitude and longitude of the ball, in degrees.

### function `project`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L46)

Where a world direction lands on the canvas, and how many pixels one degree is there.

### function `paintTexture`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L60)

Paints the ball's texture on its first call (sky and ground, meridians, ticks, horizon, pitch
numbers); every later call hands back the same canvas.

### function `X`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L66)

A longitude's x and a latitude's y on the texture, in pixels.

### function `tick`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L91)

One pitch tick at lat, reaching halfLon degrees of longitude either side of lon; across the
0/360 seam its other part is painted at the map's right edge.

### function `makeGpu`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L174)

Sets up the WebGL 2 renderer, its canvas in stack under the overlay canvas. Null without WebGL 2,
when its shaders fail, or with window.NAVBALL\_FORCE\_CPU set: then the CPU draws the ball.

### function `shader`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L181)

Compiles one shader, throwing its log when it does not compile.

### function `u`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L214)

The location of one of the program's uniforms.

### function `cpuBall`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L245)

Draws the ball on the CPU into ctx, S pixels square: the fragment shader's ray cut and shading per
pixel, looked up in a 2048 x 1024 copy of the texture made on the first call.

### function `overlay`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L292)

Draws what stands upright on the 2D canvas: heading numbers, vector markers, the target marker, the
window's rim and the vessel's own marker.

### function `put`

[line 310](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L310)

Vector markers.
Draws a marker where a direction lands on the ball's near side; nothing for one the mod did not send.

### function `neg`

[line 316](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L316)

The opposite direction, null for one that is not valid.

### function `targetMarker`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L354)

The target: a ring on the ball with a notch pointing where the vessel's top will be there. Drawn
on the ball, so it bends with it.

### function `at`

[line 359](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L359)

d degrees from the target, a degrees round from its top towards its right.

### function `path`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L364)

A path through where the directions land on the canvas, broken where one is on the far side.

### function `steps`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L375)

n + 1 evenly spaced values from a to b.

### function `marker`

[line 388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L388)

The navball's markers, drawn after KSP's: a ring of radius R with ticks and inner strokes,
in units of R so they scale with the ball.

### function `markerShape`

[line 393](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L393)

Draws the marker of one kind centred on cx, cy, R being 4 % of S; extra widens every stroke and
dot by that many pixels.

### function `line`

[line 400](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L400)

A stroke from x1, y1 to x2, y2, in units of R.

### function `ring`

[line 402](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L402)

A circle of radius r R round the marker's centre.

### function `dot(#2)`

[line 404](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L404)

The filled centre dot.

### function `polar`

[line 406](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L406)

The point r R from the centre at deg degrees, clockwise from the right as y points down.

### function `fill`

[line 479](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L479)

Lays a canvas over its whole frame, letting taps through to what lies under it.

### function `setUp`

[line 487](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L487)

The overlay canvas moves into a square frame that takes its place; the GL canvas lies in the
same frame, so the two always cover each other exactly.

### function `readouts`

[line 497](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L497)

The vessel's pitch, heading and roll in degrees, from its attitude.

### function `draw`

[line 508](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L508)

Draws the ball turned by att onto canvas, setting the canvas up on its first call. Returns the
pitch, heading and roll for the readouts; null without a valid attitude, the ball then cleared.

### function `icon`

[line 546](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/navball.js#L546)

A marker as a picture (a data URL, white on transparent) for buttons.

