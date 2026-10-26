# tools/surface_sheet.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py)

## module `tools/surface_sheet.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L1)

The probe's surface images (RtCamera.WriteSurfaceImages) as pictures and figures per region. They show
what the camera's ray met at each pixel, the shine the raytracing gives it (specular colour F0, smoothness),
and the reflected light it traced. Where the same view was shot with the raytracing's light but without its
reflections (mode Light beside Full), they show what the reflections add to the finished picture. Where it
was shot without the raytracing (mode Off), they show how bright each region is there. They also show the
space centre's lawn against the terrain beside it with the raytracing and without.

For each &lt;prefix&gt;-surface.bin in the run folder (the scene probe's views: &lt;shot&gt;-v&lt;i&gt;-Full), the script
writes a sheet &lt;prefix&gt;-sheet.png and a table on the console and in &lt;prefix&gt;-regions.txt. The regions are
RT\_REGION\_\* in RtContract.h, with the space centre's ground split by the shine it gets, its lawn from its
tarmac. The region terrain is the terrain at the drawn surface. The region lawn is the space centre's
ground where it shines (its lawn). The region tarmac is the space centre's ground without shine. The
region blade is a blade or other scatter at the drawn surface. The region behind blade is ground behind a
blade the rays meet in front of the drawn surface. The region nothing is nothing near (far away). The
region other is something else at the drawn surface (buildings, the vessel). The region other missed is
something else in front of the drawn surface.

Needs numpy and Pillow.

Usage: python tools/surface\_sheet.py &lt;run folder&gt; [prefix ...] [--out &lt;folder&gt;]

### function `read_bin`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L42)

One of the probe's surface images (width, height, then RGBA floats) as an array, rows from the top.

### function `linear`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L51)

A screenshot resized to the size, from sRGB to linear light.

### function `luma`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L58)

Rec. 709 luminance of linear RGB.

### function `heat`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L63)

0 .. top as dark blue, green, yellow, red.

### function `regions_of`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L73)

Each pixel's region (RT\_REGION\_\*, -2 for the space centre's ground without shine, 0 for the sky).

### function `label`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L82)

The image with the text drawn white on black at its top left corner.

### function `sheet`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L91)

Write the sheet and the region table of one view into out, and print the table.

### function `main`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/surface_sheet.py#L171)

Make the sheet of every view named, or of every \*-surface.bin in the run folder.

