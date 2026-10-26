# tools/side_by_side.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/side_by_side.py)

## module `tools/side_by_side.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/side_by_side.py#L1)

Shots of the same names from two light probe runs side by side, one picture each,
captioned: as with Scatterer and without it.

Usage: python tools/side\_by\_side.py &lt;left run folder&gt; &lt;right run folder&gt; &lt;out folder&gt;
      [--labels "with Scatterer" "without Scatterer"] [name ...]

### function `main`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/side_by_side.py#L13)

Write one captioned picture per shot name found in both runs (or named) into the out folder.

