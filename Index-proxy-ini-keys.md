# Proxy ini keys

`ReDefinitionProxy.ini` next to the game's executable. The proxy writes it with these defaults and re-reads the keys marked live while the game runs. The proxy's reader is `src/DxgiProxy/Common/Config.cpp`.

| Key | Default | What it does |
|---|---|---|
| `Proxy.enabled` | `1` | 1 = intercept the swapchain, 0 = pass everything through to Windows' own dxgi.dll. |
| `Proxy.measureOnly` | `0` | 1 = do not substitute anything, but time Present and report it in the log. |
| `Proxy.frameGeneration` | `1` | 1 = create the swapchain through FidelityFX rather than DXGI directly, which FSR's frame generation needs. |
| `Proxy.frameGenerationTechnique` | `auto` | Which frame generation the swapchain is made for: auto, dlss, xess or fsr. |
| `Proxy.rrPath` | `auto` | How DLSS Ray Reconstruction runs for raytracing: auto, streamline or ngx. |
| `Proxy.allowTearing` | `1` | 1 = the swapchain allows tearing presents, as KSP asks for: without V-Sync a frame is shown at once. |
| `Proxy.hudLessColour` | `1` | 1 = keep the UI out of the interpolated frames. |
| `Proxy.fgDepthInverted` | `1` | 1 = tell FSR the depth buffer runs [1..0], which KSP's does. |
| `Proxy.fgObjectSeparationMetres` | `0` | DLSS frame generation only: the smallest depth difference, in metres, at which it tells two surfaces apart as separate objects. |
| `Proxy.dlssgMode` | `on` | DLSS frame generation only: on or dynamic. |
| `Proxy.dlssgFrames` | `0` | DLSS frame generation only: the generated frames per rendered frame, where the mod's settings window has not chosen a multiplier. |
| `Proxy.dlssgDynamicTargetFps` | `0` | Dynamic Multi Frame Generation's target output frame rate in frames a second; 0 = the monitor's refresh rate. |
| `Proxy.dlssgUiRecomposition` | `0` | DLSS frame generation only: 1 = hand DLSS-G a UI plane and turn user interface recomposition on, so that it interpolates the scene without the HUD and lays the HUD over it. |
| `Proxy.dlssgUiAlpha` | `binary` | How the UI plane's alpha is found where the presented frame and the HUD-less copy differ. |
| `Proxy.dlssgUiThreshold` | `2` | The greatest difference, in levels of 255, between the presented frame and the HUD-less copy that still counts as no UI. |
| `Proxy.fgNegateMotionScale` | `0` | 1 = negate the motion vector scale. |
| `Proxy.fgFlipInputs` | `1` | 1 = flip depth and motion vectors vertically before they go to frame generation. |
| `Proxy.fgFlipHudLess` | `0` | 1 = flip the HUD-less copy as well. |
| `Proxy.fgCameraBasis` | `1` | FSR frame generation only. |
| `Proxy.fgVSync` | `0` | FSR frame generation only; DLSS frame generation follows KSP's V-Sync as NVIDIA's guide allows it. |
| `Proxy.fgHalfRefreshLimit` | `0` | FSR frame generation only. |
| `Proxy.fgAsyncWorkloads` | `0` | FSR frame generation only. |
| `Proxy.fgPacingSafetyMarginMs` | `0.1` | FSR frame generation's pacing. |
| `Proxy.fgPacingVarianceFactor` | `0.1` |  |
| `Proxy.fgPacingHybridSpin` | `0` |  |
| `Proxy.fgPacingHybridSpinTime` | `2` |  |
| `Proxy.fgPacingWaitOnFence` | `0` |  |
| `Proxy.fgMinimumFps` | `-1` | The rendered frame rate, averaged over two seconds, below which frame generation stays off: below nine tenths of it, until above nineteen twentieths of it again. |
| `Proxy.lowLatency` | `1` | NVIDIA Reflex's low latency mode where DLSS frame generation's own Reflex does not run: frame generation off or FSR's, on an NVIDIA GPU. |
| `Proxy.latencyBrake` | `1` | The latency brake, on any GPU, not while XeLL lowers the latency. |
| `Proxy.latencyBrakeTargetMs` | `4` |  |
| `Proxy.latencyBrakeWaits` | `1` | Which waits the brake counts: 1 the proxy's and the Present, 2 the proxy's alone. |
| `Proxy.latencyBrakeWithDlssg` | `1` | The brake under DLSS frame generation too: it sleeps before Streamline's Reflex sleep, which then follows with its markers as before. |
| `Proxy.antiLag2` | `0` | AMD Anti-Lag 2 on a Radeon RX 5000 or later: 12 on the proxy's Direct3D 12 device, 11 on the game's Direct3D 11 device, 0 off. |
| `Proxy.reportSeconds` | `10` | Seconds between frame time reports in the log. |
| `Proxy.logInputsSeconds` | `0` | Log every value handed to frame generation, this often in seconds. |
| `Proxy.fgShowOnlyGenerated` | `0` | For development, off by default: DLSS and XeSS frame generation show only the frames they generate. |
| `Proxy.xessFgUiComposition` | `0` | XeSS frame generation only. |
| `Proxy.xessFgFrames` | `1` | XeSS frame generation only: frames generated per rendered frame, 1 by default. |
| `Proxy.xessFgSceneChangeThreshold` | `0.7` | XeSS frame generation only: how readily it takes a frame for a scene change and interpolates none there, 0 to 1. |
| `Proxy.xessFgTagInterpolatedFrames` | `0` | For development, off by default: XeSS frame generation marks its generated frames, Intel's "purple boxes and vertical lines on the interpolated frame", and shows a black frame where an interpolation failed instead of the rendered one. |
| `Proxy.xessFgPresentFailedInterpolation` | `0` |  |
| `Proxy.xessFgGraceFrames` | `3` | XeSS frame generation only: the game's frames in a row without inputs (no packet, no depth or motion vectors, constants it would refuse) that it stays on for, 3 by default. |
| `Proxy.xessFgBadConstants` | `skip` | XeSS frame generation only: what a frame's constants get that Intel's library refuses. |
| `Proxy.xessFgResetOnChange` | `0` | XeSS frame generation only. |
| `Proxy.xessFgResetDebounce` | `0` | XeSS frame generation only: a history reset within this many Presents of the last one handed over is dropped (OptiScaler: 3). |
| `Proxy.rtCutoutTest` | `0` | For measuring, 0 by default: what the cut-out surfaces' tests (grass, ferns) cost the rays. |
| `Proxy.rtOpacityMicromaps` | `0` | Opacity Micromaps for the cut-out surfaces (grass, ferns), NVIDIA GPUs only, 0 by default. |
| `Proxy.rtOmmMaxSubdivision` | `6` |  |
| `Proxy.rtSunUnfiltered` | `0` | For measuring, 0 by default: 1 hands the sun's visibility on as its pass traced it, one ray a pixel, past the denoiser. |
| `Proxy.rtSunAtrousSteps` | `0` | How many of the denoiser's five spatial steps filter the sun's visibility, and how many frames at most its temporal pass keeps of it (1 to 32). |
| `Proxy.rtSunHistory` | `4` |  |
| `Proxy.rtFoliageTransmission` | `0.5` | What of the sun's light a cut-out surface (grass, ferns) lets through to what lies behind it, 0 to 1: a blade is thin and lets part of it through. |
| `Proxy.rtRadianceCache` | `0` | The radiance cache of the raytraced indirect light, off by default. |
| `Proxy.rtRadianceCacheEntries` | `20` | The table of the radiance cache holds 2^rtRadianceCacheEntries cells of 44 bytes, 16 to 22 (20: 46 MB of video memory). |
| `Proxy.rtRadianceCacheCellPixels` | `8` | A cell is rtRadianceCacheCellPixels pixels across at its distance and never smaller than rtRadianceCacheMinCell metres. |
| `Proxy.rtRadianceCacheMinCell` | `0.125` |  |
| `Proxy.rtRadianceCacheSamples` | `256` |  |
| `Proxy.rtRadianceCacheMaxAge` | `50` |  |
| `Proxy.rtRadianceCacheDebug` | `0` | For checking: 1 shows the cache's light in place of the diffuse light, 2 each cell in a colour of its own. |
| `Proxy.rtBlasBatch` | `1` | How the raytracing builds its meshes' acceleration structures, each for the meshes built after a change. |
| `Proxy.rtBlasPool` | `1` | With 1 the structures and the meshes' data lie in ranges of a few large buffers. |
| `Proxy.rtBlasBudget` | `0` | The triangles of new meshes built in one frame, the rest in the next frames, which leaves them out of the picture until then. |
| `Proxy.rtBlasCompaction` | `2` | With 0 the structures are not compacted. |
| `Proxy.rtBlasRefineBudget` | `65536` |  |
| `Proxy.rtTlasFastTrace` | `0` | With 1 the scene's structure is built for faster rays. |
| `Proxy.rtMegaGeometry` | `0` | For comparison, NVIDIA GPUs only, 0 by default. |
| `Proxy.rtOwnQueue` | `0` | The raytracing and Ray Reconstruction on a Direct3D 12 queue of their own, so that their work does not wait behind frame generation's on the swapchain's queue. |
| `Proxy.dlssDirectory` | `` | Where nvngx\_dlss.dll lies, if not next to KSP\_x64.exe. |
| `Proxy.amdUpscalerDirectory` | `` | Where amd\_fidelityfx\_upscaler\_dx12.dll lies, if not next to KSP\_x64.exe. |
| `Proxy.xessDirectory` | `` | Where Intel's libxess.dll lies, for XeSS, if not next to KSP\_x64.exe. |
| `Proxy.streamlineDirectory` | `` | Where NVIDIA's Streamline DLLs lie, if not next to KSP\_x64.exe: the folder with sl.interposer.dll, its sl.\*.dll plugins, nvngx\_dlssg.dll and nvngx\_dlssd.dll, which Ray Reconstruction through NGX (rrPath) takes from there too. |
| `Proxy.xessFgDirectory` | `` | Where Intel's libxess\_fg.dll and libxell.dll lie, for XeSS frame generation, if not next to KSP\_x64.exe. |
| `Proxy.xessFgUiMode` | `auto` | XeSS frame generation's UI mode, which its UI composition (xessFgUiComposition) takes. |
| `Proxy.xell` | `1` | Intel's XeLL on an Intel GPU where XeSS frame generation does not run. |
| `Proxy.xellLowLatencyBoost` | `0` | XeLL's low latency boost, 0 by default. |
| `Proxy.xellLimitLive` | `1` | XeLL's frame limit (fgHalfRefreshLimit under XeSS frame generation) follows later changes of that setting and of the monitor's refresh rate: 1, the default. |
| `Proxy.xessFgOwnWaitable` | `auto` | Which frame latency waitable object KSP gets from XeSS frame generation's swapchain, when it asks for one. |
| `Proxy.xessFgAllowOld` | `0` | XeSS frame generation with a libxess\_fg.dll older than 1.2.2 (XeSS SDK 2.1.1). |
| `Proxy.vendorDiagnostics` | `0` | For development, all off by default. |
| `Proxy.streamlineImgui` | `0` | Streamline's ImGUI plugin, which only NVIDIA's development DLLs show, read when KSP creates its swapchain. |
