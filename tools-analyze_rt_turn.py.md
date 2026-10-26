# tools/analyze_rt_turn.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_rt_turn.py)

## module `tools/analyze_rt_turn.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_rt_turn.py#L1)

Measures the raytracing test player's camera turn (RtTurnRunner).

Each folder is one run (rr, denoiser, plain). Each frame of the turn is compared with the
reference of the same pose, rendered after the camera stood there a while. The mean error
of the tone-mapped luminance is taken over the whole frame. It is also taken over what came
into view in this frame (behind a silhouette or past the frame's edge), over what came into
view within the last four frames, and over the rest. A smear or a ghost left by a temporal filter shows as
error where something just came into view. Unity's motion vectors are checked against
the motion the depth and the cameras give, as Ray Reconstruction relies on them.

Images of the error go into each folder as error\_&lt;frame&gt;.png: the frame, the reference,
the error magnified, and the mask of what came into view.

Usage: python tools/analyze\_rt\_turn.py &lt;folder&gt; [&lt;folder&gt; ...]

## class `Geometry`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_rt_turn.py#L62)

World positions from a frame's depth, and where they lie in another frame.

### function `Geometry.__init__`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_rt_turn.py#L65)

Unprojects every pixel of the depth through the frame's cameras; flip says the rows run bottom up.

### function `Geometry.into`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_rt_turn.py#L80)

Pixel coordinates and view distance of this frame's points in another frame.

### function `read_meta`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_rt_turn.py#L31)

Per frame name in meta.txt: its size, whether Ray Reconstruction produced it, and its view and projection.

### function `load`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_rt_turn.py#L46)

One buffer of a frame (&lt;name&gt;\_&lt;what&gt;.bin) as a float array of the frame's size, or None where it is missing.

### function `luminance`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_rt_turn.py#L55)

Rec. 709 luminance, tone-mapped by y / (1 + y), so bright pixels do not dominate the error.

### function `view_distance`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_rt_turn.py#L93)

The distance along the view axis of every pixel of the depth, in the frame's own camera.

### function `came_into_view`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_rt_turn.py#L100)

Pixels whose surface the frame before did not show: past its edge or hidden.

### function `pick_flip`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_rt_turn.py#L113)

The row order the readback has: the one in which Unity's motion vectors agree with
    the cameras' motion. Which surfaces came into view is the same either way.

### function `motion_error`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_rt_turn.py#L127)

Unity's motion vectors against the camera's motion, in pixels, where both see.

### function `analyse`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_rt_turn.py#L142)

Rows of the errors per turn frame against its reference (all, new, share new, recent, rest, motion, RR),
    and the row order used; writes error\_&lt;frame&gt;.png where much came into view and on every fifth frame.

### function `main`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_rt_turn.py#L192)

Analyse every folder given, print its rows and its pass or fail against the limits; exit 1 if any failed.

