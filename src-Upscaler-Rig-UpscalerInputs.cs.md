# src/Upscaler/Rig/UpscalerInputs.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs)

## class `ReDefinition.Upscaler.UpscalerInputs`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs#L11)

What the upscalers and frame generation take beside the colour, prepared on the
scene camera. That is the capture buffer at BeforeImageEffects that copies depth and
motion vectors into the rig's textures, the distant planets' motion
(ScaledSpaceMotion) and EVE's clouds (CloudMotionVectors) in those, and the masks
(UpscalerMasks).

### field `ReDefinition.Upscaler.UpscalerInputs.Masks`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs#L14)

The masks, EVE's clouds in the motion vectors and the distant planets' motion, each with its own buffers.

### field `ReDefinition.Upscaler.UpscalerInputs.CloudMotion`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs#L15)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerInputs.ScaledMotion`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs#L16)

(with the comment of the run above)

### property `ReDefinition.Upscaler.UpscalerInputs.Capture`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs#L20)

On the camera that produces depth and motion vectors, where the built-in
identifiers are valid, before the image effects; recorded every frame.

### field `ReDefinition.Upscaler.UpscalerInputs.captureCamera`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs#L22)

The camera the capture buffer was added to, so it can be removed from it again.

### field `ReDefinition.Upscaler.UpscalerInputs.DepthTargets.Global`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs#L28)

\_CameraDepthTexture, Unity's resolved depth buffer, and the depth buffer of the camera's target.

### field `ReDefinition.Upscaler.UpscalerInputs.DepthTargets.Resolved`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerInputs.DepthTargets.Depth`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs#L30)

(with the comment of the run above)

### method `ReDefinition.Upscaler.UpscalerInputs.DepthIdentifier(UpscalerRig.DepthSource)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs#L34)

The depth the capture and the masks read, for the configured DepthSource.

### method `ReDefinition.Upscaler.UpscalerInputs.AttachCapture(Camera,UpscalerTextures,UpscalerRig.DepthSource)`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs#L48)

Puts the capture buffer on cam at BeforeImageEffects, filled once here and recorded anew by Record.

### method `ReDefinition.Upscaler.UpscalerInputs.Record(Camera,UpscalerTextures,UpscalerRig.DepthSource,Vector2Int,bool,bool,bool)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs#L63)

The scene camera's inputs, recorded anew every frame: the masks follow
the renderers in view and their materials. They are recorded earlier in
the frame, in a buffer of their own (UpscalerMasks). The reactive one
copies the scene's depth into the depth copy for itself, and the capture
here copies it again at BeforeImageEffects. So what the upscaler, TUFX and
frame generation read does not depend on the masks.

### method `ReDefinition.Upscaler.UpscalerInputs.DisposeParts`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs#L88)

The buffers and textures of the masks, the clouds and the distant planets.

### method `ReDefinition.Upscaler.UpscalerInputs.ReleaseCapture`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs#L96)

Takes the capture buffer off its camera and frees it; Record needs AttachCapture again after it.

## class `ReDefinition.Upscaler.UpscalerInputs.DepthTargets`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs#L25)

Made once: the capture buffer is recorded every frame.

