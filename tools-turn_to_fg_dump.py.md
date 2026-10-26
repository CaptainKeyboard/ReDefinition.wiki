# tools/turn_to_fg_dump.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/turn_to_fg_dump.py)

## module `tools/turn_to_fg_dump.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/turn_to_fg_dump.py#L1)

Writes frames of the test player's camera turn (RtTurnRunner) as frame generation's
input dump (FrameGenerationDump.cpp), so that tools/replay\_fg.ps1 plays them through frame
generation as it plays the game's.

The colour is the frame as it came out (Ray Reconstruction's in the rr run), clamped and
gamma-encoded into 8 bits as the game's HUD-less image. Depth and motion vectors are as they
were rendered. The dump's rows are top-down, the readback's bottom-up.

Usage: python tools/turn\_to\_fg\_dump.py &lt;turn folder&gt; &lt;dump folder&gt; [first] [last]

### function `main`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/turn_to_fg_dump.py#L21)

Write the turn frames from first to last, with their textures and frames.txt, into the dump folder.

