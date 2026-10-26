# tools/replay_measure.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/replay_measure.py)

## module `tools/replay_measure.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/replay_measure.py#L1)

Cuts a replay recording (tools/replay\_fg.ps1) to the replay window and deletes the
rest. It names each frame after the dumped frame it shows or the pair it was generated
between. It prints the detail of the runway and of the vessel.

Usage: python tools/replay\_measure.py &lt;recording folder&gt; &lt;dump folder&gt;

### function `dump_frames`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/replay_measure.py#L16)

The dump's frames as grey at half size, as the replay shows them: the presented frame where dumped, else the
    HUD-less colour.

### function `detail`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/replay_measure.py#L36)

The mean absolute Laplacian of a grey image: how much fine detail it holds.

### function `main`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/replay_measure.py#L41)

Find the replay window in the recording, crop and name each frame real-&lt;n&gt; or generated into client/, delete
    the originals and print the runway's detail, the shadow edges and the large-scale deviation.

### function `large_scale`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/replay_measure.py#L85)

Generated frames against the mean of their rendered neighbours, the grain
    softened away: what is left are patches and ghosts, in the lower part of the
    picture where the ground is.

### function `blur`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/replay_measure.py#L103)

The image blurred by a separable Gaussian of standard deviation s pixels, edges extended.

### function `shadow_edges`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/replay_measure.py#L113)

Generated frames against the mean of the two rendered frames around them,
    softened so the grain does not count, at the edges of shadows on the moving ground.

