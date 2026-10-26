# tools/analyze_renderdoc_pair.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_renderdoc_pair.py)

## module `tools/analyze_renderdoc_pair.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_renderdoc_pair.py#L1)

Finds the stage of a frame that changes the sky beside the vessel. It works from two
RenderDoc captures of the same camera pose, with the vessel and with its renderers
hidden (tools/renderdoc\_probe.ps1). Each is split into stages by
tools/renderdoc\_stages.py with the tags "with" and "without".

The stages of the two are matched by shader, from the last deferred lighting on. For
each stage it takes the relative difference of the two in bands of distance from the
vessel. It looks on the sky (nothing drawn in either capture's depth) and outside the
vessel (where the capture with it is nearer). The band 1-4 px holds the edge's own
antialiasing. A band beyond it above the far ones is a halo, and the first stage where
it appears is the one that makes it. The pose check comes first: the horizontal and
vertical shift that best matches the two finished frames on the scenery right of the
vessel, which has to be (0, 0).

Usage: python tools/analyze\_renderdoc\_pair.py &lt;folder&gt; [--stat p95|median]

### function `stages`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_renderdoc_pair.py#L30)

The stages listed in &lt;tag&gt;.txt (renderdoc\_stages.py) that wrote the frame's colour target: index and shader name.

### function `colour`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_renderdoc_pair.py#L40)

A stage's colour target (&lt;tag&gt;\_&lt;index&gt;.dds, RGBA16F) as an RGB float array.

### function `depth`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_renderdoc_pair.py#L47)

The capture's depth buffer (&lt;tag&gt;\_depth.dds) without its stencil.

### function `pose_shift`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_renderdoc_pair.py#L54)

The shift (x, y) in pixels that best matches the two finished frames on the scenery right of the vessel.

### function `main`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_renderdoc_pair.py#L64)

Check the pose, match the stages from the last deferred lighting on and print each one's difference by band.

