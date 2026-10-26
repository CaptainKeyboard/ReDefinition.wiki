# tools/analyze_probe.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_probe.py)

## module `tools/analyze_probe.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_probe.py#L1)

Measures what the vessel does to the sky around it in a scene probe
(src/Probe/SceneProbe.cs).

Each variant -- baseline, then each other mod's component or command buffer switched
off -- ran the camera path twice, with the vessel (captures 00, 01, ...) and with its
renderers hidden (h00, h01, ...). The file meta.txt names each capture's phase of the
path (steady, moving left, after it, and so on). On the sky beside the vessel the two
differ only by what the vessel does to it: a halo, a trail. The result is given per
capture, in the image the scene camera holds at the station (opaque, alpha, effects,
after or screen, the finished frame; default screen). It is the 95th percentile of the
difference 1-4, 4-8, 8-16 and 16-32 px from the vessel's silhouette, and 40-80 px as
the floor, then each band over the floor. The band 1-4 px holds the edge's own
antialiasing. Sky is where the image after the scene camera's lighting is still empty
(deferred shading) and the vessel's mask is empty.

The vessel's mask is drawn at the render size; the screen station is cut at the
display size around the same point, so it lines up with the mask only where both
sizes are one (NativeAA, or no upscaler).

The two passes lie seconds apart: run the probe with -redefinitionProbeFreeze, game
time stopped, or clouds and water drifting between them fill every band.

Usage: python tools/analyze\_probe.py &lt;ReDefinitionCaptures\\\\&lt;time&gt;-probe&gt; [station]

### function `read`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_probe.py#L33)

One station of a capture (&lt;prefix&gt;-&lt;name&gt;.bin) as a crop x crop array, or None where it was not written.

### function `grey`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_probe.py#L42)

The station as grey (RGB mean): the screen from 8 bits to 0..1, the others from half floats.

### function `edge_contrast`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_probe.py#L52)

How much more the brightness changes across the mask's edge than elsewhere: the
    vessel drawn in the image where the mask has it. Under 1.5 the station shows no
    vessel there and says nothing.

### function `oriented`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_probe.py#L61)

The image the right way up against the mask: the one whose brightness changes
    most across the mask's edge.

### function `bands`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_probe.py#L76)

The 95th percentile of the difference in each band of distance from the
    vessel. A halo is a band above the floor (the last band), on some part of the
    outline if not all of it, which a mean would average away.

### function `main`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_probe.py#L88)

Print, per variant and capture, the bands of the difference with and without the vessel at the station.

