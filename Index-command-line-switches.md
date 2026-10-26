# Command-line switches

Switches for probes, profilers and test scenes. A player never gives them. `CommandLine` (`src/Core/CommandLine.cs`) reads them.

| Switch | Read in |
|---|---|
| `-redefinitionCloudRelightDebug` | [`src/Raytracing/Ksp/EveCloudRelight.cs:231`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L231) |
| `-redefinitionFireworksBurst` | [`src/Menu/MenuFireworks.cs:35`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L35) |
| `-redefinitionFireworksShot` | [`src/Menu/MenuFireworks.cs:38`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L38) |
| `-redefinitionGpuProfile` | [`src/Probe/GpuProfiler.cs:35`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L35) |
| `-redefinitionGpuProfileNoCameras` | [`src/Probe/GpuProfiler.cs:357`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L357) |
| `-redefinitionKscArrivalNoShots` | [`src/Menu/KscArrival.cs:177`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L177) |
| `-redefinitionKscArrivalTest` | [`src/Menu/KscArrival.cs:37`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L37) |
| `-redefinitionKscGrassGap` | [`src/Probe/KscGrassGap.cs:22`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/KscGrassGap.cs#L22) |
| `-redefinitionNoSuchSwitch` | [`tests/ReDefinition.Tests/CommandLineTests.cs:15`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CommandLineTests.cs#L15) |
| `-redefinitionPerfMonitor` | [`src/Probe/PerfMonitor.cs:26`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L26) |
| `-redefinitionPerfMonitorAll` | [`src/Probe/PerfMonitor.cs:79`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L79) |
| `-redefinitionPerfMonitorTypes` | [`src/Probe/PerfMonitor.cs:128`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L128) |
| `-redefinitionPerfMonitorUnity` | [`src/Probe/PerfMonitor.cs:150`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L150) |
| `-redefinitionProbe` | [`src/Probe/SceneProbe.cs:34`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L34) |
| `-redefinitionProbeActiveVesselOnly` | [`src/Upscaler/MotionVectors/VesselMotionVectors.cs:326`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L326) |
| `-redefinitionProbeBody` | [`src/Probe/SceneProbe.cs:43`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L43) |
| `-redefinitionProbeBurst` | [`src/Probe/SceneProbe.cs:1160`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1160) |
| `-redefinitionProbeCaptureStep` | [`src/Probe/SceneProbe.cs:490`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L490) |
| `-redefinitionProbeCases` | [`src/Probe/LightProbe.cs:79`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L79) |
| `-redefinitionProbeCloudLight` | [`src/Probe/LightProbe.cs:41`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L41) |
| `-redefinitionProbeCloudShadow` | [`src/Probe/SceneProbe.cs:907`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L907), [`src/Raytracing/RtCamera.cs:70`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L70) |
| `-redefinitionProbeCloudValue` | [`src/Probe/SceneProbe.cs:935`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L935), [`src/Raytracing/Ksp/RtEveClouds.cs:41`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L41) |
| `-redefinitionProbeClouds` | [`src/Probe/LightProbe.cs:1084`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1084) |
| `-redefinitionProbeCoast` | [`src/Probe/SceneProbe.cs:59`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L59) |
| `-redefinitionProbeCpuSample` | [`src/Probe/SceneProbe.cs:1042`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1042) |
| `-redefinitionProbeDays` | [`src/Probe/SceneProbe.cs:161`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L161) |
| `-redefinitionProbeDiagnostics` | [`src/Probe/SceneProbe.cs:1022`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1022) |
| `-redefinitionProbeDlssPreset` | [`src/Proxy/DlssBridge.cs:64`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/DlssBridge.cs#L64) |
| `-redefinitionProbeDownloads` | [`src/Probe/SceneProbe.cs:1126`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1126) |
| `-redefinitionProbeDumps` | [`src/Probe/FlipProbe.cs:18`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/FlipProbe.cs#L18) |
| `-redefinitionProbeFirefly` | [`src/Probe/LightProbe.cs:39`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L39) |
| `-redefinitionProbeFlip` | [`src/Probe/FlipProbe.cs:14`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/FlipProbe.cs#L14) |
| `-redefinitionProbeFpsCap` | [`src/Probe/SceneProbe.cs:1240`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1240) |
| `-redefinitionProbeFreeze` | [`src/Probe/SceneProbe.cs:1519`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1519) |
| `-redefinitionProbeGrass` | [`src/Probe/SceneProbe.cs:62`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L62) |
| `-redefinitionProbeHalfStep` | [`src/Probe/FlipProbe.cs:15`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/FlipProbe.cs#L15) |
| `-redefinitionProbeLaunch` | [`src/Probe/StagingProbe.cs:19`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/StagingProbe.cs#L19) |
| `-redefinitionProbeLawnMap` | [`src/Scenery/KscGrass.cs:733`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L733) |
| `-redefinitionProbeLight` | [`src/Probe/LightProbe.cs:27`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L27) |
| `-redefinitionProbeLightBuffer` | [`src/Probe/SceneProbe.cs:1114`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1114) |
| `-redefinitionProbeMapTenths` | [`src/Probe/SceneProbe.cs:1293`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1293) |
| `-redefinitionProbeMapToggles` | [`src/Probe/SceneProbe.cs:1291`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1291) |
| `-redefinitionProbeMaterials` | [`src/Probe/SceneProbe.cs:1081`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1081) |
| `-redefinitionProbeMeadowFrom` | [`src/Raytracing/RtCamera.cs:242`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L242) |
| `-redefinitionProbeMeadowShade` | [`src/Raytracing/RtCamera.cs:238`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L238) |
| `-redefinitionProbeModCost` | [`src/Probe/ModCost.cs:31`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L31) |
| `-redefinitionProbeMoon` | [`src/Probe/SceneProbe.cs:44`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L44) |
| `-redefinitionProbeNoGloss` | [`src/Probe/ViewProbe.cs:40`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L40) |
| `-redefinitionProbeNoInterpolation` | [`src/Upscaler/FrameGeneration/RenderInterpolation.cs:40`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L40) |
| `-redefinitionProbeNoKscGrassRays` | [`src/Raytracing/Ksp/RtKspSources.cs:465`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L465) |
| `-redefinitionProbeNoParallaxScatterRays` | [`src/Raytracing/Ksp/RtKspSources.cs:461`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L461) |
| `-redefinitionProbeNoProbeShadows` | [`src/Probe/GpuProfiler.cs:131`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L131) |
| `-redefinitionProbeNoRayReconstruction` | [`src/Upscaler/Rig/UpscalerRig.Reconstruction.cs:77`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L77) |
| `-redefinitionProbeNoRtClouds` | [`src/Raytracing/Ksp/RtKsp.cs:266`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKsp.cs#L266) |
| `-redefinitionProbeOcean` | [`src/Probe/LightProbe.cs:30`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L30) |
| `-redefinitionProbePadFx` | [`src/Probe/LightProbe.cs:34`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L34) |
| `-redefinitionProbePerf` | [`src/Probe/LightProbe.cs:37`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L37) |
| `-redefinitionProbeProfile` | [`src/Probe/SceneProbe.cs:129`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L129) |
| `-redefinitionProbeRenderDoc` | [`src/Probe/SceneProbe.cs:1031`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1031) |
| `-redefinitionProbeRrPreset` | [`src/Upscaler/Rig/UpscalerRig.Reconstruction.cs:67`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.Reconstruction.cs#L67) |
| `-redefinitionProbeRtAmbientTint` | [`src/Raytracing/RtCamera.cs:345`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtCamera.cs#L345) |
| `-redefinitionProbeRunway` | [`src/Probe/LightProbe.cs:32`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L32) |
| `-redefinitionProbeSave` | [`src/Probe/SceneProbe.cs:38`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L38) |
| `-redefinitionProbeScenes` | [`src/Probe/SceneProbe.cs:84`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L84) |
| `-redefinitionProbeScreenCheck` | [`src/Probe/ScreenCheck.cs:27`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L27) |
| `-redefinitionProbeSea` | [`src/Probe/SceneProbe.cs:57`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L57) |
| `-redefinitionProbeSettingsWindow` | [`src/Probe/SceneProbe.cs:744`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L744) |
| `-redefinitionProbeSettingsWindowScroll` | [`src/Probe/SceneProbe.cs:749`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L749) |
| `-redefinitionProbeShot` | [`src/Probe/SceneProbe.cs:1014`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1014) |
| `-redefinitionProbeShotIni` | [`src/Probe/SceneProbe.cs:1120`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1120) |
| `-redefinitionProbeShotRaytracing` | [`src/Probe/SceneProbe.cs:1140`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1140) |
| `-redefinitionProbeShotVariant` | [`src/Probe/ShotVariant.cs:34`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L34) |
| `-redefinitionProbeShowHud` | [`src/Probe/SceneProbe.cs:1236`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1236) |
| `-redefinitionProbeSoak` | [`src/Probe/SceneProbe.cs:1511`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1511) |
| `-redefinitionProbeStagesAt` | [`src/Probe/SceneProbe.cs:1107`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1107) |
| `-redefinitionProbeStaging` | [`src/Probe/StagingProbe.cs:20`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/StagingProbe.cs#L20) |
| `-redefinitionProbeStay` | [`src/Probe/SceneProbe.cs:69`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L69) |
| `-redefinitionProbeSurfaces` | [`src/Probe/SceneProbe.cs:1071`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1071), [`src/Probe/ViewProbe.cs:188`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L188) |
| `-redefinitionProbeSweepRight` | [`src/Probe/SceneProbe.cs:1545`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1545) |
| `-redefinitionProbeVariants` | [`src/Probe/SceneProbe.cs:97`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L97) |
| `-redefinitionProbeVendor` | [`src/Probe/VendorProbe.cs:26`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/VendorProbe.cs#L26) |
| `-redefinitionProbeVessel` | [`src/Probe/SceneProbe.cs:39`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L39) |
| `-redefinitionProbeViewIni` | [`src/Probe/ViewProbe.cs:136`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L136) |
| `-redefinitionProbeViewModes` | [`src/Probe/ViewProbe.cs:126`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L126) |
| `-redefinitionProbeViewOverlay` | [`src/Probe/ViewProbe.cs:206`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L206) |
| `-redefinitionProbeViewTarget` | [`src/Probe/ViewProbe.cs:90`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L90) |
| `-redefinitionProbeViewTimings` | [`src/Probe/ViewProbe.cs:180`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L180) |
| `-redefinitionProbeViews` | [`src/Probe/ViewProbe.cs:31`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ViewProbe.cs#L31) |
| `-redefinitionProbeWindow` | [`src/Probe/SceneProbe.cs:1129`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1129) |
| `-redefinitionShaderInventory` | [`src/Probe/ShaderInventory.cs:23`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L23) |
| `-redefinitionUnityProfilerLog` | [`src/Probe/PerfMonitor.cs:169`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L169) |
