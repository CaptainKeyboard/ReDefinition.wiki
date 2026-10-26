# src/Upscaler/Rig/UpscalerRig.Hooks.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs)

## class `ReDefinition.Upscaler.UpscalerRig`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L11)

The rig's part for the hooks other mods register (ReDefinition.Api.Hooks,
SharedFrame): motion vectors into the capture, the upscaled image, and an
overlay after the scene.

### field `ReDefinition.Upscaler.UpscalerRig.afterUpscalingBuffer`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L14)

The buffer the after-upscaling handlers record into, made with the first of them and run in Present.

### field `ReDefinition.Upscaler.UpscalerRig.overlayObject`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L19)

The overlay: a camera behind the last camera that draws the scene, made
only while a handler is registered, with a buffer at AfterEverything the
handlers fill as it culls.

### field `ReDefinition.Upscaler.UpscalerRig.overlayCamera`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.overlayBuffer`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.overlayDepthCheck`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L22)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.callMotionVectorHook`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L25)

Cached, so the hooks' calls allocate nothing per frame.

### field `ReDefinition.Upscaler.UpscalerRig.callAfterUpscalingHook`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.callOverlayHook`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.afterUpscalingImage`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.motionVectorHooksFrame`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L32)

The frame the motion vector hooks were recorded for; -1 once RecordInputs has
recorded the capture anew.

### method `ReDefinition.Upscaler.UpscalerRig.OnPreCull`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L38)

Unity calls it on the components of a camera's object before that camera culls:
the rig sits on the scene camera. By then the frame's state is decided
(SharedFrame), which a handler reads, and the distant planets and the active
vessel are placed (ScaledSpaceMotion, VesselMotionVectors).

### field `ReDefinition.Upscaler.UpscalerRig.vesselShadowFrame`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L76)

After every OnPreCull, where Unity has built the shadow cascades from the sun's
direction as it stands now (CameraRedirect): the vessel's shadow for frame
generation, appended to the capture.

### method `ReDefinition.Upscaler.UpscalerRig.OnPreRender`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L80)

The scene camera about to render: once a frame, the vessel's shadow into the capture while the
HUD-less capture was recorded with it.

### method `ReDefinition.Upscaler.UpscalerRig.RecordMotionVectorHooks`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L90)

Into the capture at BeforeImageEffects, after Unity's motion vectors and
EVE's clouds are written into motionVectors.

### method `ReDefinition.Upscaler.UpscalerRig.RunAfterUpscalingHooks(RenderTexture)`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L100)

In Present, once the upscaler has written image, before TUFX's effects after
it and before frame generation's HUD-less copy.

### method `ReDefinition.Upscaler.UpscalerRig.RefreshOverlay`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L117)

From Update: the overlay camera made, placed and taken down as handlers come
and go.

### method `ReDefinition.Upscaler.UpscalerRig.FillOverlay`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L163)

From the overlay camera's OnPreCull: every scene camera of the frame has
rendered, and the handlers see the frame's final camera.

### method `ReDefinition.Upscaler.UpscalerRig.DestroyOverlay`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L172)

Takes the overlay camera down with its buffer, while no handler is registered or with the rig.

### method `ReDefinition.Upscaler.UpscalerRig.ReleaseHooks`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Hooks.cs#L186)

At teardown: the overlay camera and the after-upscaling buffer.

