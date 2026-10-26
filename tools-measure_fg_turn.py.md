# tools/measure_fg_turn.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/measure_fg_turn.py)

## module `tools/measure_fg_turn.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/measure_fg_turn.py#L1)

Measures frame generation on the test player's camera turn. It takes each frame it generated
between two frames of the turn against the reference of the pose halfway between them. It
also gives what a reset would show there instead, a copy of the newer frame.

The recording is replay\_fg.ps1's, of a dump turn\_to\_fg\_dump.py wrote from &lt;turn folder&gt;
starting at &lt;first turn frame&gt;. The script replay\_measure.py has named its frames real-&lt;n&gt;
and generated. The references are the turn's mid\_&lt;index&gt; frames, encoded as the dump
encodes the colour and at the replay's half size. Errors are mean absolute differences of
8-bit grey values, over the frame and over its outer tenth on each side.

Usage: python tools/measure\_fg\_turn.py &lt;recording client folder&gt; &lt;turn folder&gt; &lt;first turn frame&gt;

### function `grey`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/measure_fg_turn.py#L22)

An 8-bit image as grey (RGB mean), as floats.

### function `reference`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/measure_fg_turn.py#L27)

A turn frame as the dump encodes it (rows flipped, gamma 2.2, 8 bits), grey, averaged down to half size.

### function `errors`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/measure_fg_turn.py#L35)

The mean absolute difference over the whole frame and over its outer tenth on the left and right.

### function `main`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/measure_fg_turn.py#L44)

Print, per generated frame between two consecutive real ones, its error and the newer frame's against the
    reference halfway, and the newer frame's against its own pose as a check.

