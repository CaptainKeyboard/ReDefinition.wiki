# tools/make_bar_dump.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_bar_dump.py)

## module `tools/make_bar_dump.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_bar_dump.py#L1)

Writes a synthetic input dump (the format of FrameGenerationDump.cpp) for the
harness replay that stands for the vessel on the pad while the camera turns. The dump
holds a sky with soft cloud structure, depth 0 (nothing drawn, reversed Z), moving
right by &lt;speed&gt; pixels a frame with exact motion vectors. In front of it, still, are
a light bar 60 px wide (the rocket) and a dark pole 6 px wide, both at depth 0.0064
with zero motion, their edges antialiased over one pixel. The inputs are known to be
right, so what frame generation draws beside the bar and the pole is its own.

Usage: python tools/make\_bar\_dump.py &lt;folder&gt; [--speed 30] [--frames 8] [--hard] [--dilate]

### function `clouds`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_bar_dump.py#L24)

Soft noise of the size given: coarse normal noise on a 16 px grid, interpolated bilinearly.

### function `main`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_bar_dump.py#L40)

Write the frames of the moving sky behind the still bar and pole, and their frames.txt, into the folder.

