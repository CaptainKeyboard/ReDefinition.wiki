# tools/surface_sheet.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py)

### module `tools/surface_sheet.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L1)

The probe's surface images (RtCamera.WriteSurfaceImages) as pictures and figures per region: what the
camera's ray met at each pixel, the shine the raytracing gives it (specular colour F0, smoothness), the
reflected light it traced, and, where the same view was shot with the raytracing's light but without its
reflections (mode Light beside Full), what the reflections add to the finished picture; where it was shot
without the raytracing (mode Off), how bright each region is there, and the space centre's lawn against the
terrain beside it with the raytracing and without.

  python tools/surface\_sheet.py &lt;run folder&gt; [prefix ...] [--out &lt;folder&gt;]

For each &lt;prefix&gt;-surface.bin in the run folder (the scene probe's views: &lt;shot&gt;-v&lt;i&gt;-Full), a sheet
&lt;prefix&gt;-sheet.png and a table on the console and in &lt;prefix&gt;-regions.txt. Regions (RT\_REGION\_\* in
RtContract.h; the space centre's ground split by the shine it gets, its lawn from its tarmac):

  terrain        the terrain at the drawn surface
  lawn           the space centre's ground where it shines (its lawn)
  tarmac         the space centre's ground without shine
  blade          a blade or other scatter at the drawn surface
  behind blade   ground behind a blade the rays meet in front of the drawn surface
  nothing        nothing near (far away)
  other          something else at the drawn surface (buildings, the vessel)
  other missed   something else in front of the drawn surface

Needs numpy and Pillow.

### function `read_bin`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L45)

One of the probe's surface images (width, height, then RGBA floats) as an array, rows from the top.

### function `linear`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L54)

A screenshot resized to the size, from sRGB to linear light.

### function `luma`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L61)

Rec. 709 luminance of linear RGB.

### function `heat`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L66)

0 .. top as dark blue, green, yellow, red.

### function `regions_of`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L76)

Each pixel's region (RT\_REGION\_\*, -2 for the space centre's ground without shine, 0 for the sky).

### function `label`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L85)

The image with the text drawn white on black at its top left corner.

### function `sheet`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L94)

Write the sheet and the region table of one view into out, and print the table.

### function `main`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L174)

Make the sheet of every view named, or of every \*-surface.bin in the run folder.

