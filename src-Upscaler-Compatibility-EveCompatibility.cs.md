# src/Upscaler/Compatibility/EveCompatibility.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs)

## class `ReDefinition.Upscaler.EveCompatibility`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L25)

Two parts of EVE Redux size themselves once by their camera and never
again, and the rig changes that size whenever it attaches, detaches or
changes the mode.

The raymarched volumetric clouds are dropped through EVE's own
ReinitAll so that EVE builds them anew (RebuildClouds).
The screen-space cloud shadows, the 2D layers' shadows on the terrain with
Deferred, are sized anew through EVE's own
SetRenderingResolution (ResizeShadows).

All at the end of the frame, after every camera has rendered: ReinitAll's
Cleanup clears a renderer's initialised flag, and one still rendering in
that frame would set itself up again just before it is destroyed. Whether
EVE's particle clouds, wet surfaces and droplets size themselves once the
same way is not verified.

### constant `ReDefinition.Upscaler.EveCompatibility.CloudsRendererTypeName`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L28)

EVE's types, by full name: the volumetric clouds renderer, the screen-space shadows renderer and its manager.

### constant `ReDefinition.Upscaler.EveCompatibility.ShadowsRendererTypeName`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L29)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.EveCompatibility.ShadowsManagerTypeName`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCompatibility.resolved`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L34)

Whether Resolve has run, and EVE's members it found: ReinitAll, a shadow renderer's size and
SetRenderingResolution, the manager's instance, its camera-to-renderer table and UpdateRenderers.

### field `ReDefinition.Upscaler.EveCompatibility.reinitAll`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCompatibility.shadowsWidth`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCompatibility.shadowsHeight`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCompatibility.shadowsSetResolution`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCompatibility.shadowsManagerInstance`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCompatibility.shadowsRenderers`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCompatibility.shadowsManagerUpdate`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L41)

(with the comment of the run above)

### property `ReDefinition.Upscaler.EveCompatibility.Present`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L44)

Whether EVE is installed with at least one of the two parts this class can resize.

### property `ReDefinition.Upscaler.EveCompatibility.ShadowsUsable`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L54)

Whether every member the shadow resize needs was found.

### method `ReDefinition.Upscaler.EveCompatibility.AfterRenderSizeChange(bool,string)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L67)

rebuildClouds: whether the render size changed, which alone needs the
clouds rebuilt. The shadows are checked every time: the IVA camera's renderer is
made as the view changes to IVA (RegisterInternalCamera, on OnCameraChange),
before the rig has redirected that camera.

### method `ReDefinition.Upscaler.EveCompatibility.RebuildClouds(string)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L80)

Drops every volumetric clouds renderer through EVE's ReinitAll, which its quality settings call too.
EVE adds new ones as the clouds next render (DeferredRaymarchedRendererNotifier.OnWillRenderObject), by the
current camera size. DeferredRaymarchedVolumetricCloudsRenderer.Initialize reads
targetCamera.activeTexture.width once and changes it afterwards only for screenshots
(HandleScreenshotMode). A rebuild throws the clouds' history away, so it runs only when the render size
changed: EVE makes the renderers of cameras new to the rig as they first render, by the camera as it then is.

### method `ReDefinition.Upscaler.EveCompatibility.ResizeShadows(string)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L103)

Sizes every screen-space shadow renderer whose size is not its camera's any more anew, then has the manager
rebuild the command buffers (UpdateRenderers). ScreenSpaceShadowsRenderer.Init reads camera.pixelWidth once
(SetRenderingResolution) and renders the shadows at half that size into the light's screen-space mask
(UpdateCommandBuffer). With the camera redirected into a smaller texture they stay made for the old size,
and the terrain shows vertical stripes in the cloud shadows. The renderers come from EVE's own
ScreenSpaceShadowsManager (cameraToShadowsRenderer). At the end of the frame a redirected camera's
pixelWidth is the rig texture's.

### method `ReDefinition.Upscaler.EveCompatibility.Resolve`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/EveCompatibility.cs#L156)

Looks EVE's types and members up by reflection, once; warns when EVE is installed but some are missing.

