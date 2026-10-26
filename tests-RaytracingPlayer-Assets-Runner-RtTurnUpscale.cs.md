# tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs)

### class `ReDefinition.RaytracingPlayer.RtTurnPass`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L15)

The turn through one of the upscalers, as UpscalerRig sends each: FSR 3 through its
Unity port, DLSS and AMD's upscaler through the proxy (DlssBridge,
AmdUpscalerBridge). The camera renders at the render size with the upscaler's
jitter; the frame kept is the upscaled one, at the display size.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.upscaler`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L19)

The upscaler asked for, the display and render sizes, the jitter's phase count, the upscaled target with
its native handle, FSR 3's context and dispatch, the frames upscaled, and a reset asked for the next.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.displaySize, renderSize`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L20)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.jitterPhases`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L21)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.upscaled`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L22)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.upscaledHandle`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L23)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.fsr`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L24)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.fsrDispatch`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L25)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.lastUpscaledFrame`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L26)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.upscaledFrames`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L27)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.ResetUpscaler`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L28)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.jitterSign, motionSign`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L31)

Counter-checks of the conventions UpscalerRig hands on (-jitterSign, -motionSign:
"x", "y" or "xy" negated): the right ones measure best.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Signs(string)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L34)

The sign per axis an argument's value negates: -1 on the axes it names.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.UpscalerProblem`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L40)

Why the upscaler could not be set up or dispatched, for UpscalerFailure.

### property `ReDefinition.RaytracingPlayer.RtTurnPass.Upscaling`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L43)

Whether an upscaler is asked for, not the native render.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.reactiveHandle, transparencyHandle`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L47)

-masks: empty reactive and transparency masks for AMD's upscaler, as the rig
hands its own; empty, they leave the image as it is without them.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.EmptyMask(Vector2Int,string)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L50)

A mask of the size cleared to nothing, by its native handle.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.sharpener`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L63)

RCAS after Ray Reconstruction with its input's native handle, the -sharpness given (-1 without), and
whether -sharpness was looked for yet.

### field `ReDefinition.RaytracingPlayer.RtTurnPass.sharpenInputHandle`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L64)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.sharpness`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L65)

(with the comment of the run above)

### field `ReDefinition.RaytracingPlayer.RtTurnPass.sharpenerLooked`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L66)

(with the comment of the run above)

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Sharpener`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L69)

RCAS after Ray Reconstruction where -sharpness is given, into the result.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.SetJitter(bool)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L89)

Switches the camera's jitter on or off.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.InitUpscaler(string,Vector2Int,Vector2Int)`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L96)

Sets the turn up for the upscaler named (-upscale: native, fsr3, dlss or amd) at the two sizes: the
sign checks, the jitter's phase count, and for an upscaler the display-size target and AMD's empty masks.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.FsrShaders(string)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L124)

FSR 3's compute shaders from ReDefinition's bundle, as ShaderBundle loads them
in the game: the HDR set, accumulation without sharpening.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.DlssQuality`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L163)

DLSS's quality value for the render scale, as DlssBridge.Quality maps the modes:
performance 0, balanced 1, quality 2, ultra performance 3, DLAA 5.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.Upscale(CommandBuffer,float)`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L174)

Into command: the upscaled frame from colour, depth and motion at the render size.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.UpscalerFailure`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L277)

Why the upscaler did not upscale the turn, or null where it did or none is asked for.

### method `ReDefinition.RaytracingPlayer.RtTurnPass.UpscalerState`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/RtTurnUpscale.cs#L287)

The upscaler's state as the proxy reports it: above 0 running, below stopped.

