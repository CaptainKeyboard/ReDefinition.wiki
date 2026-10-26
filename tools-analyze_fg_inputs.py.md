# tools/analyze_fg_inputs.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_fg_inputs.py)

## module `tools/analyze_fg_inputs.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_fg_inputs.py#L1)

Checks frame generation's inputs from an input dump (FrameGenerationDump.cpp).

For each pair of consecutive frames in &lt;folder&gt; (the "-inputs" folder beside a screen
recording in ReDefinitionCaptures), it runs three checks.

Motion vectors against the colour: the previous frame's colour, fetched where each
pixel's motion vector says it was, compared with this frame's colour. Also with the
vectors scaled (0.5, 1.5, 2) and with no motion: the scale that fits best is what
the vectors really describe.

Motion vectors against the camera: for a pixel of the still world, the motion that
depth and clipToPrevClip give, as frame generation computes camera motion, compared
with the delivered vector. The two have to agree; frame generation gets both.

Measured motion: block matching of the colour per tile, against the mean vector
there.

Pixels are split by linear depth into near (the vessel, closer than --near metres)
and far (ground and scenery); depth 0 (nothing drawn) is counted apart.

Usage: python tools/analyze\_fg\_inputs.py &lt;folder&gt; [--near 15]

### function `load_frames`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_fg_inputs.py#L34)

The dump's frames from its index, with matrices as 4x4 arrays, colour as grey (RGB mean), depth and
    motion (float16 pairs) read from the per-frame .bin files.

### function `bilinear`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_fg_inputs.py#L57)

The grey image sampled bilinearly at pixel positions x, y (arrays), clamped to its edges.

### function `linear_depth`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_fg_inputs.py#L71)

View distance from device depth through the frame's viewToClip; infinity where nothing is drawn (0).

### function `analyse_pair`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_fg_inputs.py#L80)

Report lines for one frame pair, per depth region (near, far, nothing drawn) on every step-th pixel:
    the colour error with the vectors scaled, the error with camera motion, and vectors against camera motion.

### function `block_motion`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_fg_inputs.py#L147)

Measured motion (to the previous frame) per tile, by block matching.

### function `main`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_fg_inputs.py#L174)

Print the dump's frames, then the analysis of each consecutive pair (and block matching with --blocks).

