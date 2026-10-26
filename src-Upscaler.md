# Upscaler

The rig that puts an upscaler on the scene's camera stack, with the motion vectors it reads, the
fixes for other mods' filters, and the pieces frame generation needs from the game.

## Start here

| File | Read it for |
|---|---|
| [`src/Upscaler/Rig/UpscalerRig.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.cs) | The rig: `UpscalerRig.Setup`, the frame, `UpscalerRig.Present`, `UpscalerRig.Teardown`. |
| [`src/Upscaler/Rig/CameraRedirect.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs) | How the 3D stack renders into one texture, with the jitter. |
| [`src/Upscaler/Rig/UpscalerCameras.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerCameras.cs) | Which cameras are redirected, and the presenter behind them. |
| [`src/Upscaler/Rig/UpscalerInputs.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerInputs.cs) | The capture of depth, motion vectors and masks. |
| [`src/Upscaler/MotionVectors/UnityMotionRepair.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs) | The repair of Unity's motion vectors on the flight camera. |
| [`src/Upscaler/Compatibility/HostStack.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.cs) | Other mods' temporal filters: read, switched off, restored. |
| [`src/Upscaler/FrameGeneration/VesselShadowLayer.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs) | What frame generation gets that the plain frame lacks. |

## What it does

- `Rig` holds the rig, split over `UpscalerRig.*.cs` by job: the proxy's upscalers, DLSS Ray
  Reconstruction, the HUD-less copy, the hooks other mods register, the preview and the diagnostics.
- `Rig` also holds the rig's parts: cameras, textures, masks, the shader bundle, the mipmap bias
  and the quality overrides.
- `MotionVectors` writes what Unity does not: distant planets, EVE's clouds, skinned meshes and
  the active vessel.
- `MotionVectors/UnityMotionRepair.cs` fills Unity's motion vectors where they were not written.
- `MotionVectors/MotionVectorAudit.cs` checks the vectors on the vessel and the ground while the
  diagnostic measurements are on.
- `Compatibility` sizes EVE's clouds, Scatterer's godrays and Deferred's reflections to the render
  size, and keeps Scatterer's, TUFX's and Deferred's own antialiasing from running twice.
- `Compatibility/TufxPostProcessing.cs` splits TUFX's profile around the upscaler.
- `FrameGeneration` draws the vessel between its physics steps, and takes its shadow out of the
  motion that frame generation follows.

The area is a stop on [A frame in the mod](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-frame.md). The rig is made
and torn down as [Startup and scenes](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-startup.md) describes.

## What it uses and what uses it

It uses Api, Core, Probe, Proxy, Raytracing and Settings.
Api, Diagnostics, Fsr3, Menu, Modules, Probe, Raytracing, Scenery and Ui name it.

## Rules of the area

- `UpscalerRig.Backend`, `UpscalerRig.Sharpening`, `UpscalerRig.AutoExposure` and
  `UpscalerRig.PassThrough` stay fixed for the life of the rig. If `PassThrough` or the quality mode
  must differ, [`src/ReDefinitionAddon.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs) detaches the rig and attaches a new one.
- `UpscalerRig.Teardown` runs once and undoes everything `UpscalerRig.Setup` did
  (`UpscalerRig.TornDown`). Anything the rig changes in the game needs its undo there.
- [`src/Upscaler/Rig/QualityOverrides.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/QualityOverrides.cs) and [`src/Upscaler/Rig/CameraRedirect.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraRedirect.cs) remember what
  they replace. `QualityOverrides` puts a value back only if it is still the one written.
