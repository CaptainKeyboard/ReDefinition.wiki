# tools/analyze_flip.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_flip.py)

### module `tools/analyze_flip.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_flip.py#L1)

Frame generation's frames against rendered ones, with NVIDIA's FLIP.

Takes the two recordings of tools/flip\_probe.ps1: the reference (no frame
generation, the camera sweep at half step) and the run with frame generation
(full step). Every frame of the second is matched to the reference frame showing
the same camera pose -- the one closest in a cheap downscaled comparison, then the
best of the closest few by FLIP -- and its FLIP error against that one taken.

In the reference a rendered frame stands at every half step: frames of the
frame-generation run that match an even reference frame stand between two of the
game's frames (generated), odd ones on a game frame (rendered) -- the sweep's
first step is reference frame 1. Both groups are reported apart; what frame
generation adds is the difference between them. Scene animation (clouds, water)
differs between the two runs and sets the floor both groups share.

    python tools/analyze\_flip.py &lt;reference folder&gt; &lt;generated folder&gt; [--out &lt;folder&gt;]
        [--ppd 67] [--candidates 3]

Writes flip.txt (one line a frame) and the FLIP error maps of the five worst
frames of each group into --out (default: &lt;generated folder&gt;/flip).

### function `load_folder`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_flip.py#L31)

The recording's PNG frames as RGB arrays (0..1), repeats dropped, and per frame its name and game frame
    from frames.txt (-1 where it has none).

### function `small`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_flip.py#L57)

The image averaged over 8x8 blocks, for the cheap first match against the reference.

### function `main`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_flip.py#L63)

Match every generated frame to its reference pose, write flip.txt and the worst error maps, print both groups.

