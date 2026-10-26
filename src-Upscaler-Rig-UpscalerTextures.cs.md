# src/Upscaler/Rig/UpscalerTextures.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs)

## class `ReDefinition.Upscaler.UpscalerTextures`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L9)

The rig's textures. They are the 3D stack's image at render size and the upscaler's output at
display size. Then come the rig's own copies of depth and motion vectors, frame generation's
HUD-less copy, and the native handles the proxy is given.

### property `ReDefinition.Upscaler.UpscalerTextures.LowRes`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L12)

The 3D stack's image at render size, with a 24-bit depth buffer: the redirected cameras' target.

### property `ReDefinition.Upscaler.UpscalerTextures.Upscaled`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L14)

The upscaler's output at display size, written by UAV; null in pass-through.

### property `ReDefinition.Upscaler.UpscalerTextures.MotionVectors`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L16)

The rig's copy of the motion vectors at render size (RGHalf).

### property `ReDefinition.Upscaler.UpscalerTextures.DepthCopy`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L18)

The rig's copy of the depth at render size (RFloat).

### property `ReDefinition.Upscaler.UpscalerTextures.HudLess`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L20)

Frame generation's HUD-less image at display size, in the backbuffer's format.

### field `ReDefinition.Upscaler.UpscalerTextures.lowRes`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L23)

The textures behind LowRes and Upscaled.

### field `ReDefinition.Upscaler.UpscalerTextures.upscaled`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerTextures.motionVectors`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L32)

The rig's own copies of depth and motion vectors.

BuiltinRenderTextureType.MotionVectors is valid only inside the rendering
of the camera that produces it; in the presenter camera, where the
dispatch runs, the same identifier names the presenter's own buffers,
which do not exist. A CommandBuffer on the producing camera copies them.

### field `ReDefinition.Upscaler.UpscalerTextures.depthCopy`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerTextures.hudLess`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L34)

(with the comment of the run above)

### property `ReDefinition.Upscaler.UpscalerTextures.UpscaledHandle`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L40)

The proxy hands the rig's textures to its D3D12 device, which relies on
their underlying ID3D11Resource staying the same. Captured once at setup and
compared on demand -- GetNativeTexturePtr flushes the render thread,
so it must never be called per frame.

### property `ReDefinition.Upscaler.UpscalerTextures.LowResHandle`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L42)

LowRes's native texture as captured at setup.

### property `ReDefinition.Upscaler.UpscalerTextures.DepthHandle`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L44)

DepthCopy's native texture as captured at setup.

### property `ReDefinition.Upscaler.UpscalerTextures.MotionHandle`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L46)

MotionVectors' native texture as captured at setup.

### property `ReDefinition.Upscaler.UpscalerTextures.HandleFrame`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L48)

The frame the handles were captured on, for the diagnostics; -1 before.

### method `ReDefinition.Upscaler.UpscalerTextures.Make(Vector2Int,Vector2Int,bool,bool)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L52)

The textures at render and display size; null, or the reason where one
could not be made. No output without an upscaler to write it (passThrough).

### method `ReDefinition.Upscaler.UpscalerTextures.CaptureHandles`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L99)

Asks Unity once for the native handles the proxy is given, after Make.

### field `ReDefinition.Upscaler.UpscalerTextures.nativeWanted`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L112)

The native handles asked for once after the textures are made and again when the
game window has its focus back. Asking synchronises with the render thread, and
once a second that held a frame for up to 18.6 ms (measured 2026-10-06). Lost
textures show in IsCreated each frame, as Unity documents.

### method `ReDefinition.Upscaler.UpscalerTextures.WantNativeCheck`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L115)

Has the next Created ask for the native handles too, as when the game window has its focus back.

### method `ReDefinition.Upscaler.UpscalerTextures.Created(bool,RenderTexture)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L126)

Whether every texture whose native pointer went to the proxy at setup, and extra where
there is one, is still there. Unity: "render texture contents can become "lost" on certain
events, like loading a new level, system going to a screensaver mode, in and
out of fullscreen". They "will become "not yet created" again, you can
check for that with IsCreated function" (ScriptReference, RenderTexture,
2019.4). The rig is rebuilt rather than handing on pointers to what is gone.

### method `ReDefinition.Upscaler.UpscalerTextures.ReleaseImages`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L148)

Released only once the cameras are restored: until then they still render
into lowRes, and Unity reports "Releasing render texture that is set as
Camera.targetTexture!".

### method `ReDefinition.Upscaler.UpscalerTextures.ReleaseInputs`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerTextures.cs#L155)

Releases the copies of motion vectors and depth and the HUD-less image.

