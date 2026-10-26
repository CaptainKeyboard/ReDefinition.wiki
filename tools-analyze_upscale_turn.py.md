# tools/analyze_upscale_turn.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_upscale_turn.py)

### module `tools/analyze_upscale_turn.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_upscale_turn.py#L1)

Measures the test player's camera turn through each upscaler (RtTurnRunner -upscale).

    python tools/analyze\_upscale\_turn.py &lt;folder&gt; [&lt;folder&gt; ...]

Each folder is one run: the upscaled frames at the display size, their depth at the render
size, and references of each pose rendered at twice the display size without jitter,
averaged down to it. Per run:

\* error: the mean difference of the tone-mapped luminance against the reference, over
  what came into view in the frame (behind a silhouette or past the frame's edge), within
  the last four frames, and over the rest -- a ghost or smear shows in the first two,
  blur and aliasing in the last;
\* settled: the same over the still frames at the end, after ten frames to settle;
\* flicker: how much a still frame differs from the one before, over the still frames at
  the end; the reference does not change at all there.

The masks come from analyze\_rt\_turn.py, from the render size's depth, scaled to the
display size, with the row order in which Unity's motion vectors agree with the cameras.

Each run prints PASS or FAIL against limits of about twice the values measured on
2026-10-03 (LIMITS); the exit code is 1 when a run failed or has no frames.

### function `load_colour`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_upscale_turn.py#L42)

A frame's colour (&lt;name&gt;\_colour.bin, RGBA16F, w x h) as an RGB float array.

### function `load_depth`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_upscale_turn.py#L48)

A frame's depth at the render size, whose width and height follow from the data's size and the aspect.

### function `scale_mask`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_upscale_turn.py#L57)

The mask resized to w x h by nearest neighbour: from the render size to the display size.

### function `analyse`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_upscale_turn.py#L64)

The run's sizes, its new, recent and rest error over the moving frames, settled and flicker over the still
    frames at the end, the per-frame rows and the row order.

### function `main`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_upscale_turn.py#L119)

Analyse every folder given, print a table and a PASS or FAIL per run against LIMITS; exit 1 unless all pass.

