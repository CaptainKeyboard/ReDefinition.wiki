# tools/fg_dump.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/fg_dump.py)

### module `tools/fg_dump.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/fg_dump.py#L1)

Frame generation's input dump (FrameGenerationDump.cpp): frames.txt and the texture
files beside it, written by the synthetic dumps and turn\_to\_fg\_dump.py and read by
analyze\_fg\_inputs.py.

Per frame, frames.txt has a frame line with the packet's fields, the camera's position
and basis, frame generation's four matrices (row-major) and one line per texture with
its size and DXGI format. The textures lie beside it as colour-NN.bin, depth-NN.bin,
motion-NN.bin and, where there, frame-NN.bin, rows top-down.

### function `number`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/fg_dump.py#L22)

A float as frames.txt writes it: nine significant digits, as short as they allow.

### function `entry`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/fg_dump.py#L27)

The lines of one frame. matrices: the four of MATRICES, 16 values each;
    vectors: position, up, right, forward.

### function `write_index`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/fg_dump.py#L45)

Write the frames' lines as the folder's frames.txt.

### function `read_index`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/fg_dump.py#L51)

frames.txt as a list of frames: index, render, jitter, mvScale, near, far, fov,
    dtMs, flipped, reset, the matrices that are there as flat lists, and textures,
    name -&gt; (width, height, format).

