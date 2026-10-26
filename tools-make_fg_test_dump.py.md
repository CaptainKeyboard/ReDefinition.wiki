# tools/make_fg_test_dump.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_fg_test_dump.py)

## module `tools/make_fg_test_dump.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_fg_test_dump.py#L1)

Writes a synthetic input dump (the format of FrameGenerationDump.cpp) for the
harness replay. The picture is fine grain like a runway, its left half moving right by
&lt;speed&gt; pixels a frame with exact motion vectors, its right half still, with a still
camera and a flat depth. It shows frame generation's output for inputs known to be
right.

Usage: python tools/make\_fg\_test\_dump.py &lt;folder&gt; &lt;speed&gt; [--frames 8]

### function `grain`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_fg_test_dump.py#L22)

Fine grey grain of the size given, as 8-bit values around 110.

### function `main`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_fg_test_dump.py#L33)

Write the frames of the half-moving grain, and their frames.txt, into the folder.

