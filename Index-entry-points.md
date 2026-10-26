# Entry points

The game starts these classes: each has a `KSPAddon` attribute. `once` means the instance lives for the whole run; `per scene` means the game makes a new one whenever it enters the scene.

| Scene | Lifetime | Class | File |
|---|---|---|---|
| EditorAny | per scene | `DeltaVToolsEditor` | [`src/Hud/DeltaVTools.cs:30`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/DeltaVTools.cs#L30) |
| EditorAny | per scene | `EditorEngineer` | [`src/Engineer/EditorEngineer.cs:31`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L31) |
| EditorAny | per scene | `EditorLaunchButton` | [`src/Engineer/EditorLaunchButton.cs:19`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorLaunchButton.cs#L19) |
| EditorAny | per scene | `HudTooltipsEditor` | [`src/Hud/HudTooltips.cs:115`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/HudTooltips.cs#L115) |
| EditorAny | per scene | `SceneProbeEditor` | [`src/Probe/SceneProbe.cs:391`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L391) |
| EditorAny | per scene | `StageInfoColumnsEditor` | [`src/Hud/StageInfoColumns.cs:27`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L27) |
| EveryScene | per scene | `ProbeSwitchReset` | [`src/Probe/ProbeSwitchReset.cs:9`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ProbeSwitchReset.cs#L9) |
| EveryScene | per scene | `SeaHighlights` | [`src/Raytracing/Ksp/SeaHighlights.cs:24`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L24) |
| EveryScene | per scene | `ShaderInventory` | [`src/Probe/ShaderInventory.cs:20`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShaderInventory.cs#L20) |
| Flight | per scene | `AssemblyReturn` | [`src/Hud/AssemblyReturn.cs:28`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L28) |
| Flight | per scene | `AutoAltimeter` | [`src/Hud/AutoAltimeter.cs:16`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AutoAltimeter.cs#L16) |
| Flight | per scene | `CrewSlotButtons` | [`src/Hud/CrewSlotButtons.cs:20`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/CrewSlotButtons.cs#L20) |
| Flight | per scene | `DeltaVToolsFlight` | [`src/Hud/DeltaVTools.cs:36`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/DeltaVTools.cs#L36) |
| Flight | per scene | `FireflyIdle` | [`src/Scenery/FireflyIdle.cs:25`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/FireflyIdle.cs#L25) |
| Flight | per scene | `FlightPanel` | [`src/Hud/Panel/FlightPanel.cs:45`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L45) |
| Flight | per scene | `FlightScaling` | [`src/Scaling/ScalingAddon.cs:42`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L42) |
| Flight | per scene | `FlightStartMode` | [`src/Hud/FlightStartMode.cs:15`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/FlightStartMode.cs#L15) |
| Flight | per scene | `HudTooltipsFlight` | [`src/Hud/HudTooltips.cs:35`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/HudTooltips.cs#L35) |
| Flight | per scene | `KscGrassGap` | [`src/Probe/KscGrassGap.cs:19`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/KscGrassGap.cs#L19) |
| Flight | per scene | `MapNodeScaleFlight` | [`src/Scaling/MapNodeScale.cs:17`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/MapNodeScale.cs#L17) |
| Flight | per scene | `ModCost` | [`src/Probe/ModCost.cs:28`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L28) |
| Flight | per scene | `MoonGlow` | [`src/Raytracing/Ksp/MoonGlow.cs:20`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/MoonGlow.cs#L20) |
| Flight | per scene | `NavballDockingMarker` | [`src/Hud/NavballDockingMarker.cs:20`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDockingMarker.cs#L20) |
| Flight | per scene | `NavballDrag` | [`src/Hud/NavballDrag.cs:34`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballDrag.cs#L34) |
| Flight | per scene | `NavballSpeeds` | [`src/Hud/NavballSpeeds.cs:22`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/NavballSpeeds.cs#L22) |
| Flight | per scene | `RenderInterpolation` | [`src/Upscaler/FrameGeneration/RenderInterpolation.cs:31`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L31) |
| Flight | per scene | `RoundGauge` | [`src/Hud/RoundGauge.cs:48`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L48) |
| Flight | per scene | `SceneProbeRunner` | [`src/Probe/SceneProbe.cs:426`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L426) |
| Flight | per scene | `ScreenCheck` | [`src/Probe/ScreenCheck.cs:24`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ScreenCheck.cs#L24) |
| Flight | per scene | `SpaceCentreButtons` | [`src/Hud/SpaceCentreButtons.cs:24`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L24) |
| Flight | per scene | `StageInfoColumnsFlight` | [`src/Hud/StageInfoColumns.cs:33`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L33) |
| Flight | per scene | `TimeWarpBarFlight` | [`src/Hud/TimeWarpBar.cs:16`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L16) |
| Flight | per scene | `UnityMotionRepair` | [`src/Upscaler/MotionVectors/UnityMotionRepair.cs:29`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/UnityMotionRepair.cs#L29) |
| FlightAndKSC | per scene | `KscGrass` | [`src/Scenery/KscGrass.cs:28`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L28) |
| FlightAndKSC | per scene | `KscGround` | [`src/Scenery/KscGround.cs:24`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L24) |
| FlightAndKSC | per scene | `RunwayLights` | [`src/Scenery/RunwayLights.cs:22`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/RunwayLights.cs#L22) |
| FlightEditorAndKSC | per scene | `KscButtons` | [`src/Hud/KscButtons.cs:19`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/KscButtons.cs#L19) |
| Instantly | once | `BundledSettingsAddon` | [`src/Settings/BundledSettingsAddon.cs:30`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L30) |
| Instantly | once | `DashboardServer` | [`src/Dashboard/DashboardServer.cs:19`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L19) |
| Instantly | once | `FlightPanelHooks` | [`src/Hud/Panel/FlightPanel.cs:34`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L34) |
| Instantly | once | `GpuProfiler` | [`src/Probe/GpuProfiler.cs:31`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L31) |
| Instantly | once | `KspSettingsSection` | [`src/Window/KspSettingsSection.cs:40`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L40) |
| Instantly | once | `LoadingScreenWindows` | [`src/Window/LoadingScreenWindows.cs:16`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/LoadingScreenWindows.cs#L16) |
| Instantly | once | `ModWindowsAddon` | [`src/Window/ModWindowsAddon.cs:14`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L14) |
| Instantly | once | `PauseMenuEntry` | [`src/Window/PauseMenuEntry.cs:28`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L28) |
| Instantly | once | `PerfMonitor` | [`src/Probe/PerfMonitor.cs:23`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L23) |
| Instantly | once | `ReDefinitionAddon` | [`src/ReDefinitionAddon.cs:29`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs#L29) |
| Instantly | once | `ReflectionProbeFix` | [`src/Scenery/ReflectionProbeFix.cs:24`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ReflectionProbeFix.cs#L24) |
| Instantly | once | `ScalingAddon` | [`src/Scaling/ScalingAddon.cs:14`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L14) |
| Instantly | once | `ScreenCoordinates` | [`src/Upscaler/Rig/ScreenCoordinates.cs:27`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ScreenCoordinates.cs#L27) |
| Instantly | once | `StageDetailsSetup` | [`src/Hud/StageInfoColumns.cs:39`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L39) |
| Instantly | once | `TimeWarpButton` | [`src/Hud/TimeWarpButton.cs:27`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpButton.cs#L27) |
| Instantly | once | `ToolbarHides` | [`src/Window/ToolbarHides.cs:14`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarHides.cs#L14) |
| MainMenu | per scene | `BundleNotice` | [`src/Window/BundleNotice.cs:22`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/BundleNotice.cs#L22) |
| MainMenu | once | `ForeignAssumptionReport` | [`src/Diagnostics/ForeignAssumptionReport.cs:12`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ForeignAssumptionReport.cs#L12) |
| MainMenu | per scene | `KscArrivalMenu` | [`src/Menu/KscArrival.cs:291`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L291) |
| MainMenu | per scene | `MainMenuEntry` | [`src/Window/MainMenuEntry.cs:32`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/MainMenuEntry.cs#L32) |
| MainMenu | per scene | `MenuFireworks` | [`src/Menu/MenuFireworks.cs:32`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L32) |
| MainMenu | once | `ProfileReport` | [`src/Settings/ProfileReport.cs:15`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ProfileReport.cs#L15) |
| MainMenu | once | `ProxyNotice` | [`src/Window/ProxyNotice.cs:13`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ProxyNotice.cs#L13) |
| MainMenu | per scene | `SceneProbeLauncher` | [`src/Probe/SceneProbe.cs:117`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L117) |
| SpaceCentre | per scene | `AssemblyAfterRecovery` | [`src/Hud/AssemblyReturn.cs:265`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/AssemblyReturn.cs#L265) |
| SpaceCentre | per scene | `KscArrivalDescent` | [`src/Menu/KscArrival.cs:545`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L545) |
| SpaceCentre | per scene | `SceneProbeReturn` | [`src/Probe/SceneProbe.cs:351`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L351) |
| SpaceCentre | per scene | `SpaceCentreEntry` | [`src/Hud/SpaceCentreButtons.cs:156`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/SpaceCentreButtons.cs#L156) |
| SpaceCentre | per scene | `SpaceCentreScaling` | [`src/Scaling/SpaceCentreScaling.cs:19`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/SpaceCentreScaling.cs#L19) |
| SpaceCentre | per scene | `TimeWarpBarSpaceCentre` | [`src/Hud/TimeWarpBar.cs:22`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L22) |
| TrackingStation | per scene | `MapNodeScaleTrackingStation` | [`src/Scaling/MapNodeScale.cs:23`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/MapNodeScale.cs#L23) |
| TrackingStation | per scene | `TrackingStationScaling` | [`src/Scaling/ScalingAddon.cs:86`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingAddon.cs#L86) |

The native proxy's entry points are the exports of [the proxy](Index-proxy-exports) and `DllMain` in [`src/DxgiProxy/SwapChain/DxgiExports.cpp`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp).
