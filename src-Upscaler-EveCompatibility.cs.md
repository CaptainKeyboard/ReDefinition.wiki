# src/Upscaler/EveCompatibility.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs)

### class `ReDefinition.Upscaler.EveCompatibility`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L44)

Two parts of EVE Redux size themselves once by their camera and never
again, and the rig changes that size whenever it attaches, detaches or
changes the mode.

\* Raymarched volumetric clouds: DeferredRaymarchedVolumetricCloudsRenderer
.Initialize reads targetCamera.activeTexture.width once and changes it
afterwards only for screenshots (HandleScreenshotMode). EVE's own
ReinitAll, which its quality settings call, drops every renderer, and
EVE adds new ones as the clouds next render
(DeferredRaymarchedRendererNotifier.OnWillRenderObject).
\* Screen-space cloud shadows -- the 2D layers' shadows on the terrain with
Deferred: ScreenSpaceShadowsRenderer.Init reads camera.pixelWidth once
(SetRenderingResolution) and renders the shadows at half that size into
the light's screen-space mask (UpdateCommandBuffer). With the camera
redirected into a smaller texture they stay made for the old size, and
the terrain shows vertical stripes in the cloud shadows. The renderers
come from EVE's own
ScreenSpaceShadowsManager (cameraToShadowsRenderer); each whose size is
not its camera's any more -- at the end of the frame a redirected
camera's pixelWidth is the rig texture's -- gets it anew by EVE's own
SetRenderingResolution, and the manager rebuilds the command buffers
(UpdateRenderers). The IVA camera's renderer is made as the view
changes to IVA (RegisterInternalCamera, on OnCameraChange), before the
rig has redirected that camera, so the shadows are checked at every
follow-up, not only when the render size changed.

All at the end of the frame, after every camera has rendered: ReinitAll's
Cleanup clears a renderer's initialised flag, and one still rendering in
that frame would set itself up again just before it is destroyed. The
clouds are rebuilt only when the render size changed: a rebuild throws
their history away, and EVE makes the renderers of cameras new to the rig
as they first render, by the camera as it then is. Whether EVE's particle
clouds, wet surfaces and droplets size themselves once the same way is not
verified.

### constant `ReDefinition.Upscaler.EveCompatibility.CloudsRendererTypeName`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L47)

EVE's types, by full name: the volumetric clouds renderer, the screen-space shadows renderer and its manager.

### constant `ReDefinition.Upscaler.EveCompatibility.ShadowsRendererTypeName`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L48)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.EveCompatibility.ShadowsManagerTypeName`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCompatibility.resolved`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L53)

Whether Resolve has run, and EVE's members it found: ReinitAll, a shadow renderer's size and
SetRenderingResolution, the manager's instance, its camera-to-renderer table and UpdateRenderers.

### field `ReDefinition.Upscaler.EveCompatibility.reinitAll`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCompatibility.shadowsWidth`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCompatibility.shadowsHeight`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCompatibility.shadowsSetResolution`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCompatibility.shadowsManagerInstance`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCompatibility.shadowsRenderers`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Upscaler.EveCompatibility.shadowsManagerUpdate`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L60)

(with the comment of the run above)

### property `ReDefinition.Upscaler.EveCompatibility.Present`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L63)

Whether EVE is installed with at least one of the two parts this class can resize.

### property `ReDefinition.Upscaler.EveCompatibility.ShadowsUsable`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L73)

Whether every member the shadow resize needs was found.

### method `ReDefinition.Upscaler.EveCompatibility.AfterRenderSizeChange(bool,string)`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L84)

rebuildClouds: whether the render size changed, which alone needs the
clouds rebuilt; the shadows are checked every time.

### method `ReDefinition.Upscaler.EveCompatibility.RebuildClouds(string)`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L92)

Drops every volumetric clouds renderer through EVE's ReinitAll; EVE makes new ones by the current camera size.

### method `ReDefinition.Upscaler.EveCompatibility.ResizeShadows(string)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L110)

Sizes every screen-space shadow renderer whose size is not its camera's any more anew, then has the manager
rebuild the command buffers.

### method `ReDefinition.Upscaler.EveCompatibility.Resolve`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/EveCompatibility.cs#L163)

Looks EVE's types and members up by reflection, once; warns when EVE is installed but some are missing.

