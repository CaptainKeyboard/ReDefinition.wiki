# src/Upscaler/Rig/UpscalerCameras.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs)

## class `ReDefinition.Upscaler.UpscalerCameras`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs#L12)

The rig's cameras: the 3D stack redirected into the render-size texture
(CameraRedirect), and the presenter camera behind it that writes the result into
the frame buffer before the UI cameras draw on top (UpscalerPresenter).

### field `ReDefinition.Upscaler.UpscalerCameras.SceneCameras`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs#L25)

Every camera that contributes to the 3D image. UI and vector cameras
stay out: they draw at full resolution on top of the upscaled image.

The list follows KerbalVR, which redirects the same stack into its own
RenderTextures.
Flight external: GalaxyCamera, Camera ScaledSpace, Camera 00.
Flight IVA: plus InternalCamera.
Editor: GalaxyCamera, sceneryCam, Main Camera, markerCam.
Main menu: GalaxyCamera, Landscape Camera.

FXCamera and FXDepthCamera draw no part of the scene image and stay out.

### method `ReDefinition.Upscaler.UpscalerCameras.IsSceneCamera(string)`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs#L33)

Whether the camera of this name belongs to the 3D stack the rig redirects.

### field `ReDefinition.Upscaler.UpscalerCameras.redirects`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs#L39)

The redirect on each camera of the stack, and the presenter camera's object, camera and component.

### field `ReDefinition.Upscaler.UpscalerCameras.presenterObject`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerCameras.presenterCamera`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerCameras.presenter`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs#L42)

(with the comment of the run above)

### property `ReDefinition.Upscaler.UpscalerCameras.Redirects`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs#L45)

The redirects of this stack, in the order of SceneCameras; read by the rig's inputs and diagnostics.

### property `ReDefinition.Upscaler.UpscalerCameras.Presenter`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs#L51)

The presenter camera, or null.

### method `ReDefinition.Upscaler.UpscalerCameras.Redirect(RenderTexture,UpscalerRig)`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs#L58)

The 3D stack into target, and the presenter for rig behind it; false where no
camera of the stack is there.

### method `ReDefinition.Upscaler.UpscalerCameras.RenderedProjection(Camera,Matrix4x4)`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs#L113)

The projection a camera of the stack rendered this frame with, its jitter in it;
false where it was not jittered.

### method `ReDefinition.Upscaler.UpscalerCameras.LendScreens(List<CameraRedirect>)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs#L127)

For UnityMouseEvents: each redirected camera lends its screen for the
length of Unity's mouse event pass; those that did go into lent.

### method `ReDefinition.Upscaler.UpscalerCameras.VisibleLayerMask`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs#L138)

The layers the redirected cameras render: what can end up in the image
the upscaler reconstructs.

### method `ReDefinition.Upscaler.UpscalerCameras.Release`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs#L147)

Takes the presenter camera down and gives every redirected camera its own target back.

