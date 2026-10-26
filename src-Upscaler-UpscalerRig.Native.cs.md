# src/Upscaler/UpscalerRig.Native.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs)

### class `ReDefinition.Upscaler.UpscalerRig`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L10)

The rig's part for the upscalers that run in the dxgi.dll proxy, DLSS, AMD's
DLL and XeSS: the textures handed to it, the packets, and what its state means.

### field `ReDefinition.Upscaler.UpscalerRig.nativeSharpener`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L15)

RCAS after DLSS and XeSS, which sharpen nothing themselves (RcasSharpener):
the upscaler writes into its input, RCAS from there into the output. Only
with sharpening on, which the slider decides at the rig's setup.

### field `ReDefinition.Upscaler.UpscalerRig.nativeSharpenInputHandle`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L16)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.UpscalerRig.NativeStateTrustedAfter`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L32)

DLSS (DlssBridge), AMD's DLL (AmdUpscalerBridge) and XeSS
(XessUpscalerBridge): this frame's packet into the dispatch buffer, where
the proxy upscales it on Unity's render thread. Shown is the proxy's output
once it has reported an upscaled frame; the image without upscaling before
that and after anything stopped it -- never an output nothing has written.
The same jitter and motion vector scale as FSR's, in pixels at render size
(NVIDIA's DLSS Programming Guide, 3.6.1 and 3.7.3; AMD's ffx\_upscale.h;
XessUpscaler.h). DLSS with auto exposure always: there is no exposure value
to hand over (guide 3.9, 3.10). AMD's DLL and XeSS with FSR's auto exposure
as the player set it.

The proxy's state outlives a rig: for the first frames it can still be
the one of the rig before, or of its release. Packets keep going while it
is stopped; the proxy starts again with the next frame that works.

### constant `ReDefinition.Upscaler.UpscalerRig.NativeStoppedSeconds`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L38)

How long a technique may stay stopped before FSR 3 takes its place: one
that has upscaled frames in this rig, and one that has not. Never at the
first -1 -- that can still be the rig's before, until the render thread
has run its release.

### constant `ReDefinition.Upscaler.UpscalerRig.NativeNeverShownSeconds`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.nativeLink`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L45)

The link to the technique in the proxy (null for FSR 3, a bypass or pass-through); packets sent; the last
state noted; whether the proxy's output is shown this frame and was in this rig at all; the reason it
stopped, as last logged; since when it is stopped (-1 while it is not); and when a stopped state is
noted again.

### field `ReDefinition.Upscaler.UpscalerRig.nativeSubmitted`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.nativeState`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.nativeShown`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.nativeEverShown`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.nativeStopped`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.nativeStoppedSince`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.nextNativeCheck`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L52)

(with the comment of the run above)

### method `ReDefinition.Upscaler.UpscalerRig.SubmitNative`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L56)

This frame's packet for DLSS (or Ray Reconstruction), XeSS or AMD's DLL into the dispatch buffer, after
noting the proxy's state; true where the proxy's output is the image to show.

### method `ReDefinition.Upscaler.UpscalerRig.NoteNativeState(int)`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.Native.cs#L169)

On every change of the proxy's state, and once a second while it is
stopped.

