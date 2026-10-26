# tools/build_rt_player.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/build_rt_player.py)

### module `tools/build_rt_player.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/build_rt_player.py#L1)

Builds and runs the raytracing test player (docs/development/raytracing.md,
"Testing without the game").

It copies ReDefinition's raytracing sources and shaders into the player's Unity
project, has Unity 2019.4.18f1 build the player in batch mode, puts the proxy
(dxgi.dll) beside it, and runs it four times: with forward rendering, with Unity's own
deferred lighting, with Deferred's lighting shaders from the installed game (skipped
where Deferred is not installed), and the budget at DLSS Quality's render size. The
player's checks come back from its log.

    python tools/build\_rt\_player.py [--unity &lt;Unity.exe&gt;] [--ksp &lt;KSP folder&gt;] [--no-build]

Exits 0 when every check of every run passed.

### function `copy_in`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/build_rt_player.py#L79)

Replace the player's Assets/Linked with fresh copies of SOURCES, and the SHADERS in its Resources.

### function `build`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/build_rt_player.py#L92)

Build the player with Unity in batch mode and put the proxy beside it; exits with the log's errors if it fails.

### function `run`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/build_rt_player.py#L108)

Run the player once (five minutes at most), print its RTPLAYER lines and say whether all checks passed.

### function `turn`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/build_rt_player.py#L129)

Record the camera turn in each variant, measure them with analyze\_rt\_turn.py; 0 when all ran and passed.

### function `upscale`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/build_rt_player.py#L162)

Record the turn natively and through each upscaler at two scales, measure them with analyze\_upscale\_turn.py;
    0 when all ran and passed.

### function `main`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/build_rt_player.py#L195)

Build the player unless --no-build, then run the turn, the upscaler turn, one check or all the runs.