- [`src/Upscaler/Compatibility`](https://github.com/CaptainKeyboard/ReDefinition/tree/main/src/Upscaler/Compatibility) reaches other mods through reflection only, so ReDefinition loads
  without them. [`tools/checks/check_foreign_code.ps1`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_foreign_code.ps1) checks what it relies on.
- The `AfterRenderSizeChange` of `EveCompatibility`, `ScattererCompatibility` and
  `DeferredCompatibility` run at the end of the frame, after every camera has rendered
  (`ReDefinitionAddon.FollowRenderSizeAtEndOfFrame`). Each runs on its own, so one failure keeps
  the others' resize.
- [`src/Upscaler/Rig/ShaderBundle.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ShaderBundle.cs) loads compute shaders built in `unity/` for Unity 2019.4.18f1.
  The game cannot compile shaders at run time.

1434 elements in 45 files, 100.0 % documented.

**Uses:** [Api](src-Api), [Core](src-Core), [Proxy](src-Proxy), [Raytracing](src-Raytracing), [Settings](src-Settings)

**Used by:** [add-on](src), [Api](src-Api), [Diagnostics](src-Diagnostics), [Modules](src-Modules), [Raytracing](src-Raytracing), [Scenery](src-Scenery), [Ui](src-Ui)

| File | What it is |
|---|---|
| [DeferredCompatibility.cs](src-Upscaler-Compatibility-DeferredCompatibility.cs) | Deferred's screen-space reflections size their textures and command buffers once, by their camera, and again only when HDR or VR change (ScreenSpaceReflections.OnPreRender, "also need to detect width/height changes here"). |
| [EveCompatibility.cs](src-Upscaler-Compatibility-EveCompatibility.cs) | Two parts of EVE Redux size themselves once by their camera and never again, and the rig changes that size whenever it attaches, detaches or changes the mode. |
| [HostStack.Duplicates.cs](src-Upscaler-Compatibility-HostStack.Duplicates.cs) | The other mods' antialiasing without a second one on the same camera, while ReDefinition neither upscales nor generates frames (OwnSettings.OneAntialiasing). |
| [HostStack.Kfg.cs](src-Upscaler-Compatibility-HostStack.Kfg.cs) | Kerbal Frame Generator (HostStack). |
| [HostStack.ScattererTaa.cs](src-Upscaler-Compatibility-HostStack.ScattererTaa.cs) | Scatterer's TAA and what it leaves behind (HostStack). |
| [HostStack.Smaa.cs](src-Upscaler-Compatibility-HostStack.Smaa.cs) | Scatterer's and Deferred's SMAA (HostStack). |
| [HostStack.Tufx.cs](src-Upscaler-Compatibility-HostStack.Tufx.cs) | TUFX's antialiasing (HostStack). |
| [HostStack.cs](src-Upscaler-Compatibility-HostStack.cs) | Reads and configures the temporal and spatial filters of other mods. |
| [ScattererCompatibility.cs](src-Upscaler-Compatibility-ScattererCompatibility.cs) | Scatterer's raymarched godrays, the light shafts through EVE's clouds (useRaymarchedCloudGodrays in its config), size themselves by the screen, not by their camera. |
| [TufxPostProcessing.cs](src-Upscaler-Compatibility-TufxPostProcessing.cs) | TUFX's post-processing, split around the upscaler. |
| [RenderInterpolation.cs](src-Upscaler-FrameGeneration-RenderInterpolation.cs) | The active vessel drawn where it is between the last two physics steps rather than where the last step left it. |
| [StepInterpolator.cs](src-Upscaler-FrameGeneration-StepInterpolator.cs) | The arithmetic of RenderInterpolation, apart from KSP so the tests can run it. |
| [VesselShadowLayer.cs](src-Upscaler-FrameGeneration-VesselShadowLayer.cs) | The active vessel's shadow kept out of frame generation's motion. |
| [CloudMotionVectors.cs](src-Upscaler-MotionVectors-CloudMotionVectors.cs) | EVE's raymarched clouds in the motion vectors every upscaler and frame generation read. |
| [EveCloudMotion.cs](src-Upscaler-MotionVectors-EveCloudMotion.cs) | EVE's raymarched clouds and the upscaler's jitter. |
| [MotionVectorAudit.cs](src-Upscaler-MotionVectors-MotionVectorAudit.cs) | An instrument: whether the motion vectors every upscaler reads are right on the active vessel and on the ground around it, logged about every ten seconds in flight while the rig runs with the diagnostic measurements on (ReDefinitionAddon.DebugMode). |
| [ScaledSpaceMotion.cs](src-Upscaler-MotionVectors-ScaledSpaceMotion.cs) | The distant planets' own motion in the motion vectors. |
| [SceneMotion.cs](src-Upscaler-MotionVectors-SceneMotion.cs) | The scene camera's move from the frame before to this one, against the main body, as a matrix from this frame's clip space into the frame before's. |
| [SkinnedMotionVectors.cs](src-Upscaler-MotionVectors-SkinnedMotionVectors.cs) | Motion vectors for skinned geometry: kerbals, and planted flags, whose part plays its deploy animation (FlagSite) on a skinned mesh, as the editor's background flag has one (EditorBackgroundFlag; both decompiled). |
| [UnityMotionRepair.cs](src-Upscaler-MotionVectors-UnityMotionRepair.cs) | Unity's motion vectors of the flight camera, repaired where Unity has not written them. |
| [VesselMotionVectors.cs](src-Upscaler-MotionVectors-VesselMotionVectors.cs) | The active vessel's depth and motion vectors, and those of the vessels it dropped near it, written by the rig and checked on every pixel. |
| [CameraRedirect.cs](src-Upscaler-Rig-CameraRedirect.cs) | Redirects a camera into a shared RenderTexture and puts everything back the way it was afterwards. |
| [CameraSurvey.cs](src-Upscaler-Rig-CameraSurvey.cs) | Which cameras exist, in what order, drawing into what -- into KSP.log on its hotkey (the Keys tab), for a camera stack that behaves unexpectedly. |
| [FrameRateMeter.cs](src-Upscaler-Rig-FrameRateMeter.cs) | Running mean of the frame time. |
| [KspMipmapBias.cs](src-Upscaler-Rig-KspMipmapBias.cs) | Applies the mipmap bias only to textures that end up in the upscaled image. |
| [QualityOverrides.cs](src-Upscaler-Rig-QualityOverrides.cs) | Game-wide quality settings for the time the upscaler runs. |
| [RcasSharpener.cs](src-Upscaler-Rig-RcasSharpener.cs) | FSR 3's RCAS pass on its own, after DLSS and XeSS. |
| [RenderTextures.cs](src-Upscaler-Rig-RenderTextures.cs) | The render textures of the upscaler and the passes around it: made, checked and released. |
| [ScreenCoordinates.cs](src-Upscaler-Rig-ScreenCoordinates.cs) | The screen's pixels for every camera the rig draws into its texture in place of the screen. |
| [ShaderBundle.cs](src-Upscaler-Rig-ShaderBundle.cs) | Loads the precompiled compute shaders from the AssetBundle. |
| [StageDump.cs](src-Upscaler-Rig-StageDump.cs) | The diagnostics window's screen recording also writes the frame's stages, for following a fault through the pipeline away from the game. |
| [UpscalerCameras.cs](src-Upscaler-Rig-UpscalerCameras.cs) | The rig's cameras: the 3D stack redirected into the render-size texture (CameraRedirect), and the presenter camera behind it that writes the result into the frame buffer before the UI cameras draw on top (UpscalerPresenter). |
| [UpscalerInputs.cs](src-Upscaler-Rig-UpscalerInputs.cs) | What the upscalers and frame generation take beside the colour, prepared on the scene camera. |
| [UpscalerMasks.cs](src-Upscaler-Rig-UpscalerMasks.cs) | The two masks FSR takes beside colour, depth and motion vectors (docs/development/flow-frame.md, "The masks for FSR 3"). |
| [UpscalerOverlay.cs](src-Upscaler-Rig-UpscalerOverlay.cs) | On the rig's overlay camera: the handlers other mods registered for overlays fill its buffer as it culls (UpscalerRig.FillOverlay). |
| [UpscalerPresenter.cs](src-Upscaler-Rig-UpscalerPresenter.cs) | Writes the finished image into the frame buffer, from a camera of its own. |
| [UpscalerRig.CameraMotion.cs](src-Upscaler-Rig-UpscalerRig.CameraMotion.cs) | The rig's part for the camera: the instrument for camera motion and the floating origin, and the Debug switch for fast turns. |
| [UpscalerRig.Diagnostics.cs](src-Upscaler-Rig-UpscalerRig.Diagnostics.cs) | The rig's part for "Write diagnostics to log": what the cameras, the inputs, the masks and the proxy's textures hold, read back where numbers are needed. |
| [UpscalerRig.Hooks.cs](src-Upscaler-Rig-UpscalerRig.Hooks.cs) | The rig's part for the hooks other mods register (ReDefinition.Api.Hooks, SharedFrame): motion vectors into the capture, the upscaled image, and an overlay after the scene. |
| [UpscalerRig.HudLess.cs](src-Upscaler-Rig-UpscalerRig.HudLess.cs) | The rig's part for frame generation's HUD-less copy: the backbuffer taken after the last camera that draws the scene, before the UI. |
| [UpscalerRig.Native.cs](src-Upscaler-Rig-UpscalerRig.Native.cs) | The rig's part for the upscalers that run in the dxgi.dll proxy, DLSS, AMD's DLL and XeSS: the textures handed to it, the packets, and what its state means. |
| [UpscalerRig.Preview.cs](src-Upscaler-Rig-UpscalerRig.Preview.cs) | The rig's part for the preview of what the upscaler receives, in the diagnostics window. |
| [UpscalerRig.Reconstruction.cs](src-Upscaler-Rig-UpscalerRig.Reconstruction.cs) | DLSS Ray Reconstruction in DLSS Super Resolution's place while the scene camera is raytraced (docs/development/flow-raytracing.md). |
| [UpscalerRig.cs](src-Upscaler-Rig-UpscalerRig.cs) | The upscaler on one scene. |
| [UpscalerTextures.cs](src-Upscaler-Rig-UpscalerTextures.cs) | The rig's textures. |
