# src/Upscaler/Rig/UpscalerPresenter.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerPresenter.cs)

## class `ReDefinition.Upscaler.UpscalerPresenter`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerPresenter.cs#L16)

Writes the finished image into the frame buffer, from a camera of its own.

In the OnPostRender of the last 3D camera its RenderTexture and its viewport
are still the active target: a Graphics.Blit there lands in a rectangle at
render resolution in the bottom left.

A dedicated camera without a targetTexture gets the frame buffer at full
size as its target from Unity. It draws nothing itself (empty culling
mask), it exists only so that OnRenderImage is called at the right point in
the render order with the right target: after all 3D cameras, before the UI
cameras.

### field `ReDefinition.Upscaler.UpscalerPresenter.Rig`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerPresenter.cs#L19)

The rig this camera belongs to, set as the rig makes the camera.

### method `ReDefinition.Upscaler.UpscalerPresenter.OnRenderImage(RenderTexture,RenderTexture)`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerPresenter.cs#L23)

The rig presents its image into the frame buffer; where it does not, the camera's own image passes
through unchanged.

