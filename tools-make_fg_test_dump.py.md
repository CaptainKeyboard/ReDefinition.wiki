# tools/make_fg_test_dump.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_fg_test_dump.py)

### module `tools/make_fg_test_dump.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_fg_test_dump.py#L1)

Writes a synthetic input dump (the format of FrameGenerationDump.cpp) for the
harness replay: fine grain like a runway, its left half moving right by &lt;speed&gt;
pixels a frame with exact motion vectors, its right half still, a still camera and
a flat depth. Frame generation's output for inputs known to be right.

Usage: python tools/make\_fg\_test\_dump.py &lt;folder&gt; &lt;speed&gt; [--frames 8]

### function `grain`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_fg_test_dump.py#L21)

Fine grey grain of the size given, as 8-bit values around 110.

### function `main`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_fg_test_dump.py#L32)

Write the frames of the half-moving grain, and their frames.txt, into the folder.

