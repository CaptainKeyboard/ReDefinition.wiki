# Types

Every class, struct, interface and enum of the C# sources and every class and struct of the proxy, by name.

| Type | Area | What it is |
|---|---|---|
| [`AfterCreate`](src-Engineer-Planner-PlannerWidgets.cs) | Engineer | What has to happen once the dialog elements are created: symbols laid on buttons, bars reached for their images. |
| [`AirLaunch`](src-Engineer-Planner-StageSim.cs) | Engineer | The air-breathing engines' part of the launch (src/Engineer/README.md), and the planner's stages with them. |
| [`AllProfilesRegistration`](src-Settings-ModRegistration.cs) | Settings | What every graphics profile sets for one build, whatever the setting's kind: what makes the mod fit ReDefinition -- its own antialiasing off, say, since the upscaler antialiases the image. |
| [`Alpha`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | A texture's coverage (the alpha of its 64 x 64 pixels) and its hash, by layer. |
| [`Alternative`](src-Settings-ProfileValue.cs) | Settings | One alternative: its value and the classes of card it is for. |
| [`AmdPacket`](src-Proxy-AmdUpscalerBridge.cs) | Proxy | Field order and types as AmdUpscalerPacket in AmdUpscaler.h. |
| [`AmdUpscaler`](src-DxgiProxy-Upscalers-AmdUpscaler.h) | DxgiProxy/Upscalers | AMD's upscaler through its FidelityFX API, on the proxy's D3D12 device. |
| [`AmdUpscalerBridge`](src-Proxy-AmdUpscalerBridge.cs) | Proxy | The managed half of AMD's upscaler; the native half is AmdUpscaler.h in the dxgi.dll proxy, which runs AMD's DLL on its D3D12 device and copies the result back into Unity's texture (NativeUpscalerLink). |
| [`AmdUpscalerPacket`](src-DxgiProxy-Upscalers-AmdUpscaler.h) | DxgiProxy/Upscalers | One frame for AMD's upscaler, written by the managed side and sent through Unity's render thread like the DLSS packet (Dlss.h). |
| [`AmpereFrameGeneration`](src-Vendor-AmpereFrameGeneration.cs) | Vendor | DLSS frame generation on GeForce RTX 30 and RTX 20 through sdli1995's dlssg\_for\_sm86 (AmperePackage), which ReDefinition neither ships nor downloads: offered in the settings window on those GPUs, as NvidiaDownloader offers NVIDIA's files. |
| [`AmpereOptions`](src-Vendor-AmpereOptions.cs) | Vendor | The choices of dlssg\_for\_sm86's dlssg\_sm86.ini (AmperePackage) the settings window offers, and the editing of that file in place: its comments, which are the project's own instructions, stay as they are. |
| [`AmperePackage`](src-Vendor-AmperePackage.cs) | Vendor | dlssg\_for\_sm86, sdli1995's community project (MIT; NVIDIA's DLSS frame generation runtime and kernels rebuilt from it inside), runs DLSS frame generation on GeForce RTX 30 and RTX 20. |
| [`AntiLag2Data`](src-DxgiProxy-Latency-LowLatency.cpp) | DxgiProxy/Latency | The private data's layout under kAntiLag2Data. |
| [`ApiInfo`](src-Api-ApiInfo.cs) | Api | &lt;summary&gt; The interface ReDefinition offers other mods: the frame's state and history resets (&lt;see cref="Frame"/&gt;), places in the frame (&lt;see cref="Hooks"/&gt;), the chosen graphics profile (&lt;see cref="Profiles"/&gt;) and Direct3D 12 (&lt;see cref="D3D12"/&gt;). |
| [`ApplyWindow`](src-Settings-ApplyWindow.cs) | Settings | When a change to a setting takes effect. |
| [`ArchInfo`](src-DxgiProxy-Upscalers-NvidiaGpu.cpp) | DxgiProxy/Upscalers | A physical GPU's architecture (NvAPI\_GPU\_GetArchInfo). |
| [`ArrayBuildDesc`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | A micromap array's build: where it goes, what it is built from, its scratch. |
| [`ArrayBuildParams`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | What the function of the id kBuildArray takes. |
| [`ArrayInputs`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | What a micromap array is built from. |
| [`ArrayPostbuildInfoDesc`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | Information an array's build writes after it; the service asks for none. |
| [`ArrayPrebuildInfo`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | The memory a micromap array's build needs, as the driver gives it. |
| [`ArrayPrebuildParams`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | What the function of the id kGetArrayPrebuildInfo takes. |
| [`AssemblyAfterRecovery`](src-Hud-AssemblyReturn.cs) | Hud | After a recovery from the assembly building's symbol: in the space centre, once KSP has recovered the vessel and its report is closed (MissionRecoveryDialog), the editor opens, with the vessel where its craft was found. |
| [`AssemblyReturn`](src-Hud-AssemblyReturn.cs) | Hud | A button on the space centre's assembly building while the vessel stands on the ground near it (docs/player/flight-panel.md): a click, after a question, goes back to that building. |
| [`Attachment`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | How a geometry's triangles find their micromaps in an array. |
| [`AutoAltimeter`](src-Hud-AutoAltimeter.cs) | Hud | The altimeter switches itself between the height above sea level and above the ground, while the setting says so (OwnSettings.AutoAltimeter). |
| [`AutoSettings`](src-Modules-AutoSettings.cs) | Modules | What "Auto" means for the settings that have it: the value for the player's graphics card and screen, not a default of the profile. |
| [`Average`](src-DxgiProxy-Latency-LoadMonitor.cpp) | DxgiProxy/Latency | The seconds behind one figure of the log line. |
| [`Axis`](src-Window-Controls-KspAxes.cs) | Window | One of KSP's axes: its field, its title and its group in the Axes tab. |
| [`AxisCapture`](src-Window-Controls-AxisCapture.cs) | Window | Taking an axis from the player, as KSP's own input screen does it (SettingsInputBinding.SetupAxis and Update, decompiled). |
| [`BackBufferFrame`](src-DxgiProxy-Diagnostics-ScreenRecorder.cpp) | DxgiProxy/Diagnostics | The game's frames, where the desktop's copy is refused (RecordBackBuffer). |
| [`Backup`](src-Settings-BundledLedger.cs) | Settings | A value from before ReDefinition, and whether it is to be put back. |
| [`Bake`](src-Raytracing-Ksp-RtKspSources.cs) | Raytracing | A skinned renderer's bake. |
| [`Baked`](src-DxgiProxy-Raytracing-RaytracingOmmBake.h) | DxgiProxy/Raytracing | The result itself, as the comment above says, with the counts the log reports. |
| [`BasicInformation`](src-DxgiProxy-Latency-CpuSampler.cpp) | DxgiProxy/Latency | THREAD\_BASIC\_INFORMATION as NtQueryInformationThread fills it: only the TEB's address is read. |
| [`Binding`](src-Window-Controls-KspKeyBindings.cs) | Window | One of KSP's bindings: its two keys read and written through the KeyBinding GameSettings holds. |
| [`BlasMemory`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | The memory the meshes' structures are built in (RaytracingBuild.h) and what the slots' lists did with it. |
| [`Block`](src-DxgiProxy-Raytracing-RaytracingBuild.h) | DxgiProxy/Raytracing | One buffer of the arena. |
| [`Body`](src-Upscaler-MotionVectors-ScaledSpaceMotion.cs) | Upscaler | A body in view of the scaled camera, as Sample takes it this frame. |
| [`BodyHeight`](src-Probe-LightProbe.cs) | Probe | One height of a body over the horizon, with the sea cases shot there. |
| [`Boxed`1`](src-Proxy-PacketRing.cs) | Proxy | Per packet type, for every ring: the main thread's only, as Issue is. |
| [`BrakeController`](src-DxgiProxy-Latency-BrakeController.h) | DxgiProxy/Latency | The latency brake's controller (LowLatency::Brake), free of the GPU and of the clock so that the harness can run it (ProxyHarness.cpp, "brake controller"). |
| [`BudgetStage`](src-Engineer-Planner-StageBudget.cs) | Engineer | One stage as KSP's delta-v simulation gives it (DeltaVStageInfo): the mass when it starts and ends burning, and its delta-v in vacuum. |
| [`BudgetStep`](src-Engineer-Planner-StageBudget.cs) | Engineer | One step as the budget sees it. |
| [`Build`](src-DxgiProxy-Raytracing-RaytracingBuildFrame.h) | DxgiProxy/Raytracing | A structure's build queued. |
| [`BuildDescEx`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | A structure's build as D3D12\_BUILD\_RAYTRACING\_ACCELERATION\_STRUCTURE\_DESC has it, with the extended inputs. |
| [`BuildExParams`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | What the function of the id kBuildStructureEx takes. |
| [`Building`](src-Hud-AssemblyReturn.cs) | Hud | One assembly building: the editor it opens, and where it stands. |
| [`BuildRegistration`](src-Settings-ModRegistration.cs) | Settings | A build of a mod, told by a member it has. |
| [`BundledFile`](src-Settings-BundledFile.cs) | Settings | ReDefinition's file GameData/ReDefinition/PluginData/bundled.cfg: the state, the values kept here, and the values from before ReDefinition with their marks. |
| [`BundledLedger`](src-Settings-BundledLedger.cs) | Settings | What the store keeps (docs/development/architecture.md): the values kept for the mods, the values from before ReDefinition per save with their marks to be put back, and what waits for a mod's save. |
| [`BundledSetting`](src-Settings-BundledSetting.cs) | Settings | One setting of another mod, as the settings window shows it. |
| [`BundledSettings`](src-Settings-BundledSettings.cs) | Settings | The bundled mods and their settings as the rest of ReDefinition reaches them (docs/development/architecture.md): the mods, built from their registrations, and the store (BundledStore) with the game as its host. |
| [`BundledSettingsAddon`](src-Settings-BundledSettingsAddon.cs) | Settings | When the bundled settings reach their mods. |
| [`BundledState`](src-Settings-BundledFile.cs) | Settings | The switch, the mods the main-menu notice asked about, and the profile last chosen -- what bundled.cfg keeps beside the ledger. |
| [`BundledStore`](src-Settings-BundledStore.cs) | Settings | The other mods' settings as the player chose them in ReDefinition's window, and the switch that bundles them here: the hand-over of the store (docs/development/flow-setting.md) -- what reaches the mods, and when. |
| [`BundleNotice`](src-Window-BundleNotice.cs) | Window | The main menu's word about ReDefinition. |
| [`Burn`](src-Engineer-Planner-BurnCheck.cs) | Engineer | One burn of a step in a circular orbit: how long it takes, against how long the orbit takes. |
| [`BurnCheck`](src-Engineer-Planner-BurnCheck.cs) | Engineer | How long a step's burns in orbit take with the stages that fly them (src/Engineer/README.md). |
| [`BurnStage`](src-Engineer-Planner-BurnCheck.cs) | Engineer | A stage's part of a step as the burns take it: its delta-v, the mass it pushes as it starts and ends that part, in tonnes, and its thrust in vacuum, in kN. |
| [`Burst`](src-Menu-MenuFireworks.cs) | Menu | One burst's particle system from the pool and where it stands in its life. |
| [`CachedText`](src-Engineer-Planner-PlannerView.cs) | Engineer | One row's text and the text version it was made for. |
| [`CacheKey`](src-DxgiProxy-Raytracing-Shaders-RadianceCache.hlsli) | DxgiProxy/Raytracing | Where a cell lies in the table: its bucket, and the fingerprint its slot holds (CacheKeyAt). |
| [`CameraCuts`](src-Api-Internal-CameraCuts.cs) | Api | Jump cuts of KSP's flight camera, found by comparing the camera's state with the previous look. |
| [`CameraRedirect`](src-Upscaler-Rig-CameraRedirect.cs) | Upscaler | Redirects a camera into a shared RenderTexture and puts everything back the way it was afterwards. |
| [`CameraSurvey`](src-Upscaler-Rig-CameraSurvey.cs) | Upscaler | Which cameras exist, in what order, drawing into what -- into KSP.log on its hotkey (the Keys tab), for a camera stack that behaves unexpectedly. |
| [`Candidate`](src-Raytracing-Ksp-RtReflectors.cs) | Raytracing | A body's light as Fill weighs it, before the two brightest are handed over. |
| [`Candidate`](src-Upscaler-Rig-UpscalerMasks.cs) | Upscaler | A renderer with a reactive material, found by a scan, and how to draw it into the mask. |
| [`Capabilities`](src-DxgiProxy-Managed-D3d12Compute.h) | DxgiProxy/Managed | What the device offers, asked once at Attach. |
| [`Capabilities`](src-Proxy-D3d12Bridge.cs) | Proxy | What the proxy's Direct3D 12 device supports, as KspD3d12Capabilities gives it. |
| [`CaptureFolder`](src-Core-CaptureFolder.cs) | Core | Where the probes, tests and dumps write their files: ReDefinitionCaptures beside KSP\_x64.exe, and in it a folder of their own, never the folder itself. |
| [`Caster`](src-Upscaler-FrameGeneration-VesselShadowLayer.cs) | Upscaler | A renderer of the active vessel that is drawn into the light map. |
| [`CasterBounds`](src-Upscaler-FrameGeneration-VesselShadowLayer.cs) | Upscaler | Which renderer bounds may size VesselShadowLayer's light map: finite, no side longer than MaxExtentMetres, the centre within MaxDistanceMetres of the vessel. |
| [`Cell`](src-Hud-Panel-ProfileTab.cs) | Hud | One readout's block on the tab. |
| [`Choice`](src-Engineer-Planner-PlannerWidgets.cs) | Engineer | One entry of a Dropdown. |
| [`ChoiceRow`](src-Window-SettingsWindow-SettingsWindow.BundledRows.cs) | Window | A choice row's list, which a value from outside the list joins. |
| [`Chunk`](src-DxgiProxy-Raytracing-RaytracingBuild.h) | DxgiProxy/Raytracing | One buffer of the pool and its free ranges. |
| [`ClampedLaunch`](src-Engineer-Planner-ClampedLaunch.cs) | Engineer | Stages fired while the vessel still stands on the pad, and the stage that lifts it off, as they burn in flight: together (src/Engineer/README.md). |
| [`ClasBatch`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | rtMegaGeometry: a frame's CLAS in one range of the structures' pool. |
| [`ClasDesc`](src-DxgiProxy-Raytracing-RaytracingMegaGeometry.h) | DxgiProxy/Raytracing | A build of BLAS from CLAS: the most CLAS in all and in one BLAS. |
| [`Client`](src-Dashboard-WebSocketServer.cs) | Dashboard | One WebSocket connection, with its own writer thread that sends the queued frames. |
| [`Closable`](src-Window-ModWindowClose.cs) | Window | One mod window's swap: the mod's own window function wrapped in one that draws the close button first. |
| [`CloudLightBlend`](src-Raytracing-CloudLightBlend.cs) | Raytracing | The one light EVE's raymarched clouds take (Scatterer's \_Sun\_WorldSunDir and \_sunColor), made from the sun and a moon as the sun sets and rises (EveCloudMoonlight). |
| [`CloudMotionVectors`](src-Upscaler-MotionVectors-CloudMotionVectors.cs) | Upscaler | EVE's raymarched clouds in the motion vectors every upscaler and frame generation read. |
| [`ClusterArgs`](src-DxgiProxy-Raytracing-RaytracingMegaGeometry.h) | DxgiProxy/Raytracing | One cluster BLAS from CLAS, read by the GPU. |
| [`ClusterBlasSize`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | The result's and the scratch's size of a cluster BLAS. |
| [`ClusterMesh`](src-DxgiProxy-Raytracing-RaytracingBuildFrame.h) | DxgiProxy/Raytracing | A mesh built of the frame's clusters. |
| [`Column`](src-Hud-StageInfoColumns.cs) | Hud | The panel's own vertical layout, to be put back. |
| [`CommandLine`](src-Core-CommandLine.cs) | Core | The game's command line as ReDefinition reads it: the -redefinition switches that start a probe, a profiler or a test scene, none of which a player gives. |
| [`CommNetLines`](src-Scaling-ScalingAddon.cs) | Scaling | CommNet's lines: KSP sets them every frame from its public widths, 4 px in the map and 1 px in flight (CommNetUI.lineWidth2D, lineWidth3D; decompiled). |
| [`CompatibilityLog`](src-Core-CompatibilityLog.cs) | Core | Warnings from the classes that adjust other mods at run time. |
| [`CompiledGetter`](src-Core-CompiledGetter.cs) | Core | Another mod's field or property, read through a compiled getter where it is read every frame: FieldInfo.GetValue and PropertyInfo.GetValue box a value type each call, and cost a reflection call besides. |
| [`Compiler`](src-DxgiProxy-Managed-D3d12Compute.cpp) | DxgiProxy/Managed | The two functions of d3dcompiler\_47.dll the proxy calls. |
| [`ConfirmDialog`](src-Ui-ConfirmDialog.cs) | Ui | A question in the middle of the screen with a button that does it and KSP's Cancel, shielded from clicks through it (UnityMouseEvents.Shield). |
| [`Conflicts`](src-Window-Conflicts.cs) | Window | Which bindings in the Keys tab share a combination in the same situation. |
| [`ConnectDialog`](src-Dashboard-ConnectDialog.cs) | Dashboard | What the settings window's Connect button shows (OurModules.Dialogs): the QR code of the dashboard's address, so that a phone on the same network opens it by scanning. |
| [`Copy`](src-DxgiProxy-Raytracing-RaytracingBuildFrame.h) | DxgiProxy/Raytracing | The copies from the uploads, one where they follow each other in both buffers. |
| [`Copy`](src-Upscaler-Rig-StageDump.cs) | Upscaler | A copy waiting to be read back, and the file it goes into. |
| [`Corners`](src-DxgiProxy-Raytracing-RaytracingOmmBake.h) | DxgiProxy/Raytracing | The micro-triangle at `index` of an OMM subdivided `level` times, along the OMM's space-filling curve, as its three corners on the base triangle's barycentric grid. |
| [`Cost`](src-Probe-PerfMonitor.cs) | Probe | One timed method's sums: over the period, in the current frame and in the period's most costly frame. |
| [`CountRead`](src-Raytracing-RtCamera.cs) | Raytracing | A read-back of the counts: the buffers it counted, in their order. |
| [`CpuSampler`](src-DxgiProxy-Latency-CpuSampler.h) | DxgiProxy/Latency | The main thread's sampler described above, one run at a time. |
| [`CreatePacket`](src-Proxy-D3d12Bridge.cs) | Proxy | As D3d12Compute.h lays them out. |
| [`CrewSlotButtons`](src-Hud-CrewSlotButtons.cs) | Hud | The crew portraits' buttons that add and remove a portrait slot, which KSP labels "\|&lt;" and "&gt;\|" (KerbalPortraitGallery: GalleryAddSlotBtn and GalleryRemSlotBtn). |
| [`Curve`](src-Dashboard-FlyByWire.cs) | Dashboard | How the turn is spread over the way to the target altitude. |
| [`D3D12`](src-Api-D3D12.cs) | Api | &lt;summary&gt; The Direct3D 12 device and queue of ReDefinition's &lt;c&gt;dxgi.dll&lt;/c&gt;, for compute passes on Unity's textures. |
| [`D3d12Bridge`](src-Proxy-D3d12Bridge.cs) | Proxy | Direct3D 12 for other mods (ReDefinition.Api.D3D12): the dxgi.dll proxy's D3d12Compute, reached like the upscalers there (NativeUpscalerLink) -- packets for render events on Unity's render thread, the status read from the main thread. |
| [`D3d12Compute`](src-DxgiProxy-Managed-D3d12Compute.h) | DxgiProxy/Managed | The proxy's Direct3D 12 device and queue, offered to other mods (docs/development/flow-mod-interface.md, "Stage 2"). |
| [`D3d12CreatePacket`](src-DxgiProxy-Managed-D3d12Compute.h) | DxgiProxy/Managed | Event 20: a compute pass from shader bytecode, DXIL or DXBC. |
| [`D3d12DispatchPacket`](src-DxgiProxy-Managed-D3d12Compute.h) | DxgiProxy/Managed | Event 22: one dispatch of a pass. |
| [`D3d12HandlePacket`](src-DxgiProxy-Managed-D3d12Compute.h) | DxgiProxy/Managed | Event 21: a pass destroyed; event 23: a texture's shared copy released. |
| [`D3d12InitParams`](src-DxgiProxy-FrameGeneration-XessFg.h) | DxgiProxy/FrameGeneration | What its swapchain is initialised with, and what xefgSwapChainD3D12GetInitializationParameters reads back. |
| [`D3d12ResourceData`](src-DxgiProxy-FrameGeneration-XessFg.h) | DxgiProxy/FrameGeneration | One input tagged for a present ID: which (kResource...), how long it stays valid, its region, the texture and the state it is in. |
| [`DashboardServer`](src-Dashboard-DashboardServer.cs) | Dashboard | The dashboard's server: telemetry out and commands in over a WebSocket, and the dashboard's own files (GameData/ReDefinition/Dashboard) for a phone's browser. |
| [`DebugCategory`](src-Diagnostics-DebugOptions.cs) | Diagnostics | The diagnostics window's pages. |
| [`DebugKind`](src-Diagnostics-DebugOptions.cs) | Diagnostics | How an option is drawn and used. |
| [`DebugOption`](src-Diagnostics-DebugOptions.cs) | Diagnostics | One switch, choice or button of the diagnostics window, as data: the window draws it by its kind, the table (DebugOptionSet) filters, resets and pins it. |
| [`DebugOptionSet`](src-Diagnostics-DebugOptions.cs) | Diagnostics | The window's options in the order they are shown, with the decisions on them. |
| [`DebugPersistence`](src-Diagnostics-DebugOptions.cs) | Diagnostics | Whether what an option is set to survives, and for how long. |
| [`DebugPins`](src-Diagnostics-DebugOptions.cs) | Diagnostics | The options pinned to the strip at the window's foot: ids, in the order they were pinned, kept as one text in the settings. |
| [`DefaultsRegistration`](src-Settings-ModRegistration.cs) | Settings | Defaults for one build, over the settings' own. |
| [`DeferredCompatibility`](src-Upscaler-Compatibility-DeferredCompatibility.cs) | Upscaler | Deferred's screen-space reflections size their textures and command buffers once, by their camera, and again only when HDR or VR change (ScreenSpaceReflections.OnPreRender, "also need to detect width/height changes here"). |
| [`DeltaVTools`](src-Hud-DeltaVTools.cs) | Hud | The tools as the comment on DeltaVToolsEditor has them, in the editors and in flight. |
| [`DeltaVToolsEditor`](src-Hud-DeltaVTools.cs) | Hud | KSP's delta-v tools as part of the staging stack (docs/player/stage-details.md). |
| [`DeltaVToolsFlight`](src-Hud-DeltaVTools.cs) | Hud | The same in flight, where the button opens and closes the stages' details only. |
| [`DenoiseTarget`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | A texture of the denoiser's own, with the state it is in. |
| [`DenoiseTargets`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | The denoiser's textures. |
| [`DepthSource`](src-Upscaler-Rig-UpscalerRig.cs) | Upscaler | Where the depth copy is taken from. |
| [`DepthTargets`](src-Upscaler-Rig-UpscalerInputs.cs) | Upscaler | Made once: the capture buffer is recorded every frame. |
| [`Desc`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | One micromap of an array: where its states start in the array's input data, its subdivision level and format. |
| [`DiagnosticsContent`](src-Diagnostics-DiagnosticsContent.cs) | Diagnostics | The GUIContent, widths and layout options the diagnostics window draws with in every event, made once. |
| [`DiagnosticsStyles`](src-Diagnostics-DiagnosticsStyles.cs) | Diagnostics | The diagnostics window's text and button styles, all copies of KSP's own skin (HighLogic.Skin) so that a UI theme reaching that skin's textures -- ZTheme through HUDReplacer -- reaches the window too. |
| [`DialogOverWindow`](src-Ui-DialogOverWindow.cs) | Ui | A dialog that stands over the settings window, such as a question or NVIDIA's download, set apart from it. |
| [`DialogRegistration`](src-Settings-ModRegistration.cs) | Settings | A dialog of a mod, as its DIALOG node gives it: a row with a button that opens it, drawn by ReDefinition around what the mod's method hands it. |
| [`DialogTooltips`](src-Ui-DialogTooltips.cs) | Ui | Tooltips for KSP's dialog elements. |
| [`DispatchPacket`](src-Proxy-D3d12Bridge.cs) | Proxy | Event 22: one dispatch of a pass, as D3d12DispatchPacket lays it out. |
| [`DistantObjectBehaviour`](src-Settings-Behaviours-DistantObjectBehaviour.cs) | Settings | Distant Object Enhancement /L (SKL 1.0 or GPL-2.0; Rubber Ducky, MOARdV, TheDarkBadger, LisiasT) Its settings are the singleton DistantObject.Settings.Instance, whose groups are plain objects with public fields, kept per save. |
| [`Dlss`](src-DxgiProxy-Upscalers-Dlss.h) | DxgiProxy/Upscalers | DLSS Super Resolution through NVIDIA's NGX, on Unity's D3D11 device. |
| [`DlssBridge`](src-Proxy-DlssBridge.cs) | Proxy | The managed half of DLSS; the native half is Dlss.h in the dxgi.dll proxy, which evaluates DLSS on Unity's own D3D11 device (NativeUpscalerLink). |
| [`DlssModel`](src-Proxy-DlssBridge.cs) | Proxy | The DLSS model the player chooses, in every mode, or DLSS's own choice for each mode. |
| [`DlssModels`](src-Proxy-DlssBridge.cs) | Proxy | DlssModel as the proxy and the settings row take it. |
| [`DlssPacket`](src-DxgiProxy-Upscalers-Dlss.h) | DxgiProxy/Upscalers | One frame for DLSS, written by the managed side and sent through Unity's render thread like the frame generation packet (FrameGeneration.h): the textures are Unity's own RenderTextures, which DLSS reads and writes on Unity's D3D11 device. |
| [`DlssPacket`](src-Proxy-DlssBridge.cs) | Proxy | Field order and types as DlssPacket in Dlss.h; size and magic are checked on both sides. |
| [`DlssPreset`](src-Proxy-DlssBridge.cs) | Proxy | NGX's render preset hints as the proxy passes them on (Dlss.h): Default lets the DLSS library choose for each mode. |
| [`DlssRayReconstruction`](src-DxgiProxy-Upscalers-DlssRayReconstruction.h) | DxgiProxy/Upscalers | DLSS Ray Reconstruction through NVIDIA's NGX on the proxy's Direct3D 12 device. |
| [`DlssSizeQuery`](src-DxgiProxy-Upscalers-Dlss.h) | DxgiProxy/Upscalers | A question for the render sizes of every mode at an output size, sent the same way before the rig is built (Dlss::OnSizeQuery). |
| [`DownloadProbe`](src-Probe-DownloadProbe.cs) | Probe | -redefinitionProbeDownloads chooses a technique whose files are missing, as the player does. |
| [`Draw`](src-Engineer-Planner-StageSim.cs) | Engineer | One resource drawn from one part, in units per second. |
| [`Drawn`](src-Scaling-ModWindowScale.cs) | Scaling | A scaled window as it was last drawn. |
| [`Drawn`](src-Upscaler-MotionVectors-VesselMotionVectors.cs) | Upscaler | A renderer drawn with the shader, the index of its part in parts, and how many of its submeshes are drawn. |
| [`Dropdown`](src-Engineer-Planner-PlannerWidgets.cs) | Engineer | A list that folds out under a button, to pick one of a few choices; the current one in bold. |
| [`Dry`](src-Engineer-Planner-StageSim.cs) | Engineer | Rocket engines running dry: the propellants they burn, and what is left then of each resource that can flow, in units: in the parts still attached, and what the parts dropped by then held as they went. |
| [`DumpFile`](src-DxgiProxy-FrameGeneration-FrameGeneration.h) | DxgiProxy/FrameGeneration | Read back one texture a Present (dumpRead counts them), the rows kept until all are read. |
| [`DumpFrame`](src-DxgiProxy-FrameGeneration-FrameGeneration.h) | DxgiProxy/FrameGeneration | The input dump: staging copies of the HUD-less colour, depth, motion vectors and the frame as presented, with their packet, taken on consecutive frames, written once all are taken. |
| [`Edit`](src-Window-KspSettingsSection.cs) | Window | What the dialog was given and what the player has made of it so far. |
| [`EditorEngineer`](src-Engineer-EditorEngineer.cs) | Engineer | The planner in the VAB and the SPH: a mode of the editor beside KSP's own -- parts, actions, crew, cargo -- with a button of its own in their bar (docs/player/planner.md). |
| [`EditorHallShine`](src-Raytracing-Ksp-EditorHallShine.cs) | Raytracing | The VAB's and SPH's halls as their materials mean their shine (RtMaterialIntent) while the raytracing runs. |
| [`EditorLaunchButton`](src-Engineer-EditorLaunchButton.cs) | Engineer | A launch button over the launch pad seen through the VAB's door, and over the runway seen from the SPH (docs/player/planner.md). |
| [`EditorReadout`](src-Engineer-EditorReadout.cs) | Engineer | What the planner takes of the vessel in the editor, read from KSP's own delta-v simulation (ShipConstruct.vesselDeltaV, VesselDeltaV, DeltaVStageInfo; decompiled) for the situation its delta-v app holds (DeltaVGlobals.DeltaVAppValues: body, sea level, altitude or vacuum). |
| [`EditorTelemetry`](src-Dashboard-EditorTelemetry.cs) | Dashboard | What the dashboard's VAB and SPH page shows and does. |
| [`Engine`](src-DxgiProxy-Latency-LoadMonitor.cpp) | DxgiProxy/Latency | One GPU engine's load, in percent. |
| [`EngineerFormat`](src-Engineer-EngineerFormat.cs) | Engineer | How the planner writes its numbers: in the invariant culture, with thousands separators, and in the units KSP's own delta-v app uses -- m/s, kN, tonnes, seconds. |
| [`EngineFuel`](src-Hud-GaugeReadings.cs) | Hud | One engine of a stage as the gauge counts it: the propellant it can reach, now and with full tanks, in tonnes, and its full fuel flow in tonnes per second. |
| [`Entry`](src-DxgiProxy-Raytracing-RaytracingOmmBake.h) | DxgiProxy/Raytracing | The baker's result for a mesh: the OMMs, packed, and for each triangle either the index of its OMM among them or a special index (RaytracingOmm.h, nvomm::kIndex\*). |
| [`Entry`](src-Vendor-NvidiaFiles.cs) | Vendor | A file of the release: where it lies in the archive, how it comes out, what it is for. |
| [`Entry`](src-Window-Conflicts.cs) | Window | One binding registered by its row. |
| [`EscapeGuard`](src-Ui-EscapeGuard.cs) | Ui | An Escape that cancelled something in one of ReDefinition's dialogs -- a row listening for a key or an axis, a text field being typed into -- does nothing else. |
| [`EveBehaviour`](src-Settings-Behaviours-EveBehaviour.cs) | Settings | RaymarchedCloudsQualityManager is fed from the EVE\_RAYMARCHED\_CLOUDS\_QUALITY node: Apply builds one object per child node of its configs, and PostApplyConfigNodes copies the first object's values into private statics and rebuilds the clouds. |
| [`EveCloudMoonlight`](src-Raytracing-Ksp-EveCloudMoonlight.cs) | Raytracing | A moon's light on EVE's clouds, while the raytracing lights the ground with it (RtReflectors). |
| [`EveCloudMotion`](src-Upscaler-MotionVectors-EveCloudMotion.cs) | Upscaler | EVE's raymarched clouds and the upscaler's jitter. |
| [`EveCloudRelight`](src-Raytracing-Ksp-EveCloudRelight.cs) | Raytracing | The moon's light on EVE's raymarched clouds per pixel, as a second sun with the moon's values, while the sun sets and the clouds still in its light keep it. |
| [`EveCompatibility`](src-Upscaler-Compatibility-EveCompatibility.cs) | Upscaler | Two parts of EVE Redux size themselves once by their camera and never again, and the rig changes that size whenever it attaches, detaches or changes the mode. |
| [`ExecuteParams`](src-DxgiProxy-Raytracing-RaytracingMegaGeometry.h) | DxgiProxy/Raytracing | What the function of the id kExecute takes. |
| [`Facility`](src-Hud-SpaceCentreButtons.cs) | Hud | One of the space centre's other buildings and its button. |
| [`FacilitySpot`](src-Hud-FacilitySpot.cs) | Hud | Where a button over one of the space centre's buildings stands in flight (AssemblyReturn, SpaceCentreButtons). |
| [`Facts`](src-Hud-Panel-FlightProfiles.cs) | Hud | What the situation is worked out from. |
| [`Facts`](src-Modules-TechniqueAvailability.cs) | Modules | What the reasons rest on. |
| [`FidelityFx`](src-DxgiProxy-FrameGeneration-FidelityFx.h) | DxgiProxy/FrameGeneration | The FidelityFX runtime, loaded at run time rather than linked. |
| [`Field`](src-Modules-OwnSettings.cs) | Modules | Every setting once: its key in the file, how it is read from and written to a settings object, and its text. |
| [`Field`1`](src-Modules-OwnSettings.cs) | Modules | A field of one type: how it is read from and written to a settings object, written as text, and parsed. |
| [`FilesNeeded`](src-Modules-GraphicsModule.cs) | Modules | What choosing a technique waits for: the text for its tooltip, and the way to it -- the download or the steps -- which calls the continuation once the files are in place, and not when the player cancels. |
| [`Filled`](src-Settings-SettingsEdit.cs) | Settings | What filled a row, and with which value. |
| [`FireflyBehaviour`](src-Settings-Behaviours-FireflyBehaviour.cs) | Settings | Its registration reaches its settings through ModSettings.I's indexer; what a path cannot say is here. |
| [`FireflyIdle`](src-Scenery-FireflyIdle.cs) | Scenery | Firefly's re-entry effects not drawn while they show nothing. |
| [`FlightPanel`](src-Hud-Panel-FlightPanel.cs) | Hud | The flight panel in a flight scene, as the comment above describes: its tabs, its widening and its switching. |
| [`FlightPanelEditor`](src-Hud-Panel-FlightPanelEditor.cs) | Hud | The window the flight panel's pencil opens. |
| [`FlightPanelHooks`](src-Hud-Panel-FlightPanel.cs) | Hud | The flight panel: KSP's maneuver panel with the player's profiles in place of its three orbit tabs (docs/player/flight-panel.md). |
| [`FlightProfile`](src-Hud-Panel-FlightProfiles.cs) | Hud | A set of readouts the flight panel shows together (ReadoutCatalog), under a tab of its own; for one situation, which the panel switches to by itself. |
| [`FlightProfiles`](src-Hud-Panel-FlightProfiles.cs) | Hud | The flight panel's profiles as the player keeps them, in PluginData/flightpanel.cfg, for every save; the defaults where there is no file. |
| [`FlightScaling`](src-Scaling-ScalingAddon.cs) | Scaling | In flight: the vessel labels, CommNet's lines and the maneuver gizmo. |
| [`FlightStartMode`](src-Hud-FlightStartMode.cs) | Hud | The flight scene starts in KSP's maneuver mode rather than its staging mode, while the setting says so (OwnSettings.FlightStartsInManeuverMode). |
| [`FlightUiSwitch`](src-Hud-FlightUiSwitch.cs) | Hud | Whether a feature of the flight UI is on (OwnSettings, OurModules.FlightUi): as the settings have it, and on where the add-on is not there to say. |
| [`FlipProbe`](src-Probe-FlipProbe.cs) | Probe | A recording of the scene probe's camera sweep for FLIP (tools/flip\_probe.ps1): -redefinitionProbeFlip records what the monitor shows while the camera sweeps, and quits. |
| [`FlyByWire`](src-Dashboard-FlyByWire.cs) | Dashboard | &lt;summary&gt; Steers the active vessel from a dashboard, in two ways. |
| [`Flyer`](src-Engineer-Planner-RouteSteps.cs) | Engineer | Who flies a step: the whole vessel; one section, with the sections that are part of it; or the vessel leaving a section where it is for good. |
| [`FlyerKind`](src-Engineer-Planner-RouteSteps.cs) | Engineer | Who flies a step, as Flyer holds it. |
| [`Folders`](src-Vendor-IntelFiles.cs) | Vendor | Where each use's files lie: where the proxy loads them from -- xessDirectory and xessFgDirectory of its ini, else next to KSP\_x64.exe -- and where the download puts them. |
| [`Folders`](src-Vendor-NvidiaFiles.cs) | Vendor | Where each use's files lie: where the proxy loads them from, and where the download puts them. |
| [`Follow`](src-Settings-Behaviours-KspBehaviour.cs) | Settings | What follows a change of one of KSP's settings, at the end of the frame (FollowUp). |
| [`ForeignAssumption`](src-Core-ForeignAssumption.cs) | Core | One thing ReDefinition takes for granted about another mod's code, what it names and what it reads out of it, and how far that is checked. |
| [`ForeignAssumptionReport`](src-Diagnostics-ForeignAssumptionReport.cs) | Diagnostics | What came of the assumptions about other mods' code (ForeignAssumptions): once in KSP.log as the main menu first opens -- every assembly is loaded by then --, and as lines in the diagnostics window (Other mods). |
| [`ForeignAssumptions`](src-Core-ForeignAssumptions.cs) | Core | Everything ReDefinition takes for granted about other mods' code, in one place: each with what it names, the code it was checked against, and what happens where that changed (ForeignAssumption). |
| [`ForeignCode`](src-Core-ForeignCode.cs) | Core | Another mod's compiled code read as instructions: a fingerprint of a method, and the string literals a method loads. |
| [`ForeignState`](src-Core-ForeignAssumption.cs) | Core | What became of an assumption about another mod's code, checked against the build installed. |
| [`Frame`](src-Api-Frame.cs) | Api | &lt;summary&gt; The frame's state, decided once per frame before its first scene camera culls. |
| [`Frame`](src-DxgiProxy-Diagnostics-GpuProfiler.h) | DxgiProxy/Diagnostics | One frame's queries: the disjoint query around it, a timestamp per marker with the marker's id, how many are used, whether it waits to be read, and whether markers were dropped. |
| [`FrameConstants`](src-DxgiProxy-FrameGeneration-XessFg.h) | DxgiProxy/FrameGeneration | A frame's camera, jitter, motion vector scale and reset, tagged with its present ID. |
| [`FrameGeneration`](src-DxgiProxy-FrameGeneration-FrameGeneration.h) | DxgiProxy/FrameGeneration | Frame generation fed with KSP's own depth and motion vectors. |
| [`FrameGenerationBridge`](src-Proxy-FrameGenerationBridge.cs) | Proxy | The managed half of frame generation. |
| [`FrameGenerationChoice`](src-Proxy-FrameGenerationChoice.cs) | Proxy | The frame generation row's choices -- Off, 2x to 6x, Dynamic -- and which of them the technique that runs allows (what the proxy reports through FrameGenerationBridge.Limits). |
| [`FrameGenerationTechniqueSetting`](src-Settings-FrameGenerationTechniqueSetting.cs) | Settings | The frame generation row's technique: Off, or the technique the proxy makes its swapchain for -- Auto (DLSS where it runs, XeSS on an Intel GPU where its files are, FSR 3 otherwise), DLSS, FSR 3 or XeSS. |
| [`FramePacket`](src-DxgiProxy-FrameGeneration-FrameGeneration.h) | DxgiProxy/FrameGeneration | Everything about one frame that frame generation needs besides the textures, in the order and layout the managed side writes it. |
| [`FramePacket`](src-Proxy-FrameGenerationBridge.cs) | Proxy | Everything about one frame besides the textures. |
| [`FramePacket`](src-Proxy-RtNative.cs) | Proxy | Event 30's packet, as RtFramePacket in Raytracing.h, which says each field's meaning in full: a frame to trace. |
| [`FrameRateMeter`](src-Upscaler-Rig-FrameRateMeter.cs) | Upscaler | Running mean of the frame time. |
| [`FrameReport`](src-DxgiProxy-Latency-LowLatency.cpp) | DxgiProxy/Latency | One frame in NVIDIA's latency report. |
| [`FrameScene`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | A frame's instances and GPU instance groups, as SetInstances and SetGpuGroups hand them over. |
| [`FrameTimeRing`](src-Diagnostics-DebugOptions.cs) | Diagnostics | The last frame times, newest last: what the window's strip draws. |
| [`FrameWork`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | One frame's work between the steps of OnFrame (Raytracing.cpp). |
| [`FuelTelemetry`](src-Dashboard-FuelTelemetry.cs) | Dashboard | What the dashboard's resource tapes mark: where on each tape engines run dry, and whether an engine lit now is empty. |
| [`GameHost`](src-Settings-BundledSettings.cs) | Settings | The game as the store's host. |
| [`GameRestart`](src-Window-GameRestart.cs) | Window | KSP started anew, for settings that take effect only at a start. |
| [`GameTelemetry`](src-Dashboard-GameTelemetry.cs) | Dashboard | What every page of a game in progress may show, in no vessel: the game's mode, its funds, science and reputation, the time and the calendar, and time warp; saving and leaving to the main menu. |
| [`GaugeMode`](src-Hud-RoundGauge.cs) | Hud | What the round gauge shows (docs/player/navball.md). |
| [`GaugeReading`](src-Hud-GaugeReadings.cs) | Hud | A value as the round gauge shows it. |
| [`GaugeReadings`](src-Hud-GaugeReadings.cs) | Hud | The round gauge's figures from plain numbers (RoundGauge reads them from the game): what the digits say and where the arc stands, on scales that are fixed for each figure. |
| [`GaugeRightClick`](src-Hud-RoundGauge.cs) | Hud | The right mouse button on the round gauge's Button, which itself answers the left one only. |
| [`GeometryDescEx`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | NVAPI\_D3D12\_RAYTRACING\_GEOMETRY\_DESC\_EX: the type, the flags and a union of which this uses the triangles and the triangles with an OMM, padded to the union's size (its displacement micromap, sphere and linear swept sphere members). |
| [`GoneGroup`](src-Engineer-Planner-StageBudget.cs) | Engineer | A group gone for good as a step starts. |
| [`GoneSection`](src-Engineer-Planner-RouteSteps.cs) | Engineer | A section, or the rest (0), gone for good as a step starts (StageBudget.GoneGroup). |
| [`GpuClass`](src-Vendor-GpuClass.cs) | Vendor | The classes of graphics card the profiles' values differ by: what the card can run, not a model. |
| [`GpuClasses`](src-Vendor-GpuClass.cs) | Vendor | The GpuClass of the card KSP renders on, and what the profiles and settings ask of one. |
| [`GpuGroup`](src-DxgiProxy-Raytracing-RaytracingScene.cpp) | DxgiProxy/Raytracing | A group as the GPU pass reads it (Raytracing/Shaders/GpuInstances.hlsl). |
| [`GpuGroup`](src-Proxy-RtNative.cs) | Proxy | A run of the GPU's instances, as RtGpuInstanceGroup in Raytracing.h. |
| [`GpuProfiler`](src-DxgiProxy-Diagnostics-GpuProfiler.h) | DxgiProxy/Diagnostics | The timestamp queries of the last few frames on Unity's device, and the last complete frame's result. |
| [`GpuProfiler`](src-Probe-GpuProfiler.cs) | Probe | With -redefinitionGpuProfile: where the GPU's time goes inside Unity's frame, named by camera, pass and the mod whose work it is. |
| [`GraphicsModule`](src-Modules-GraphicsModule.cs) | Modules | A module made of its settings. |
| [`GraphicsProfile`](src-Settings-GraphicsProfile.cs) | Settings | A graphics profile as the chooser shows it, with the values of ReDefinition's own modules. |
| [`Group`](src-DxgiProxy-Raytracing-Shaders-GpuInstances.hlsl) | DxgiProxy/Raytracing | A run of the GPU's instances as AddGpuInstancesLocked writes it (GpuGroup, RaytracingScene.cpp): one mesh and material for all of them. |
| [`Group`](src-Probe-ShaderInventory.cs) | Probe | One shader's materials and what they hold. |
| [`GuideTargets`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | The guides DLSS Ray Reconstruction takes (Raytracing/Shaders/Reconstruct.hlsl). |
| [`HandlePacket`](src-Proxy-D3d12Bridge.cs) | Proxy | Event 21, a pass destroyed, and event 23, a texture's shared copy released, as D3d12HandlePacket lays them out. |
| [`HandOver`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | What the main thread hands over (SetMesh, ReleaseMesh, SetMaterial, ReleaseMaterial, SetInstances, SetGpuGroups, SetMaterialTexture), written under handOverLock alone. |
| [`HarmonyHook`](src-Core-HarmonyHooks.cs) | Core | One Harmony patch of a bundled mod. |
| [`HarmonyHooks`](src-Core-HarmonyHooks.cs) | Core | The Harmony plumbing every hook into KSP or another mod goes through. |
| [`HeldQuality`](src-Settings-Behaviours-KspBehaviour.cs) | Settings | What other mods set over Unity's quality level for the scene, which a new level would take back until the next scene. |
| [`HeldVessel`](src-Hud-HeldVessel.cs) | Hud | A vessel a static cache was worked out for, held without keeping it, and the parts it hangs on to, alive once its scene is gone. |
| [`HistoryResets`](src-Api-Internal-HistoryResets.cs) | Api | Which frames reset the temporal history, and for whom (SharedFrame). |
| [`Hit`](src-DxgiProxy-Raytracing-Shaders-RtCommon.hlsli) | DxgiProxy/Raytracing | Where a ray meets the scene: the surface's point, its normal turned towards the ray, its texture coordinate and material. |
| [`HookList`1`](src-Api-Internal-HookList.cs) | Api | Handlers other mods register with ReDefinition.Api. |
| [`HookProbe`](src-Diagnostics-HookProbe.cs) | Diagnostics | Registers a handler on each of the three hooks and writes down, once per scene and hook, that it was called and with what. |
| [`Hooks`](src-Api-Hooks.cs) | Api | &lt;summary&gt; Places in the frame where a mod adds commands, while ReDefinition's upscaler or frame generation runs. |
| [`HostStack`](src-Upscaler-Compatibility-HostStack.Duplicates.cs) | Upscaler | The other mods' antialiasing without a second one on the same camera, while ReDefinition neither upscales nor generates frames (OwnSettings.OneAntialiasing). |
| [`HostStack`](src-Upscaler-Compatibility-HostStack.Kfg.cs) | Upscaler | Kerbal Frame Generator (HostStack). |
| [`HostStack`](src-Upscaler-Compatibility-HostStack.ScattererTaa.cs) | Upscaler | Scatterer's TAA and what it leaves behind (HostStack). |
| [`HostStack`](src-Upscaler-Compatibility-HostStack.Smaa.cs) | Upscaler | Scatterer's and Deferred's SMAA (HostStack). |
| [`HostStack`](src-Upscaler-Compatibility-HostStack.Tufx.cs) | Upscaler | TUFX's antialiasing (HostStack). |
| [`HostStack`](src-Upscaler-Compatibility-HostStack.cs) | Upscaler | Reads and configures the temporal and spatial filters of other mods. |
| [`HudTooltips`](src-Hud-HudTooltips.cs) | Hud | The tooltips both scenes share: the staging stack's and the delta-v tools' button, checked twice a second. |
| [`HudTooltipsEditor`](src-Hud-HudTooltips.cs) | Hud | The editors' tooltips, with the staging's reset button, which asks before it resets. |
| [`HudTooltipsFlight`](src-Hud-HudTooltips.cs) | Hud | Tooltips for the buttons of KSP's HUD that have none. |
| [`IBundledMod`](src-Settings-BundledSetting.cs) | Settings | A mod whose settings the window shows, reached through reflection (docs/reference/how-each-mod-keeps-its-settings.md). |
| [`IconColumn`](src-Hud-StageInfoColumns.cs) | Hud | An icon list's own vertical layout and widths, to be put back. |
| [`IconColumnsLayout`](src-Hud-IconColumnsLayout.cs) | Hud | A layout of a stage's part icons between KSP's one column and two columns, blended by `Blend` from 0 (one column, as KSP's vertical layout lays them) to 1 (two columns, filled left to right). |
| [`IconSprites`](src-Ui-IconSprites.cs) | Ui | Sprites of whole textures from GameData, by their GameDatabase path, made once and kept: the textures stay loaded for the whole game. |
| [`Ids`](src-Api-Internal-SharedFrame.cs) | Api | In a class of their own, initialised when the first frame begins: the state's properties are read outside Unity too (tests), where PropertyToID cannot run. |
| [`Ids`](src-Upscaler-Compatibility-TufxPostProcessing.cs) | Upscaler | Kept apart, so that nothing outside the game touches Shader. |
| [`Ids`](src-Upscaler-Rig-UpscalerMasks.cs) | Upscaler | The shader property ids the masks read from source materials and set on the mask shader. |
| [`IGraphicsModule`](src-Modules-GraphicsModule.cs) | Modules | One of ReDefinition's own features -- the upscaler, frame generation, raytracing and the others in OurModules -- as the profiles and the settings windows see it (docs/development/architecture.md). |
| [`Impact`](src-Hud-Impact.cs) | Hud | When a vessel's path meets the ground. |
| [`Incoming`](src-Dashboard-DashboardServer.cs) | Dashboard | A message from a network thread, waiting for Update: the client that sent it and its text. |
| [`Input`](src-DxgiProxy-FrameGeneration-FrameGeneration.h) | DxgiProxy/FrameGeneration | One registered Unity texture and its two shared twins. |
| [`Input`](src-Probe-VendorProbe.cs) | Probe | INPUT with the union as large as its largest member, MOUSEINPUT. |
| [`Inputs`](src-DxgiProxy-Raytracing-RaytracingMegaGeometry.h) | DxgiProxy/Raytracing | One cluster operation's inputs, for its sizes and its execution alike. |
| [`InputsEx`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | A structure's inputs as D3D12\_BUILD\_RAYTRACING\_ACCELERATION\_STRUCTURE\_INPUTS has them, with a stride for the geometries and the extended geometry descriptions. |
| [`Instance`](src-Proxy-RtNative.cs) | Proxy | One instance of a mesh in a frame (KspRtSetInstances), as RtInstance in Raytracing.h. |
| [`InstanceData`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | Per instance of the scene, by its InstanceID, as the shaders read it (InstanceData, RtCommon.hlsli). |
| [`InstanceData`](src-DxgiProxy-Raytracing-Shaders-GpuInstances.hlsl) | DxgiProxy/Raytracing | RtCommon.hlsli's InstanceData. |
| [`InstanceData`](src-DxgiProxy-Raytracing-Shaders-RtCommon.hlsli) | DxgiProxy/Raytracing | Per instance of the scene, by its InstanceID (Raytracing.h, InstanceData; GpuInstances.hlsl writes the GPU's). |
| [`InstanceDesc`](src-DxgiProxy-Raytracing-Shaders-GpuInstances.hlsl) | DxgiProxy/Raytracing | D3D12\_RAYTRACING\_INSTANCE\_DESC: the transform's rows, InstanceID (24 bits) and InstanceMask (8), InstanceContributionToHitGroupIndex (24) and Flags (8), the bottom-level structure's address. |
| [`IntelDownloader`](src-Vendor-IntelDownloader.cs) | Vendor | The player's download of Intel's DLLs (IntelFiles) from Intel's own release of the XeSS SDK on GitHub, as NvidiaDownloader does NVIDIA's. |
| [`IntelFiles`](src-Vendor-IntelFiles.cs) | Vendor | Intel's DLLs XeSS needs, as they lie in Intel's own release of the XeSS SDK 3.0.2 on GitHub: libxess.dll for XeSS super resolution, libxess\_fg.dll and libxell.dll for XeSS frame generation and XeLL. |
| [`IRingPacket`1`](src-Proxy-PacketRing.cs) | Proxy | A packet a ring sends: copied into the one boxed copy the ring keeps of its type (PacketRing.Issue), as this = packet. |
| [`IRtGpuSource`](src-Raytracing-RtScene.cs) | Raytracing | Where the GPU's instances come from: Parallax's scatter in the game (RtKspMods). |
| [`IRtSource`](src-Raytracing-RtScene.cs) | Raytracing | Where the rays' scene comes from: KSP's parts, terrain and buildings in the game (src/Raytracing/Ksp), all renderers of a scene in the test player. |
| [`IStoreHost`](src-Settings-BundledFile.cs) | Settings | What the store needs of the game (docs/development/architecture.md): bundled.cfg, the mods, the save loaded, what installed mods require, and ReDefinition's log -- the game's own in BundledSettings, a stand-in in the tests. |
| [`Item`](src-Vendor-AmperePackage.cs) | Vendor | One file of the zip, as its central directory gives it, and where it goes, relative to KSP's folder with '/' between folders. |
| [`Item`](src-Vendor-IntelFiles.cs) | Vendor | A file of the release: NvidiaFiles' entry for it, what it is for, and the oldest version that runs. |
| [`Job`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | The baker's thread: jobs in, results out. |
| [`Json`](src-Dashboard-Json.cs) | Dashboard | &lt;summary&gt; The little JSON this mod needs: values out, objects and arrays among them, and flat objects of strings, numbers and arrays of strings in. |
| [`KeptBindings`](src-Settings-KeptBindings.cs) | Settings | The bindings ReDefinition keeps for a mod that has no member of its own: a KEY without `member` in a registration. |
| [`KeyboardInput`](src-Probe-VendorProbe.cs) | Probe | KEYBDINPUT, laid out as Windows declares it. |
| [`KeyCapture`](src-Window-Controls-KeyCapture.cs) | Window | Taking a key from the player: the row says it is listening, the next key pressed is taken, Escape cancels (and does nothing else: EscapeGuard). |
| [`KeyCombination`](src-Settings-KeyCombination.cs) | Settings | A key binding: up to two modifiers and one key. |
| [`KeyGroup`](src-Window-Controls-KspKeyBindings.cs) | Window | Where a name that starts like this belongs, and where its binding counts. |
| [`Keys`](src-Api-Keys.cs) | Api | &lt;summary&gt; The key bindings ReDefinition holds, so that a mod does not have to keep one of its own. |
| [`Kind`](src-Scenery-KscGrass.cs) | Scenery | One of Parallax's grass scatters, with what lifts and draws it. |
| [`Kind`](src-Upscaler-Rig-UpscalerMasks.cs) | Upscaler | What a material is to the reactive mask (KindOf). |
| [`KscArrival`](src-Menu-KscArrival.cs) | Menu | The way from the main menu to the space centre as one flight. |
| [`KscArrivalCheck`](src-Menu-KscArrival.cs) | Menu | In the test, at the end in the space centre, it logs where each camera draws and how bright that is. |
| [`KscArrivalDescent`](src-Menu-KscArrival.cs) | Menu | The space centre's half: from over the place down to KSP's own view. |
| [`KscArrivalMenu`](src-Menu-KscArrival.cs) | Menu | The menu's half: the camera's way in, the picture, then KSP's load. |
| [`KscArrivalOverlay`](src-Menu-KscArrival.cs) | Menu | The picture over everything until the space centre's camera takes over. |
| [`KscButtons`](src-Hud-KscButtons.cs) | Hud | The space centre's facility buttons (Buttons\_VAB, Buttons\_SPH, ... |
| [`KscGrass`](src-Scenery-KscGrass.cs) | Scenery | Parallax's grass on the space centre's lawns. |
| [`KscGrassGap`](src-Probe-KscGrassGap.cs) | Probe | With -redefinitionKscGrassGap, in a flight at the space centre, the probe logs how far the space centre's grass surfaces (its ground meshes' grass materials) stand above the terrain under them (PQS.GetSurfaceHeight with the KSC's flattening). |
| [`KscGround`](src-Scenery-KscGround.cs) | Scenery | The space centre's lawns drawn as Parallax's terrain beside them. |
| [`KscTelemetry`](src-Dashboard-KscTelemetry.cs) | Dashboard | What the dashboard's Space Center page shows and does: the buildings, the vessels to fly, the alarms, the active contracts and the crew. |
| [`KspAxes`](src-Window-Controls-KspAxes.cs) | Window | KSP's joystick and gamepad axes, as its input screen lists them (InputSettings.xml in sharedassets3.assets): the flight controls, the four custom axes, the wheels, EVA and the camera. |
| [`KspBehaviour`](src-Settings-Behaviours-KspBehaviour.cs) | Settings | KSP's own settings (KSP 1.12.5, decompiled): what their registration cannot say in data. |
| [`KspKeyBindings`](src-Window-Controls-KspKeyBindings.cs) | Window | KSP's own key bindings, read from GameSettings rather than listed by hand: every static KeyBinding field there (about 119 in KSP 1.12.5), each with a primary and a secondary key. |
| [`KspMipmapBias`](src-Upscaler-Rig-KspMipmapBias.cs) | Upscaler | Applies the mipmap bias only to textures that end up in the upscaled image. |
| [`KspPresets`](src-Settings-Behaviours-KspBehaviour.cs) | Settings | KSP's terrain detail presets, by name: Low, Default and High unless something has added more. |
| [`KspReset`](src-Settings-KspReset.cs) | Settings | KSP's own reset, as its settings screen's Reset does it (GameSettings.ResetSettings, decompiled): every GameSettings field to its default (SetDefaultValues), the key bindings of the keyboard layout KSP detects, its terrain detail presets anew, then applied. |
| [`KspSettingsSection`](src-Window-KspSettingsSection.cs) | Window | A ReDefinition section in KSP's own settings dialog -- the one the pause menus of flight and the space centre open -- at the end of its graphics part. |
| [`KspShipped`](src-Window-KspShipped.cs) | Window | What KSP ships for its settings, read without touching the player's. |
| [`KspUiState`](src-Window-KspUiState.cs) | Window | Whether KSP's interface shows, as the mods read it. |
| [`LatencyMarkerParams`](src-DxgiProxy-Latency-LowLatency.cpp) | DxgiProxy/Latency | A latency marker for a frame, for NvAPI\_D3D\_SetLatencyMarker. |
| [`LatencyResultParams`](src-DxgiProxy-Latency-LowLatency.cpp) | DxgiProxy/Latency | What NvAPI\_D3D\_GetLatency fills: the reports of the last 64 frames. |
| [`Lawn`](src-Scenery-KscGrass.cs) | Scenery | A triangle of the space centre's lawns, relative to the space centre's root. |
| [`LawnMap`](src-Scenery-KscGrass.cs) | Scenery | The lawns' map's data, worked out off the main thread. |
| [`Layout`](src-Window-KspSettingsSection.cs) | Window | The widths of a row: KSP's own graphics rows, or those of ReDefinition's settings window, whose rows end in a grey column naming where each comes from -- so that these line up with the other mods' rows there. |
| [`LayoutSnapshot`](src-Hud-StageInfoColumns.cs) | Hud | A vertical layout's settings, to be put back. |
| [`Leg`](src-Engineer-Planner-RoutePlanner.cs) | Engineer | What going from one stop to the next costs, burn by burn. |
| [`LegLine`](src-Engineer-Planner-RoutePlanner.cs) | Engineer | One burn of a leg, as the planner lists it. |
| [`Level`](src-DxgiProxy-Raytracing-RaytracingOmmBake.cpp) | DxgiProxy/Raytracing | One level's micro-triangles along the curve, and the cells of the grid by the micro-triangle that fills them. |
| [`Light`](src-Scenery-RunwayLights.cs) | Scenery | Per light, found with it: its materials and, for each, the property its colour is in and the time-of-day animation that sets it, if one does. |
| [`LightProbe`](src-Probe-LightProbe.cs) | Probe | The raytracing's light, driven by the scene probe (-redefinitionProbeLight). |
| [`LimitedStream`](src-Vendor-NvidiaFiles.cs) | Vendor | At most length bytes of a stream, left open: the compressed data, so that inflating cannot read past it. |
| [`Limits`](src-Proxy-FrameGenerationChoice.cs) | Proxy | What the proxy says the technique allows now. |
| [`Line`](src-Upscaler-Compatibility-HostStack.cs) | Upscaler | One row of the report the diagnostics window shows: a mod's filter and its state. |
| [`LiveSection`](src-Engineer-Planner-PlannerView.Sections.cs) | Engineer | A section as the plan works with it now. |
| [`LoadingScreenWindows`](src-Window-LoadingScreenWindows.cs) | Window | Keeps the Toolbar's buttons and MechJeb's menu off KSP's black screen between scenes. |
| [`LoadMonitor`](src-DxgiProxy-Latency-LoadMonitor.h) | DxgiProxy/Latency | The sampler of the main and render threads' CPU time and the GPU's load, described above. |
| [`LoadSample`](src-DxgiProxy-Latency-LoadMonitor.h) | DxgiProxy/Latency | One second's load: the two threads' share of a core, the GPU engine's and this process' part of it. |
| [`LoadState`](src-Proxy-FrameGenerationBridge.cs) | Proxy | What ReadLoad found about the proxy's load figures. |
| [`Log`](src-Core-Log.cs) | Core | The tag every line ReDefinition writes into KSP.log begins with. |
| [`LogicalGpuData`](src-DxgiProxy-Upscalers-NvidiaGpu.cpp) | DxgiProxy/Upscalers | A logical GPU's data (NvAPI\_GPU\_GetLogicalGpuInfo): its adapter and physical GPUs. |
| [`Look`](src-Hud-KscButtons.cs) | Hud | One facility button's four sprites. |
| [`LowLatency`](src-DxgiProxy-Latency-LowLatency.h) | DxgiProxy/Latency | Lower latency for the game's frames where Streamline's Reflex does not run (frame generation off, FSR's, DLSS Ray Reconstruction alone), and a measure of it on every GPU. |
| [`LowLatencySetting`](src-Settings-LowLatencySetting.cs) | Settings | The low latency row: Auto, or Off. |
| [`MainMenuEntry`](src-Window-MainMenuEntry.cs) | Window | A ReDefinition entry in KSP's main menu, directly under Settings. |
| [`ManeuverGizmos`](src-Scaling-ScalingAddon.cs) | Scaling | The maneuver node's gizmo. |
| [`MapNodeScale`](src-Scaling-MapNodeScale.cs) | Scaling | The scaling itself; KSPAddon starts a class in one scene, hence one subclass per scene. |
| [`MapNodeScaleFlight`](src-Scaling-MapNodeScale.cs) | Scaling | The map's icons and their captions at the UI scale. |
| [`MapNodeScaleTrackingStation`](src-Scaling-MapNodeScale.cs) | Scaling | The same in the tracking station. |
| [`MarkedText`](src-Window-SettingsWindow-SettingsWindow.Navigation.cs) | Window | A row's name with its marks, kept per name until either mark changes: KSP asks for the label's text in every frame it shows. |
| [`MaskCopy`](src-Upscaler-Rig-UpscalerMasks.cs) | Upscaler | A mask-shader material standing in for one source material (CopyFor). |
| [`MaterialData`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | A material as the shaders read it (MaterialData, RtCommon.hlsli), in the slot's materials buffer; made from RtMaterialDesc by SetMaterial. |
| [`MaterialData`](src-DxgiProxy-Raytracing-Shaders-RtCommon.hlsli) | DxgiProxy/Raytracing | A material as the proxy writes it (Raytracing.h, MaterialData), by its index. |
| [`MaterialDesc`](src-Proxy-RtNative.cs) | Proxy | A material for KspRtSetMaterial, as RtMaterialDesc in Raytracing.h. |
| [`MaterialEntry`](src-Raytracing-RtScene.cs) | Raytracing | A material handed over. |
| [`MaterialKind`](src-Upscaler-Rig-UpscalerMasks.cs) | Upscaler | A material's kind with the queue, shader and blend it was worked out from, to notice when they change. |
| [`MemberPath`](src-Settings-MemberPath.cs) | Settings | A member path of a registration (docs/modders/registering-a-mod.md): a type's full name and the members from it. |
| [`MenuFireworks`](src-Menu-MenuFireworks.cs) | Menu | Fireworks on Kerbin's night side in the main menu (OwnSettings.MenuFireworks). |
| [`MenuSun`](src-Menu-KscArrival.cs) | Menu | The menu's sun turned to an hour angle over the space centre. |
| [`MenuTelemetry`](src-Dashboard-MenuTelemetry.cs) | Dashboard | What the dashboard's menu page shows and does, in no vessel: the game's scene, KSP's progress while it loads, the saves to go on with, and loading one or quitting from the main menu. |
| [`Mesh`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | A mesh on the device: its geometry, its bottom-level structure and its descriptor slot. |
| [`MeshDesc`](src-Proxy-RtNative.cs) | Proxy | A mesh for KspRtSetMesh, as RtMeshDesc in Raytracing.h; the proxy copies the arrays before the call returns. |
| [`MeshEntry`](src-Raytracing-RtScene.cs) | Raytracing | A submesh handed over. |
| [`ModBehaviour`](src-Settings-ModBehaviour.cs) | Settings | What a registration cannot say in data (docs/development/architecture.md): a mod that keeps its settings per scene, in a config node beside its running object, behind hooks. |
| [`ModBehaviours`](src-Settings-ModBehaviour.cs) | Settings | The behaviours by the names registrations give them. |
| [`ModCost`](src-Probe-ModCost.cs) | Probe | With -redefinitionProbeModCost, in a probe flight left to run (-redefinitionProbeStay, with -redefinitionGpuProfile): what each graphics mod costs the frame, by switching it off for a while. |
| [`ModDefaults`](src-Settings-ModDefaults.cs) | Settings | The defaults of every bundled mod, per build (docs/reference/mod-defaults.md): what the reset sets, and what a profile starts from (docs/player/graphics-profiles.md). |
| [`ModeButtonTiles`](src-Engineer-ModeButtonTiles.cs) | Engineer | The planner button's tiles, made in the game from the cargo button's tiles as they are: KSP's own, or a UI theme's such as ZTheme's, which replaces them with flat ones. |
| [`ModFolder`](src-Settings-MemberPath.cs) | Settings | Which assemblies a registration may reach: those loaded from the same folder under GameData as the type it detects. |
| [`ModProfiles`](src-Settings-ModProfiles.cs) | Settings | What a graphics profile sets for each registered mod: the PROFILE blocks of its registration with the profile's name that fit the installed build, taken as the defaults' blocks are (ModDefaults.Fitting; docs/modders/registering-a-mod.md). |
| [`ModRegistration`](src-Settings-ModRegistration.cs) | Settings | A mod's registration: everything ReDefinition needs to bundle its settings, from a MOD\_SETTINGS node in the GameDatabase -- docs/modders/registering-a-mod.md is the specification this reads by. |
| [`ModRegistry`](src-Settings-ModRegistry.cs) | Settings | The registrations of the mods ReDefinition bundles, from the GameDatabase -- its own in GameData/ReDefinition/Mods and any another mod or pack ships -- and the mods built from them. |
| [`ModRow`](src-Diagnostics-ReDefinitionAddon.DiagnosticsMods.cs) | Diagnostics | One line of a list: its name column, its text, and the colour it is drawn in. |
| [`ModsList`](src-Diagnostics-ReDefinitionAddon.DiagnosticsMods.cs) | Diagnostics | The page's three lists, picked by the buttons at its top: the mods' state, their registrations, their code. |
| [`Module`](src-DxgiProxy-Latency-CpuSampler.cpp) | DxgiProxy/Latency | A loaded module's address range, for telling return addresses from other values. |
| [`ModuleDialog`](src-Modules-GraphicsModule.cs) | Modules | A row of ReDefinition's own whose button opens a dialog. |
| [`ModuleProfiles`](src-Modules-ModuleProfiles.cs) | Modules | A graphics profile's MODULE nodes (docs/player/graphics-profiles.md) onto ReDefinition's own modules (OurModules); the registered mods' part is ProfileApplier's. |
| [`ModuleSetting`](src-Modules-GraphicsModule.cs) | Modules | One setting of a module: what a profile's MODULE node sets, and a row under General. |
| [`ModWindowClose`](src-Window-ModWindowClose.cs) | Window | A close button on the own settings window of a mod bundled here. |
| [`ModWindowsAddon`](src-Window-ModWindowsAddon.cs) | Window | The windows around the bundled settings: close buttons on the mods' own windows (ModWindowClose), the toolbar buttons taken over (ToolbarTakeover), and the open settings window following a change made in another window. |
| [`ModWindowScale`](src-Scaling-ModWindowScale.cs) | Scaling | Other mods' IMGUI windows at KSP's UI scale. |
| [`MoonGlow`](src-Raytracing-Ksp-MoonGlow.cs) | Raytracing | The moons of the planet the camera is at made to stand out in the sky: each disc a little brighter, with a soft glow round it, the more the darker the sky. |
| [`MotionVectorAudit`](src-Upscaler-MotionVectors-MotionVectorAudit.cs) | Upscaler | An instrument: whether the motion vectors every upscaler reads are right on the active vessel and on the ground around it, logged about every ten seconds in flight while the rig runs with the diagnostic measurements on (ReDefinitionAddon.DebugMode). |
| [`Moved`](src-Upscaler-FrameGeneration-RenderInterpolation.cs) | Upscaler | A part transform moved for this frame: its local position before, to restore exactly, and the world offset. |
| [`MovesDesc`](src-DxgiProxy-Raytracing-RaytracingMegaGeometry.h) | DxgiProxy/Raytracing | A move of cluster structures, which the service does not use: what is moved, and the most bytes. |
| [`NativeUpscalerLink`](src-Proxy-NativeUpscalerLink.cs) | Proxy | What DLSS (DlssBridge), AMD's upscaler (AmdUpscalerBridge) and XeSS (XessUpscalerBridge) share in reaching the dxgi.dll proxy. |
| [`NavballDockingMarker`](src-Hud-NavballDockingMarker.cs) | Hud | Where to point the nose to dock: while a docking port is the target, a marker on the navball stands in the direction into that port, the opposite of the way it faces (ModuleDockingNode.nodeTransform.forward). |
| [`NavballDrag`](src-Hud-NavballDrag.cs) | Hud | The navball moved sideways by dragging its show/hide button (docs/player/navball.md). |
| [`NavballDragHandle`](src-Hud-NavballDrag.cs) | Hud | On KSP's show/hide button: a drag moves the navball, a click still shows and hides it. |
| [`NavballSpeeds`](src-Hud-NavballSpeeds.cs) | Hud | The vessel's vertical and horizontal speed under the navball's SAS modes, on its left. |
| [`Needs`](src-Modules-TechniqueAvailability.cs) | Modules | What a technique waits for. |
| [`NgxCommonInfo`](src-DxgiProxy-Upscalers-NgxCore.h) | DxgiProxy/Upscalers | NVSDK\_NGX\_FeatureCommonInfo, handed to NGX's init. |
| [`NgxD3d11`](src-DxgiProxy-Upscalers-Dlss.cpp) | DxgiProxy/Upscalers | The driver's D3D11 exports the proxy calls. |
| [`NgxD3d12`](src-DxgiProxy-Upscalers-DlssRayReconstruction.cpp) | DxgiProxy/Upscalers | The driver's D3D12 exports the proxy calls. |
| [`NgxLoggingInfo`](src-DxgiProxy-Upscalers-NgxCore.h) | DxgiProxy/Upscalers | NVSDK\_NGX\_FeatureCommonInfo's logging: where NGX's log lines go. |
| [`NgxParameters`](src-DxgiProxy-Upscalers-NgxCore.h) | DxgiProxy/Upscalers | NGX's parameter map. |
| [`NgxPathList`](src-DxgiProxy-Upscalers-NgxCore.h) | DxgiProxy/Upscalers | NVSDK\_NGX\_PathListInfo: the folders NGX searches for a feature's DLL. |
| [`NgxRrFrame`](src-DxgiProxy-Upscalers-DlssRayReconstruction.h) | DxgiProxy/Upscalers | One frame for DLSS Ray Reconstruction through NGX: the proxy's Direct3D 12 copies of the frame's textures and the guides, and the values Streamline's sl.dlss\_d would hand NGX for the same RtReconstructPacket. |
| [`NgxSearch`](src-DxgiProxy-Upscalers-NgxCore.h) | DxgiProxy/Upscalers | The folders NGX searches for a feature's DLL, and the common info that hands them over with the logging. |
| [`NightAdaptation`](src-Raytracing-Ksp-NightAdaptation.cs) | Raytracing | How dark the sky is where the camera is, 0 by day to 1 once the sun is some degrees under the horizon. |
| [`Nozzle`](src-Engineer-Planner-Turning.cs) | Engineer | One RCS nozzle: where it sits and the force it pushes with at full thrust, in kN, in the vessel's frame; the axes it fires for. |
| [`NvidiaDownloader`](src-Vendor-NvidiaDownloader.cs) | Vendor | The player's download of NVIDIA's DLLs (NvidiaFiles) from NVIDIA's own release on GitHub. |
| [`NvidiaFiles`](src-Vendor-NvidiaFiles.cs) | Vendor | NVIDIA's DLLs DLSS and DLSS frame generation need, as they lie in NVIDIA's own release of the Streamline SDK 2.14.16 on GitHub, and what the player's GPU gets of them. |
| [`NvidiaGpuAnswer`](src-DxgiProxy-Upscalers-NvidiaGpu.h) | DxgiProxy/Upscalers | The NVIDIA GPU architecture of an adapter, through NVAPI (nvapi64.dll, part of NVIDIA's driver). |
| [`NvidiaGpuInfo`](src-DxgiProxy-Upscalers-NvidiaGpu.h) | DxgiProxy/Upscalers | An NVIDIA GPU as NVAPI names it. |
| [`Off`](src-Probe-ModCost.cs) | Probe | What one off window switched off, to switch it on again. |
| [`OmmArrayBuild`](src-DxgiProxy-Raytracing-RaytracingBuildFrame.h) | DxgiProxy/Raytracing | The micromap arrays to build before the structures that name them. |
| [`OmmFlags`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | How an instance of a mesh and a material stands with the micromaps: whether its flags drop FORCE\_NON\_OPAQUE (the micromap decides the opaque parts), and whether they switch the micromaps off. |
| [`OmmMemory`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | Opacity micromaps (RaytracingOmm.cpp). |
| [`OmmTriangles`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | Triangles with micromaps: D3D12's own description of them and the attachment. |
| [`OperationDesc`](src-DxgiProxy-Raytracing-RaytracingMegaGeometry.h) | DxgiProxy/Raytracing | One execution of a cluster operation. |
| [`Option`](src-Vendor-AmpereOptions.cs) | Vendor | One key of the ini the window offers as a row. |
| [`Origin`](src-Settings-SettingsEdit.cs) | Settings | What filled a row, where that was not the player, and with which value. |
| [`Original`](src-Raytracing-Ksp-EditorHallShine.cs) | Raytracing | A material's values before the change, for Restore. |
| [`Original`](src-Upscaler-MotionVectors-SkinnedMotionVectors.cs) | Upscaler | A renderer changed here, with the state it had before, to be put back. |
| [`OtherScalers`](src-Scaling-OtherScalers.cs) | Scaling | Other mods that scale what ReDefinition scales, their scaling turned off so that ReDefinition's applies alone and nothing is scaled twice. |
| [`OurModules`](src-Modules-OurModules.cs) | Modules | ReDefinition's own features as modules (docs/development/architecture.md): the upscaler, frame generation, raytracing, the hotkeys, the flight interface and the scaling of mods' windows, their settings over ReDefinition's settings file (OwnSettings). |
| [`Owner`](src-Window-ModWindowClose.cs) | Window | A bundled mod's settings window: drawn by the method of this name on this type or one derived from it. |
| [`OwnSettings`](src-Modules-OwnSettings.cs) | Modules | What the player chose, kept across sessions. |
| [`OwnSettingsReset`](src-Modules-OwnSettingsReset.cs) | Modules | ReDefinition's own settings as the settings window's Reset leaves them. |
| [`PacketRing`](src-Proxy-PacketRing.cs) | Proxy | Packets for a render event of the dxgi.dll proxy, each in a slot of its own: the render thread reads a packet some frames after the main thread wrote it. |
| [`PanelSituation`](src-Hud-Panel-FlightProfiles.cs) | Hud | The situations the flight panel has a profile for, and switches to by itself. |
| [`ParallaxKeywordsBehaviour`](src-Settings-Behaviours-ParallaxKeywordsBehaviour.cs) | Settings | Parallax's texture blending and ambient occlusion are shader keywords of the six terrain materials each body makes once as the game loads (ParallaxTerrainBody.LoadInitial) and every quad shares. |
| [`ParallaxScatterBehaviour`](src-Settings-Behaviours-ParallaxScatterBehaviour.cs) | Settings | Scatter density and distance are baked into every scatter while its configs load (PerformNormalisationConversions): range times the distance, population times the density, the originals kept. |
| [`ParallaxScatterFields`](src-Scenery-ParallaxScatterFields.cs) | Scenery | Parallax Continued's scatters as ReDefinition reads them, for the space centre's grass (KscGrass) and the rays (Raytracing.RtKspMods.ParallaxScatter). |
| [`ParallaxTessellation`](src-Settings-Behaviours-ParallaxTessellation.cs) | Settings | Parallax's tessellation edge length for the time the upscaler runs. |
| [`Part`](src-Vendor-AmperePackage.cs) | Vendor | What an install takes: the package without the super-resolution files, or those alone. |
| [`PartFacts`](src-Engineer-Planner-VesselShape.cs) | Engineer | What the planner needs to know of one part (EditorReadout). |
| [`PartGroupChoice`](src-Engineer-Planner-VesselShape.cs) | Engineer | A part of the vessel that can fly apart from the rest: the parts on one side of a decoupler or docking port that are still attached when it separates. |
| [`PartHighlight`](src-Engineer-Planner-PartHighlight.cs) | Engineer | Marks parts on the vessel in the editor, each in its own colour, with KSP's own part highlighter: always on in that colour while marked, back to KSP's default (on mouse-over) after. |
| [`PartRenderers`](src-Raytracing-Ksp-RtKspSources.cs) | Raytracing | A part's renderers as last found, and in which frame, looked for again every RefreshFrames. |
| [`PartTally`](src-Upscaler-MotionVectors-VesselMotionVectors.cs) | Upscaler | One part's audit over the report window. |
| [`Pass`](src-DxgiProxy-Managed-D3d12Compute.h) | DxgiProxy/Managed | One pass by handle; pendingFence and pendingCopies are the copies back a kD3d12DispatchNextFrame dispatch left for the pass's next. |
| [`PassState`](src-DxgiProxy-Managed-D3d12Compute.h) | DxgiProxy/Managed | What PassStatus reports for one pass. |
| [`PauseMenuEntry`](src-Window-PauseMenuEntry.cs) | Window | A ReDefinition button in the menu Escape opens, next to KSP's own. |
| [`Pdh`](src-DxgiProxy-Latency-LoadMonitor.cpp) | DxgiProxy/Latency | Windows' performance counters, loaded by hand like every optional system library here: a proxy that cannot find one still has to let the game start. |
| [`Pending`](src-DxgiProxy-Latency-LowLatency.h) | DxgiProxy/Latency | A Present the meter thread waits for on the GPU. |
| [`PendingMesh`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | A mesh handed over and not yet built: SetMesh's copy of its data. |
| [`PerCamera`](src-Raytracing-Ksp-EveCloudRelight.cs) | Raytracing | A camera's pass: its own command buffer and copy, made once. |
| [`PerfMonitor`](src-Probe-PerfMonitor.cs) | Probe | With -redefinitionPerfMonitor: what ReDefinition costs the main thread, without switching anything off. |
| [`PerSlot`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | A slot's share: what its list builds from and what it built. |
| [`PipelineOptionsParams`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | What the function of the id kSetCreatePipelineStateOptions takes. |
| [`Placement`](src-Vendor-NvidiaFiles.cs) | Vendor | A file checked by Extract into Partial, to go to Target. |
| [`PlannedSection`](src-Engineer-Planner-PlannerState.cs) | Engineer | A section of the vessel as the player adds it: what it is for, which of the vessel's parts it is, and for a satellite where it stays. |
| [`PlannerBodies`](src-Engineer-Planner-PlannerBodies.cs) | Engineer | The bodies of the loaded system as the planner needs them (PlannerBody), from FlightGlobals.Bodies: the stock system or whatever Kopernicus loads. |
| [`PlannerBody`](src-Engineer-Planner-RoutePlanner.cs) | Engineer | A body as the planner needs it, read from the game (PlannerBodies), so that the planner works for any system Kopernicus loads. |
| [`PlannerColors`](src-Engineer-Planner-PlannerWidgets.cs) | Engineer | The colours the planner draws with: one per stage, in firing order, and the red of a leg no stage pays for. |
| [`PlannerIcons`](src-Engineer-Planner-PlannerWidgets.cs) | Engineer | The planner's symbols (GameData/ReDefinition/Icons/Planner\_\*.png, drawn by tools/make\_icon.py) are white on clear. |
| [`PlannerPanel`](src-Engineer-PlannerPanel.cs) | Engineer | The planner (docs/player/planner.md) as a fifth panel of the editor, made as KSP's crew panel is. |
| [`PlannerState`](src-Engineer-Planner-PlannerState.cs) | Engineer | One vessel's plan: its route, with who flies to each destination and the choices for the steps before it, the stages saved or dropped on each step, the margin, whether plane changes count, and the vessel's sections. |
| [`PlannerView`](src-Engineer-Planner-PlannerView.Bars.cs) | Engineer | The bars of the route's steps and of the summary, and the stages' colours. |
| [`PlannerView`](src-Engineer-Planner-PlannerView.Dashboard.cs) | Engineer | The planner as the dashboard's VAB page shows and works it (src/Dashboard/EditorTelemetry.cs). |
| [`PlannerView`](src-Engineer-Planner-PlannerView.Fuel.cs) | Engineer | The planner's fuel plan: its rows, and the heading's summary. |
| [`PlannerView`](src-Engineer-Planner-PlannerView.Rows.cs) | Engineer | The planner's rows, built from KSP's dialog elements, so a UI theme reaches them as it reaches KSP's dialogs. |
| [`PlannerView`](src-Engineer-Planner-PlannerView.Sections.cs) | Engineer | The planner's sections (docs/player/planner.md) are parts of the vessel. |
| [`PlannerView`](src-Engineer-Planner-PlannerView.Thrust.cs) | Engineer | The planner's thrust section: its rows, and the heading's summary. |
| [`PlannerView`](src-Engineer-Planner-PlannerView.ThrustCheck.cs) | Engineer | The thrust section's figures and notes, worked out with the budget: per step its stages and burns, how fast what flies it turns, its RCS and electric charge. |
| [`PlannerView`](src-Engineer-Planner-PlannerView.cs) | Engineer | The planner (docs/player/planner.md) holds a route from destination to destination, A -&gt; B -&gt; C. |
| [`PlannerWidgets`](src-Engineer-Planner-PlannerWidgets.cs) | Engineer | The planner's own dialog elements: buttons with symbols, rows that answer a click, scroll lists as KSP's panels show them, symbols and blocks in a row. |
| [`PluginData`](src-Core-PluginData.cs) | Core | ReDefinition's settings folder, GameData/ReDefinition/PluginData: its own settings.cfg (OwnSettings) and bundled.cfg (BundledSettings). |
| [`Point`](src-DxgiProxy-FrameGeneration-XessFg.h) | DxgiProxy/FrameGeneration | A position or size in pixels, for a tagged resource's region. |
| [`Point`](src-DxgiProxy-Raytracing-RaytracingOmmBake.cpp) | DxgiProxy/Raytracing | A point on the barycentric grid, in grid steps. |
| [`Point`](src-Probe-ScreenCheck.cs) | Probe | Windows' POINT, which ClientToScreen fills. |
| [`Point2`](src-DxgiProxy-Raytracing-RaytracingOmmBake.cpp) | DxgiProxy/Raytracing | A point in texel space. |
| [`Pose`](src-Probe-LightProbe.cs) | Probe | A camera pose of the pad shots: its name in the file names and its pitch. |
| [`PrebuildExParams`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | What the function of the id kGetPrebuildInfoEx takes. |
| [`PresentStatus`](src-DxgiProxy-FrameGeneration-XessFg.h) | DxgiProxy/FrameGeneration | What the last Present did, read by FrameGeneration::ReadXessStateLocked. |
| [`PreviewMode`](src-Upscaler-Rig-UpscalerRig.Preview.cs) | Upscaler | What the diagnostics window's preview shows. |
| [`ProbeSwitchReset`](src-Probe-ProbeSwitchReset.cs) | Probe | The light probe's switches (RtCamera.ResetProbeSwitches, MoonGlow.HeldOff, the clouds' moonlight, the water debug view) off at every scene's start. |
| [`ProfileApplier`](src-Settings-ProfileApplier.cs) | Settings | Carries a graphics profile out (docs/player/graphics-profiles.md): the PROFILE blocks of the registrations onto the settings of the registered mods, the same way the settings window commits a change. |
| [`ProfileLibrary`](src-Settings-ProfileLibrary.cs) | Settings | Every profile in the GameDatabase, in the order it was loaded. |
| [`ProfileRegistration`](src-Settings-ModRegistration.cs) | Settings | What a graphics profile sets for one build, over the defaults: quality settings only. |
| [`ProfileReport`](src-Settings-ProfileReport.cs) | Settings | Makes the profiles visible before anything applies them. |
| [`Profiles`](src-Api-Profiles.cs) | Api | &lt;summary&gt; The graphics profile the player chose in ReDefinition's window. |
| [`ProfileTab`](src-Hud-Panel-ProfileTab.cs) | Hud | One profile of the flight panel, as a tab of KSP's maneuver panel. |
| [`ProfileValue`](src-Settings-ProfileValue.cs) | Settings | A value in a profile's MODULE node that differs by the graphics card: dlssModel = K (Rtx20 Rtx30), Default The alternatives stand in order, each with the classes it is for in brackets (GpuClass, by name, case aside). |
| [`Properties`](src-DxgiProxy-FrameGeneration-XessFg.h) | DxgiProxy/FrameGeneration | A context's needs and limits; the proxy reads only maxSupportedInterpolations. |
| [`ProvidedSettings`](src-Settings-Behaviours-ProvidedSettings.cs) | Settings | A behaviour a mod brings itself. |
| [`ProxyConfig`](src-DxgiProxy-Common-Config.h) | DxgiProxy/Common | Every setting of the ini's [Proxy] section, with its default. |
| [`ProxyDll`](src-Proxy-ProxyDll.cs) | Proxy | The library every call into the proxy is imported from. |
| [`ProxyEvents`](src-Proxy-ProxyEvents.cs) | Proxy | The ids of the render events the mod raises on Unity's render thread for the proxy (the proxy's ManagedBridge.cpp, DispatchRenderEvent). |
| [`ProxyIni`](src-Proxy-ProxyIni.cs) | Proxy | ReDefinitionProxy.ini beside KSP\_x64.exe, whose [Proxy] section the proxy reads: at the start for some keys, within a second of the file being saved for the others (docs/reference/proxy-settings.md). |
| [`ProxyLoad`](src-Proxy-ProxyLoad.cs) | Proxy | Whether the dxgi.dll next to KSP\_x64.exe is the one the game loaded. |
| [`ProxyNotice`](src-Window-ProxyNotice.cs) | Window | The main menu's word, once a game, where Windows refused the dxgi.dll proxy next to KSP\_x64.exe (ProxyLoad): without it, DLSS, AMD's upscaler, frame generation and raytracing are missing, and nothing else would say why. |
| [`QrCode`](src-Dashboard-QrCode.cs) | Dashboard | &lt;summary&gt; A QR code for a short text: byte mode, error correction level M, the smallest version (1 to 10) that holds it, mask 0. |
| [`QuadState`](src-Raytracing-Ksp-RtKspSources.cs) | Raytracing | What a quad was when last handed over, to tell when its mesh changed. |
| [`QualityOverrides`](src-Upscaler-Rig-QualityOverrides.cs) | Upscaler | Game-wide quality settings for the time the upscaler runs. |
| [`RadianceCache`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | The cache's buffers and its state between frames. |
| [`Random`](src-DxgiProxy-Raytracing-Shaders-RtCommon.hlsli) | DxgiProxy/Raytracing | One stream of the random numbers, MakeRandom's and NextFloat's. |
| [`Range`](src-DxgiProxy-Raytracing-RaytracingOmmBake.cpp) | DxgiProxy/Raytracing | The least and greatest alpha among the texels any bilinear sample inside a triangle reads. |
| [`RangeHandler`](src-Vendor-NvidiaDownloader.cs) | Vendor | The part of the archive for one file, into a temporary file: a server that sends more than asked for -- the whole archive, having ignored the range -- is stopped at once. |
| [`Raw`](src-Dashboard-Json.cs) | Dashboard | &lt;summary&gt;JSON already written, put in as it is.&lt;/summary&gt; |
| [`Raytracing`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | The service, one for the process (Get): what the managed side hands over, the device's objects, the meshes' structures, and each frame's trace, denoising and copies back. |
| [`Raytracing`](src-DxgiProxy-Raytracing-RaytracingBuildFrame.h) | DxgiProxy/Raytracing | One frame's work on the meshes' structures. |
| [`RaytracingLightColour`](src-Raytracing-Ksp-RtKsp.cs) | Raytracing | The colour of the raytraced light from the sky and the surfaces around a point (ReDefinitionDeferredReflections.shader, RtCamera.AmbientColour). |
| [`RaytracingMode`](src-Raytracing-Ksp-RtKsp.cs) | Raytracing | How much of the lighting is raytraced (docs/development/flow-raytracing.md, "What raytracing replaces"). |
| [`RcasSharpener`](src-Upscaler-Rig-RcasSharpener.cs) | Upscaler | FSR 3's RCAS pass on its own, after DLSS and XeSS. |
| [`RcsInfo`](src-Engineer-Planner-PlannerView.ThrustCheck.cs) | Engineer | What flies a step has of RCS, as the step starts, or as it docks at its end: its mass, its thrusters' thrust and combined Isp in vacuum, the RCS propellant on it and the delta-v that gives (SectionRcs). |
| [`ReactiveSource`](src-Upscaler-Rig-UpscalerMasks.cs) | Upscaler | Where the reactive mask comes from, as the settings choose it. |
| [`Read`](src-Probe-SceneProbe.cs) | Probe | A crop waiting to be read back: the file it goes to and the texture it is in. |
| [`Readout`](src-Hud-Readouts-ReadoutCatalog.cs) | Hud | One value the flight panel can show (HUD, docs/player/flight-panel.md). |
| [`ReadoutCatalog`](src-Hud-Readouts-ReadoutCatalog.cs) | Hud | Every value the flight panel can show, grouped as players look for them. |
| [`ReadoutFrame`](src-Hud-Readouts-ReadoutFrame.cs) | Hud | What the readouts read, taken once per refresh: the active vessel, its orbit and body, its target, and the heavier sums, each worked out on first use and kept for the refresh. |
| [`ReadoutMath`](src-Hud-Readouts-ReadoutMath.cs) | Hud | The sums behind the readouts that need no game: free of Unity and KSP, tested (ReadoutMathTests). |
| [`ReconstructPacket`](src-Proxy-RtNative.cs) | Proxy | Event 31's packet, as RtReconstructPacket in Raytracing.h: DLSS Ray Reconstruction for the frame whose raytracing made its guides. |
| [`ReDefinitionAddon`](src-Diagnostics-ReDefinitionAddon.Diagnostics.cs) | Diagnostics | The add-on's part for its diagnostics window (IMGUI), the shell: a live strip at the top (ReDefinitionAddon.DiagnosticsLiveStrip), the pages' list on the left, the selected page on the right (DiagnosticsPages, DiagnosticsMods), the pinned options at the foot. |
| [`ReDefinitionAddon`](src-Diagnostics-ReDefinitionAddon.DiagnosticsLiveStrip.cs) | Diagnostics | The diagnostics window's live strip: what runs, the frame rates, the frame time graph, latency and load, and the search, the "Changed" filter and the reset. |
| [`ReDefinitionAddon`](src-Diagnostics-ReDefinitionAddon.DiagnosticsMods.cs) | Diagnostics | The diagnostics window's page of other mods, three lists -- their state that decides the image, the registrations, and the assumptions about their code -- as tables the search filters by line. |
| [`ReDefinitionAddon`](src-Diagnostics-ReDefinitionAddon.DiagnosticsOptions.cs) | Diagnostics | The diagnostics window's options as data (DebugOption): what each is, where it is shown, how it is read and set, where it does not apply and whether it is saved. |
| [`ReDefinitionAddon`](src-Diagnostics-ReDefinitionAddon.DiagnosticsPages.cs) | Diagnostics | The diagnostics window's pages. |
| [`ReDefinitionAddon`](src-Diagnostics-ReDefinitionAddon.DiagnosticsRows.cs) | Diagnostics | How the diagnostics window draws an option by its kind (DebugOption). |
| [`ReDefinitionAddon`](src-Diagnostics-ReDefinitionAddon.FrameRates.cs) | Diagnostics | The add-on's part for the frame rates the window compares: with and without the upscaler, rendered and presented, and the load behind them. |
| [`ReDefinitionAddon`](src-Modules-ReDefinitionAddon.Setters.cs) | Modules | The add-on's setters: how each change to its own settings takes effect, on the rig or by building it anew. |
| [`ReDefinitionAddon`](src-Modules-ReDefinitionAddon.Settings.cs) | Modules | The add-on's part for its settings: what they are, how a change takes effect, and how they are loaded, saved and applied from a settings view. |
| [`ReDefinitionAddon`](src-ReDefinitionAddon.cs) | src | User interface and lifecycle of the upscaler. |
| [`ReDefinitionLegGrip`](src-Hud-ReDefinitionLegGrip.cs) | Hud | A landing leg's grip chosen as a grip pad's is (Breaking Ground's ModulePhysicMaterial, docs/player/leg-grip.md). |
| [`ReDefinitionLendScreens`](src-Ui-UnityMouseEvents.cs) | Ui | The loop tells systems apart by type; Unity's profiler shows the names. |
| [`ReDefinitionReflexFrameStart`](src-Proxy-ReflexFrames.cs) | Proxy | The loop tells systems apart by type; Unity's profiler shows the names. |
| [`ReDefinitionReflexSimulationEnd`](src-Proxy-ReflexFrames.cs) | Proxy | The system that ends the frame's simulation, after LateUpdate. |
| [`ReDefinitionTakeBackScreens`](src-Ui-UnityMouseEvents.cs) | Ui | The system after Unity's mouse events, which takes the screens back. |
| [`ReflectionProbeFix`](src-Scenery-ReflectionProbeFix.cs) | Scenery | KSP's flight reflection probe switched on again after it was switched off outside a flight (KSP 1.12.5, decompiled). |
| [`ReflexFrames`](src-Proxy-ReflexFrames.cs) | Proxy | NVIDIA Reflex and PC latency for the game's frames, which DLSS frame generation requires ("It is required for sl.reflex to be integrated", ProgrammingGuideDLSS\_G.md 8.0). |
| [`Regeneration`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | AMD FSR Ray Regeneration: its DLL's functions, its context, and the guides it takes (RaytracingRegenerate.cpp). |
| [`RegisteredMod`](src-Settings-RegisteredMod.Bindings.cs) | Settings | A registration's KEY blocks: the binding as the text of a KeyCombination, through the mod's members, a behaviour, or kept by ReDefinition itself. |
| [`RegisteredMod`](src-Settings-RegisteredMod.Dialogs.cs) | Settings | A mod's dialogs (DIALOG): a row with a button that opens one, drawn by ReDefinition's window around the content the mod's method hands it. |
| [`RegisteredMod`](src-Settings-RegisteredMod.FollowUps.cs) | Settings | What follows a setting's write where the registration names it: a shader global set from the value, a method of the mod called after it. |
| [`RegisteredMod`](src-Settings-RegisteredMod.cs) | Settings | A mod bundled from its registration (docs/modders/registering-a-mod.md): its settings reached through their member paths, or through a behaviour where a path cannot say it. |
| [`RenderDocCapture`](src-Probe-RenderDocCapture.cs) | Probe | RenderDoc's in-application API, where KSP was started under RenderDoc (tools/renderdoc\_probe.ps1): the scene probe takes a frame capture in the middle of its camera move, to look at Unity's motion vector pass draw by draw. |
| [`RenderInterpolation`](src-Upscaler-FrameGeneration-RenderInterpolation.cs) | Upscaler | The active vessel drawn where it is between the last two physics steps rather than where the last step left it. |
| [`RenderSizeEntry`](src-DxgiProxy-Upscalers-Dlss.h) | DxgiProxy/Upscalers | One answer of DLSS's optimal settings, kept for RenderSizes. |
| [`RenderTextures`](src-Upscaler-Rig-RenderTextures.cs) | Upscaler | The render textures of the upscaler and the passes around it: made, checked and released. |
| [`RequirementRegistration`](src-Settings-ModRegistration.cs) | Settings | What a mod needs of a setting, in force while the mod and the one `WhenInstalled` names are loaded. |
| [`Requirements`](src-Settings-Requirements.cs) | Settings | What a mod needs of a setting, enforced whatever profile is chosen (docs/reference/requirements.md): the last layer over the defaults, a profile and the window alike. |
| [`RequirementsInfo`](src-DxgiProxy-Raytracing-RaytracingMegaGeometry.h) | DxgiProxy/Raytracing | The memory a cluster operation needs, as the driver gives it. |
| [`RequirementsParams`](src-DxgiProxy-Raytracing-RaytracingMegaGeometry.h) | DxgiProxy/Raytracing | What the function of the id kGetRequirements takes. |
| [`RequirementTest`](src-Settings-ModRegistration.cs) | Settings | How a requirement tests a setting's value (REQUIRES). |
| [`Result`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | A bake done, for the render thread to make a set of. |
| [`Result`](src-Engineer-Planner-StageBudget.cs) | Engineer | What the budget works out for the route. |
| [`Result`](src-Engineer-Planner-StageSim.cs) | Engineer | The rows worked out, what each part burns in them, and where rocket engines ran dry. |
| [`Retired`](src-DxgiProxy-FrameGeneration-FrameGeneration.h) | DxgiProxy/FrameGeneration | Replaced shared textures that frames on the GPU may still read. |
| [`RnDNodeHooks`](src-Scaling-SpaceCentreScaling.cs) | Scaling | The tree nodes' scale for RDNode.Setup (SpaceCentreScaling). |
| [`Rounded`](src-Engineer-Planner-PlannerWidgets.cs) | Engineer | A white shape with slightly rounded corners, top, bottom or both, as KSP's crew panel rounds its lists: 9-sliced, tinted by the image's colour. |
| [`RoundGauge`](src-Hud-RoundGauge.Readings.cs) | Hud | What the round gauge reads for each mode, from the vessel and KSP's delta-v simulation, and the log of what it shows. |
| [`RoundGauge`](src-Hud-RoundGauge.cs) | Hud | KSP's vertical speed gauge made a digital gauge: the vertical speed stands at the navball (NavballSpeeds). |
| [`Route`](src-DxgiProxy-Raytracing-RaytracingReconstruct.cpp) | DxgiProxy/Raytracing | How a frame reaches DLSS Ray Reconstruction (ChooseRoute). |
| [`RoutePlanner`](src-Engineer-Planner-RoutePlanner.cs) | Engineer | The delta-v of a route, from the bodies' own gravity, size, rotation, atmosphere and orbits (src/Engineer/README.md). |
| [`RouteSection`](src-Engineer-Planner-RouteSteps.cs) | Engineer | A section of the vessel as the route needs it. |
| [`RouteStep`](src-Engineer-Planner-RouteSteps.cs) | Engineer | One step of the route: who flies it, from where to where, what it costs, and what leaves, docks or stays on it. |
| [`RouteSteps`](src-Engineer-Planner-RouteSteps.cs) | Engineer | The steps of a route (src/Engineer/README.md). |
| [`RouteStop`](src-Engineer-Planner-RoutePlanner.cs) | Engineer | One point of the route: a body, on its surface or in a circular orbit. |
| [`Row`](src-Diagnostics-DiagnosticsContent.cs) | Diagnostics | What one option's row and chip draw with. |
| [`Row`](src-Engineer-Planner-StageSim.cs) | Engineer | One stage, or the air-breathing engines' row, as the simulation works it out. |
| [`Row`](src-Settings-WindowLayout.cs) | Settings | A row with what sorts it: the registration's order, then its place among every mod's settings. |
| [`RtBufferPool`](src-DxgiProxy-Raytracing-RaytracingBuild.h) | DxgiProxy/Raytracing | Default-heap buffers of one kind (their flags and the state they are made in) in chunks. |
| [`RtCamera`](src-Raytracing-RtCamera.cs) | Raytracing | The raytracing of one camera (docs/development/flow-raytracing.md, "How the frame goes"). |
| [`RtDeferredLook`](src-Raytracing-RtDeferredLook.cs) | Raytracing | What of a surface's colour stays diffuse where Deferred shades it, for the forward light without Deferred (Raytracing.hlsl, ForwardLight): the same light and colour over the frame as with Deferred. |
| [`RtDenoisedSignal`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | The signals the denoiser filters. |
| [`RtEveClouds`](src-Raytracing-Ksp-RtEveClouds.cs) | Raytracing | EVE's cloud layer over the main body, for the rays (RtCommon.hlsli: CloudTransmittance, CloudOverSky). |
| [`RtFilter`](src-Raytracing-Ksp-RtKspSources.cs) | Raytracing | Opaque, drawn, on a layer the scene camera draws, and not hung on a camera. |
| [`RtForwardHighlight`](src-Raytracing-RtForwardHighlight.cs) | Raytracing | The sun's highlight a material's shader draws by itself. |
| [`RtFrameConstants`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | cbuffer Frame as the shaders read it (RtCommon.hlsli), field for field. |
| [`RtFramePacket`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | Event 30: a frame. |
| [`RtGpuInstanceGroup`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | A run of instances the GPU made, in the frame's t7. |
| [`RtGpuItem`](src-Raytracing-RtScene.cs) | Raytracing | Instances only the GPU knows: an append buffer of transforms (float4x4, the mesh's to the world, rows 0-2 read), filled for this frame before the camera draws, as Parallax fills its scatter's (ScatterRenderer.outputLOD0-2). |
| [`RtInstance`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | One instance of a mesh this frame: a 3x4 transform, rows first, from the mesh into camera-relative space; its material; the ray mask (bits 0-7) and flags (kRtInstance\*). |
| [`RtItem`](src-Raytracing-RtScene.cs) | Raytracing | One thing the rays see this frame: a submesh of a mesh with its material and its transform. |
| [`RtKsp`](src-Raytracing-Ksp-RtKsp.cs) | Raytracing | The raytracing in KSP: the scene camera's RtCamera while the setting is on, fed from KSP's scene -- vessels, terrain, the space centre -- with the sun, the sky, the floating origin's shifts and the upscaler's jitter. |
| [`RtKspMods`](src-Raytracing-Ksp-RtKspMods.cs) | Raytracing | The installed mods raytracing reaches into, each only where it is there (docs/development/flow-raytracing.md, "Installed mods"). |
| [`RtLateTrace`](src-Raytracing-RtCamera.cs) | Raytracing | RtCamera's trace after the frame (RtCamera.RenderLate), on the same camera. |
| [`RtLighting`](src-Raytracing-RtLighting.cs) | Raytracing | ReDefinition's two lighting shaders in Unity's place while raytracing is on (docs/development/flow-raytracing.md, "Where the raytraced light enters Unity's lighting"): the screen-space shadows, and, where Deferred has set its own, the deferred reflections. |
| [`RtLinearArena`](src-DxgiProxy-Raytracing-RaytracingBuild.h) | DxgiProxy/Raytracing | Buffers a slot's list takes ranges of one after the other, all free again once its list is done (Rewind): the uploads of a frame's meshes (an upload heap, mapped throughout) and their builds' scratch memory (UNORDERED\_ACCESS). |
| [`RtMaterial`](src-Raytracing-RtMaterial.cs) | Raytracing | What a ray that hits a surface takes of its material: albedo, specular colour, smoothness and emission, from the material's properties. |
| [`RtMaterialDesc`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | A material: linear albedo, and in w the alpha below which its texture cuts the surface out (0 for none). |
| [`RtMaterialIntent`](src-Raytracing-RtMaterialIntent.cs) | Raytracing | How a material's shine is meant, by its shader's family and its own values, for the surfaces the raytracing writes back into Unity's G-buffer (RtCommon.hlsli, SurfaceIntent). |
| [`RtMeshDesc`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | A mesh: vertexCount positions (three floats each), normals (three) and texture coordinates (two) or null, vertex colours (RGBA, a byte each, as Unity's Color32) or null for white, and indexCount indices, three per triangle. |
| [`RtNative`](src-Proxy-RtNative.cs) | Proxy | The proxy's raytracing service (src/DxgiProxy/Raytracing/Raytracing.h), as the managed side reaches it: exports called from the main thread, and packets for the render events 30 (a frame) and 31 (DLSS Ray Reconstruction). |
| [`RtParallaxScatter`](src-Raytracing-Ksp-RtKspSources.cs) | Raytracing | Parallax's scatter (rocks, trees, grass) as the GPU placed it this frame (RtKspMods.ParallaxScatter), and its grass lifted onto the space centre's lawns (Scenery.KscGrass). |
| [`RtPassEntry`](src-DxgiProxy-Raytracing-RaytracingInternal.h) | DxgiProxy/Raytracing | The passes, by the signal bit that asks for them, and the entry point each is compiled from (CMakeLists.txt embeds them as RT\_&lt;entry&gt;). |
| [`RtPoolRange`](src-DxgiProxy-Raytracing-RaytracingBuild.h) | DxgiProxy/Raytracing | A range of an RtBufferPool's chunk. |
| [`RtPosition`](src-Raytracing-RtScene.cs) | Raytracing | A position in double precision, for the camera in a world KSP moves. |
| [`RtReconstructPacket`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | Event 31: a frame for DLSS Ray Reconstruction, in place of DLSS Super Resolution. |
| [`RtReflectorLight`](src-Raytracing-RtReflectorLight.cs) | Raytracing | How much of the sun's light a body the sun lights sends to the scene, and how bright the raytracing makes it (docs/development/flow-raytracing.md, "Light sources"). |
| [`RtReflectors`](src-Raytracing-Ksp-RtReflectors.cs) | Raytracing | The bodies the sun lights, as the raytracing's lights (docs/development/flow-raytracing.md, "Light sources"). |
| [`RtScene`](src-Raytracing-RtScene.cs) | Raytracing | The meshes, materials and instances handed to the proxy. |
| [`RtScenerySource`](src-Raytracing-Ksp-RtKspSources.cs) | Raytracing | The buildings of the home body's cities -- the space centre, the launch sites -- near the camera; in the editors, their own scenery. |
| [`RtSettings`](src-Raytracing-RtCamera.cs) | Raytracing | What the raytracing of a camera does, as the settings choose it. |
| [`RtStockTerrain`](src-Raytracing-RtStockTerrain.cs) | Raytracing | The ground's colour as KSP's own terrain shaders give it (Terrain/PQS/\*), for the rays, worked out per vertex and handed over as the vertex colours, with the material's albedo black and its vertex factor 1 (RtScene). |
| [`RtStoredBuffer`](src-DxgiProxy-Raytracing-RaytracingBuild.h) | DxgiProxy/Raytracing | A buffer one of the two ways: a resource of its own, or a range of a pool. |
| [`RtTerrainColour`](src-Raytracing-RtTerrainColour.cs) | Raytracing | The ground's colour as Parallax's terrain shaders give it, for the rays. |
| [`RtTerrainSource`](src-Raytracing-Ksp-RtKspSources.cs) | Raytracing | The terrain's quads near the camera: every visible leaf of the main body's quad tree, from its root quads (PQS.quads, PQ.subNodes; decompiled). |
| [`RtVesselSource`](src-Raytracing-Ksp-RtKspSources.cs) | Raytracing | The loaded vessels' parts in flight, the ship in the editors. |
| [`Rule`](src-Settings-Requirements.cs) | Settings | One REQUIRES of a registration, on the setting of Key. |
| [`Run`](src-Engineer-Planner-StageBudget.cs) | Engineer | One working-out of the budget, holding what each stage and group has as the route goes on. |
| [`RunwayLights`](src-Scenery-RunwayLights.cs) | Scenery | The runway's lights dimmed. |
| [`Sample`](src-Upscaler-MotionVectors-MotionVectorAudit.cs) | Upscaler | One pixel read back: where and when it was taken, what it should show, and what came back. |
| [`Save`](src-Dashboard-MenuTelemetry.cs) | Dashboard | One save as last read: its files' times, by which a change is seen, and its entry in the list. |
| [`ScaledSpaceMotion`](src-Upscaler-MotionVectors-ScaledSpaceMotion.cs) | Upscaler | The distant planets' own motion in the motion vectors. |
| [`ScalingAddon`](src-Scaling-ScalingAddon.cs) | Scaling | Installs what scales at KSP's methods (ScalingHooks, RnDNodeHooks) and other mods' windows (ModWindowScale), and turns off other mods' scaling of the same things (OtherScalers), once, as the game starts. |
| [`ScalingHooks`](src-Scaling-ScalingHooks.cs) | Scaling | What KSP sizes once, as it makes it, at a fixed number of pixels (src/Scaling/README.md; decompiled). |
| [`ScattererBehaviour`](src-Settings-Behaviours-ScattererBehaviour.cs) | Settings | Its main settings are a MainSettingsReadWrite on Scatterer.Instance (mainSettings), loaded in every scene's Awake from the Scatterer\_config node in the GameDatabase (loadMainSettings). |
| [`ScattererCompatibility`](src-Upscaler-Compatibility-ScattererCompatibility.cs) | Upscaler | Scatterer's raymarched godrays, the light shafts through EVE's clouds (useRaymarchedCloudGodrays in its config), size themselves by the screen, not by their camera. |
| [`SceneMotion`](src-Upscaler-MotionVectors-SceneMotion.cs) | Upscaler | The scene camera's move from the frame before to this one, against the main body, as a matrix from this frame's clip space into the frame before's. |
| [`SceneProbe`](src-Probe-SceneProbe.cs) | Probe | A measurement the game runs on its own, started with -redefinitionProbe on KSP's command line. |
| [`SceneProbeEditor`](src-Probe-SceneProbe.cs) | Probe | In the VAB during the scene round trips: back to the space centre. |
| [`SceneProbeLauncher`](src-Probe-SceneProbe.cs) | Probe | In the main menu: the save's flight, once. |
| [`SceneProbeReturn`](src-Probe-SceneProbe.cs) | Probe | At the space centre during the scene round trips: back to the vessel's flight. |
| [`SceneProbeRunner`](src-Probe-SceneProbe.cs) | Probe | In the probe's flight: whichever measurement the switches ask for, by default the camera path's stages around the vessel with and without it, for each variant; then KSP quits. |
| [`ScreenCheck`](src-Probe-ScreenCheck.cs) | Probe | -redefinitionProbeScreenCheck, with the scene probe's flight: whether the screen's pixels hold for the cameras the upscaler draws into its texture (Upscaler/ScreenCoordinates), then KSP quits. |
| [`ScreenCoordinates`](src-Upscaler-Rig-ScreenCoordinates.cs) | Upscaler | The screen's pixels for every camera the rig draws into its texture in place of the screen. |
| [`ScreenFit`](src-Ui-ScreenFit.cs) | Ui | A dialog of ReDefinition's kept within the screen at KSP's UI scale. |
| [`ScreenRecordingBridge`](src-Proxy-ScreenRecordingBridge.cs) | Proxy | The proxy's screen recording (ScreenRecorder.h): what the monitor shows, frame by frame, the frames frame generation makes included, into ReDefinitionCaptures beside KSP\_x64.exe. |
| [`ScrollForwarder`](src-Ui-UiHygiene.cs) | Ui | Passes the mouse wheel on to what is above: on a text field, which takes the wheel and, with one line, does nothing with it (TMP\_InputField.OnScroll), so that the list it stands in scrolls (ScrollThrough). |
| [`ScrollThrough`](src-Ui-ScrollThrough.cs) | Ui | The mouse wheel over a button still scrolls the list under it. |
| [`SeaCase`](src-Probe-LightProbe.cs) | Probe | The ocean's cases (tools/sea\_reflection\_check.py, its CASES). |
| [`SeaFrame`](src-DxgiProxy-Raytracing-Shaders-RtCommon.hlsli) | DxgiProxy/Raytracing | The sea under a pixel. |
| [`SeaFrameAnchor`](src-Raytracing-Ksp-SeaFrameAnchor.cs) | Raytracing | The sea's frame for the waves (RtCamera.Sea; RtCommon.hlsli, MakeSeaFrame): a point on the main body's sea level, by latitude and longitude, so that it turns with the body, and its east and north, world space. |
| [`SeaHighlights`](src-Raytracing-Ksp-SeaHighlights.cs) | Raytracing | The sun's own glint on the sea, where the raytraced reflections do not carry it. |
| [`SectionKind`](src-Engineer-Planner-RouteSteps.cs) | Engineer | What a section of the vessel is for (PlannerState.Sections): it only sets what the planner has it do by itself. |
| [`SectionRcs`](src-Engineer-Planner-SectionRcs.cs) | Engineer | The RCS of a group of parts as a stage starts or after it burnt (-1 for none). |
| [`SectionState`](src-Engineer-Planner-RouteSteps.cs) | Engineer | Where one section is and what became of it, as the steps are walked through. |
| [`Segment`](src-Diagnostics-DiagnosticsContent.cs) | Diagnostics | A segment's text as wide as it needs and not under the minimum. |
| [`Segment`](src-Probe-GpuProfiler.cs) | Probe | One segment's GPU time over a report period. |
| [`Segment`](src-Probe-SceneProbe.cs) | Probe | A stretch of the path: per frame the change of heading and pitch, in degrees. |
| [`Segment`](src-Settings-MemberPath.cs) | Settings | One member of the path, resolved: a field, a property, an indexer with its key, or a method. |
| [`SegmentBar`](src-Engineer-Planner-PlannerWidgets.cs) | Engineer | A bar of coloured pieces side by side, each as wide as it is given: a leg's stages, or the whole route's. |
| [`Separation`](src-Engineer-Planner-VesselShape.cs) | Engineer | How a part separates the vessel: a decoupler stays with the side it is attached to; a radial decoupler and a docking port go with the side under them in the part tree. |
| [`Set`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | A set: a baked mesh's micromaps, shared by the meshes with the same texture coordinates and texture. |
| [`SettingCategory`](src-Settings-BundledSetting.cs) | Settings | The tabs of the settings window, by feature, in this order: the game, its sound, the display with the upscaler, the graphics, the controls, and last ReDefinition's own dealings with menus, mods and the toolbar. |
| [`SettingControl`](src-Settings-BundledSetting.cs) | Settings | The control the window draws a setting's row with. |
| [`SettingKind`](src-Settings-BundledSetting.cs) | Settings | What a setting is to the profiles (docs/player/graphics-profiles.md): a profile sets quality only -- never the look an author or a visual pack chose, nor interface, debug, physics or antialiasing switches. |
| [`SettingRegistration`](src-Settings-ModRegistration.cs) | Settings | One setting of a registered mod, as its SETTING node gives it, or its KEY node for a binding. |
| [`Settings`](src-DxgiProxy-Raytracing-RaytracingOmmBake.h) | DxgiProxy/Raytracing | How the baker is asked: the finest level (at most 8), and the most micro-triangles it may make in all, past which the levels are lowered. |
| [`Settings`](src-DxgiProxy-Upscalers-DlssRayReconstruction.h) | DxgiProxy/Upscalers | What a feature was made, or failed to be made, for. |
| [`SettingsEdit`](src-Settings-SettingsEdit.cs) | Settings | What the settings window edits (docs/development/architecture.md). |
| [`SettingsSaving`](src-Settings-BundledSetting.cs) | Settings | How a mod keeps a value set in ReDefinition's window. |
| [`SettingsWindow`](src-Window-SettingsWindow-SettingsWindow.Ampere.cs) | Window |  |
| [`SettingsWindow`](src-Window-SettingsWindow-SettingsWindow.Apply.cs) | Window | Apply and Accept as one ordered pipeline (Apply), Cancel, and what waits for either: the window's rows against what the game and the mods hold. |
| [`SettingsWindow`](src-Window-SettingsWindow-SettingsWindow.Axes.cs) | Window | The Axes tab: KSP's joystick and gamepad axes (KspAxes), each with its primary and its secondary binding. |
| [`SettingsWindow`](src-Window-SettingsWindow-SettingsWindow.BundledRows.cs) | Window | A bundled mod's row: its control over the edit model, by the kind of setting, and a choice row's list, which a value from outside it joins. |
| [`SettingsWindow`](src-Window-SettingsWindow-SettingsWindow.Folds.cs) | Window | Groups that open and fold, for the long tabs -- Gameplay, Axes, Devices -- as the Keys tab's sections do: a header button with the group's name, and the rows shown only while it is open. |
| [`SettingsWindow`](src-Window-SettingsWindow-SettingsWindow.Interface.cs) | Window | The Mods / Toolbar tab: Replace original settings, the bundling switch, the toolbar buttons, Restore, and what the window cannot show. |
| [`SettingsWindow`](src-Window-SettingsWindow-SettingsWindow.Keys.cs) | Window | The Keys tab: every binding a player has -- ReDefinition's own, the bundled mods' and KSP's -- with a search field above them, since KSP alone brings about 119. |
| [`SettingsWindow`](src-Window-SettingsWindow-SettingsWindow.Layout.cs) | Window | KSP's keyboard layout, above the Keys tab's bindings as in KSP's input screen, and as that screen offers it (SettingsLayoutConfig, SettingsKeyboardLayoutOs, SettingsKeyboardLayoutInput, decompiled). |
| [`SettingsWindow`](src-Window-SettingsWindow-SettingsWindow.Navigation.cs) | Window | How the settings window is found through. |
| [`SettingsWindow`](src-Window-SettingsWindow-SettingsWindow.Probe.cs) | Window | For the scene probe's window steps (Probe.WindowProbe): a row set as the player's click sets it, and Accept as its button runs it. |
| [`SettingsWindow`](src-Window-SettingsWindow-SettingsWindow.Profiles.cs) | Window | The Graphics tab: the profiles Low to Max, their status line, and Reset, which fills every row with its default and chooses High over it. |
| [`SettingsWindow`](src-Window-SettingsWindow-SettingsWindow.Waiting.cs) | Window | Changes that do not take effect at once, said between Reset and Apply in yellow: rows changed and not applied yet, and rows applied that wait for the next scene or a restart -- the bundled mods' and ReDefinition's own. |
| [`SettingsWindow`](src-Window-SettingsWindow-SettingsWindow.cs) | Window | One window for the settings -- KSP's own, ReDefinition's and those of the mods bundled here -- sorted by feature, as KSP's own settings screen sorts, with the mod a setting comes from named beside it. |
| [`SettingValues`](src-Settings-SettingValues.cs) | Settings | Values as text, the way the window, the store and bundled.cfg hold them: a member's value turned into the invariant text a ConfigNode holds and back, and two texts compared. |
| [`ShaderBundle`](src-Upscaler-Rig-ShaderBundle.cs) | Upscaler | Loads the precompiled compute shaders from the AssetBundle. |
| [`ShaderInventory`](src-Probe-ShaderInventory.cs) | Probe | With -redefinitionShaderInventory, six seconds into each scene, the probe writes every renderer's materials grouped by shader. |
| [`Shared`](src-DxgiProxy-Managed-D3d12Compute.h) | DxgiProxy/Managed | The shared copy of one of Unity's textures, by its ID3D11Resource. |
| [`Shared`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | A copy of one of Unity's textures that both devices see (SharedForLocked). |
| [`SharedFrame`](src-Api-Internal-SharedFrame.cs) | Api | The frame's state every mod may read and add to (ReDefinition.Api), set once per frame before its first scene camera culls. |
| [`SharedTexture`](src-DxgiProxy-FrameGeneration-FrameGeneration.h) | DxgiProxy/FrameGeneration | One texture both APIs can see: created on D3D11, opened on D3D12 through an NT handle. |
| [`ShiftReceiver`](src-Api-Internal-SharedFrame.cs) | Api | The handler KSP's GameEvents gets: an instance method. |
| [`ShotVariant`](src-Probe-ShotVariant.cs) | Probe | -redefinitionProbeShotVariant &lt;name&gt;: the probe's flight with one thing changed, from 5 s into it. |
| [`Shown`](src-Window-SettingsWindow-SettingsWindow.Keys.cs) | Window | A row's text as last read, and the version of the bindings it was read at. |
| [`SimEngine`](src-Engineer-Planner-StageSim.cs) | Engineer | One engine mode. |
| [`SimFlow`](src-Engineer-Planner-StageSim.cs) | Engineer | How a resource flows to what burns it (PartResourceDefinition.resourceFlowMode, or a propellant's own): from its own part, from the parts reachable through crossfeed, or from any part. |
| [`SimPart`](src-Engineer-Planner-StageSim.cs) | Engineer | One part as the planner's simulation takes it, by its index in the vessel's part list. |
| [`SimPropellant`](src-Engineer-Planner-StageSim.cs) | Engineer | One propellant an engine mode burns. |
| [`Site`](src-Raytracing-Ksp-RtKspSources.cs) | Raytracing | A city's (or an editor hall's) mesh filters with their renderers, found when its hierarchy last changed, and the sphere they lie in, relative to its root. |
| [`SizeQuery`](src-Proxy-DlssBridge.cs) | Proxy | Field order and types as DlssSizeQuery in Dlss.h. |
| [`Sizer`](src-Engineer-Planner-PlannerWidgets.cs) | Engineer | Elements whose width is set after they are created: the room after each step's bar, so that the figures beside the bars stand in one column. |
| [`SkinnedMotionVectors`](src-Upscaler-MotionVectors-SkinnedMotionVectors.cs) | Upscaler | Motion vectors for skinned geometry: kerbals, and planted flags, whose part plays its deploy animation (FlagSite) on a skinned mesh, as the editor's background flag has one (EditorBackgroundFlag; both decompiled). |
| [`SleepModeParams`](src-DxgiProxy-Latency-LowLatency.cpp) | DxgiProxy/Latency | Reflex's mode, for NvAPI\_D3D\_SetSleepMode. |
| [`Slot`](src-DxgiProxy-Managed-D3d12Compute.h) | DxgiProxy/Managed | One list in flight per slot, used in turn. |
| [`Slot`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | One of the kSlots frames in flight: what its command list records into and reads, reused once the GPU is past it (WaitForSlotLocked). |
| [`SmaaState`](src-Upscaler-Compatibility-HostStack.Smaa.cs) | Upscaler | Switching the component off is not enough. |
| [`Source`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | The texture coordinates of the meshes a cut-out instance may use, by their id. |
| [`SpaceCentreButtons`](src-Hud-SpaceCentreButtons.cs) | Hud | Buttons over the space centre's other buildings while the vessel stands on its launch site and has not moved yet (Vessel.Situations.PRELAUNCH), beside the assembly building's (AssemblyReturn). |
| [`SpaceCentreEntry`](src-Hud-SpaceCentreButtons.cs) | Hud | After a button over a building of the space centre: in the space centre, the building opened as a click on it there opens it. |
| [`SpaceCentreScaling`](src-Scaling-SpaceCentreScaling.cs) | Scaling | The R&D screen. |
| [`Span`](src-Vendor-AmpereOptions.cs) | Vendor | A line of the text: where it starts and where the next one does. |
| [`StageBudget`](src-Engineer-Planner-StageBudget.cs) | Engineer | Which of the vessel's stages pays for which step of the route (src/Engineer/README.md). |
| [`StageDetailsSetup`](src-Hud-StageInfoColumns.cs) | Hud | Once, as the game starts: the delta-v tools' hooks installed, and KSP's delta-v line taken out once it exists. |
| [`StageDump`](src-Upscaler-Rig-StageDump.cs) | Upscaler | The diagnostics window's screen recording also writes the frame's stages, for following a fault through the pipeline away from the game. |
| [`StageGroupFields`](src-Hud-StageGroupFields.cs) | Hud | KSP's private fields of a stage in the staging list (StageGroup), read and written without a FieldInfo's boxing: several are read for every stage in every frame. |
| [`StageInfoColumns`](src-Hud-StageInfoColumns.cs) | Hud | The stage details in columns, as the comment on StageInfoColumnsEditor has them, in the editors and in flight. |
| [`StageInfoColumnsEditor`](src-Hud-StageInfoColumns.cs) | Hud | The stage details of KSP's staging stack in two columns once more than four are chosen in the delta-v tools, so that each stage grows wider rather than taller (docs/player/stage-details.md). |
| [`StageInfoColumnsFlight`](src-Hud-StageInfoColumns.cs) | Hud | The same columns in flight. |
| [`StagePlan`](src-Engineer-Planner-StageBudget.cs) | Engineer | The player's choices for the stages of one leg, by stage number: kept for a later leg, or dropped once the leg is over. |
| [`StageRow`](src-Engineer-StageTable.cs) | Engineer | One stage of the vessel in the editor, as the planner takes it: what KSP's own delta-v simulation gives for it (VesselDeltaV) and what is worked out beside it. |
| [`StageSim`](src-Engineer-Planner-StageSim.cs) | Engineer | The vessel's stages worked out as KSP's delta-v simulation does (src/Engineer/README.md), with one difference: engines that breathe air do not burn in the stages. |
| [`StageTable`](src-Engineer-StageTable.cs) | Engineer | The rocket equation and the propellant thrusters can burn, as the planner works with them. |
| [`StageUse`](src-Engineer-Planner-StageBudget.cs) | Engineer | One stage's part in one step. |
| [`StagingProbe`](src-Probe-StagingProbe.cs) | Probe | -redefinitionProbeLaunch &lt;craft&gt; makes the probe save's flight a new launch of that craft from the VAB's ships (Ships/VAB/&lt;craft&gt;.craft), its first seat crewed, in place of the vessel on the pad. |
| [`Stamps`](src-DxgiProxy-Latency-LowLatency.h) | DxgiProxy/Latency | A game frame's times on the CPU, in performance counter ticks: its start on the main thread, its simulation's end, the render thread's first call, the Present's start and end. |
| [`State`](src-DxgiProxy-Raytracing-RaytracingOmmBake.h) | DxgiProxy/Raytracing | A micro-triangle's state, as the OMM stores it in two bits (4-state) or one (2-state): D3D12\_RAYTRACING\_OPACITY\_MICROMAP\_STATE. |
| [`State`](src-Engineer-Planner-StageSim.cs) | Engineer | What each part holds as the simulation goes on, and how resources flow to the engines. |
| [`State`](src-Scaling-ModWindowScale.cs) | Scaling | What the prefix hands the postfix: whether it set a matrix, and the one before. |
| [`Station`](src-Probe-SceneProbe.cs) | Probe | A stage of the scene camera's rendering a capture crops. |
| [`Step`](src-Settings-SettingsEdit.cs) | Settings | One step of Apply: the setting, what is done with it, and the row's value. |
| [`StepInterpolator`](src-Upscaler-FrameGeneration-StepInterpolator.cs) | Upscaler | The arithmetic of RenderInterpolation, apart from KSP so the tests can run it. |
| [`StepKind`](src-Settings-SettingsEdit.cs) | Settings | What Apply does with a row. |
| [`StepRole`](src-Engineer-Planner-RouteSteps.cs) | Engineer | The steps on the way from one destination to the next, each to a place of its own. |
| [`StepStage`](src-Engineer-Planner-StageBudget.cs) | Engineer | A stage of what flies a step, with propellant as the step starts. |
| [`StopKind`](src-Engineer-Planner-RoutePlanner.cs) | Engineer | Entry and Transfer are no destinations the player picks. |
| [`Streamline`](src-DxgiProxy-FrameGeneration-Streamline.h) | DxgiProxy/FrameGeneration | NVIDIA's DLSS Frame Generation, through Streamline -- NVIDIA's DLLs next to KSP\_x64.exe (or in streamlineDirectory), which the player downloads from NVIDIA's release (NvidiaDownloader). |
| [`StreamlineCamera`](src-Proxy-StreamlineCamera.cs) | Proxy | The camera matrices DLSS frame generation takes from the frame packet (FrameGeneration.h, FramePacket), in the form Streamline's common constants want them: "All matrices are row major ... |
| [`StreamlinePresent`](src-DxgiProxy-FrameGeneration-FrameGeneration.h) | DxgiProxy/FrameGeneration | What DLSS-G said after a Present (ReadStreamlineStateLocked). |
| [`StringBuilderText`](src-Window-SettingsWindow-SettingsWindow.cs) | Window | Texts joined for the search. |
| [`Subscriptions`](src-Dashboard-DashboardServer.cs) | Dashboard | One client's state (WebSocketServer.Client.State): what it reads, how often, and what it was sent. |
| [`SurfaceData`](src-DxgiProxy-Raytracing-Shaders-RtCommon.hlsli) | DxgiProxy/Raytracing | What a pixel's surface is, for the passes. |
| [`SwapChainOptions`](src-DxgiProxy-FrameGeneration-XessFg.h) | DxgiProxy/FrameGeneration | What the swapchain is made with: the depth's direction, the generated frames asked for (xessFgFrames), the UI mode (xessFgUiMode), and whether the GPU is Intel's, where more than one may be generated. |
| [`SwapChainProxy`](src-DxgiProxy-SwapChain-SwapChainProxy.h) | DxgiProxy/SwapChain | Stands in for the swapchain Unity asked for. |
| [`TaaBackup`](src-Upscaler-Compatibility-HostStack.cs) | Upscaler | The state found is remembered, so a restore puts back that state rather than defaults. |
| [`TabScrollList`](src-Ui-TabScrollList.cs) | Ui | The settings window's scroll list, which every tab's page shares. |
| [`Taken`](src-Window-Controls-AxisCapture.cs) | Window | The axis taken, as KSP's binding holds it. |
| [`Tally`](src-Upscaler-MotionVectors-MotionVectorAudit.cs) | Upscaler | The vessel's or the ground's results over one report window. |
| [`Target`](src-Probe-ModCost.cs) | Probe | One thing switched off and on: a mod, or a setting of KSP's. |
| [`TechniqueAvailability`](src-Modules-TechniqueAvailability.cs) | Modules | Which techniques of the upscaler row and the frame generation row the card and the proxy can run, and which of those still wait for files. |
| [`TechniqueFiles`](src-Vendor-TechniqueFiles.cs) | Vendor | What choosing a technique whose files are missing does. |
| [`Telemetry`](src-Dashboard-Telemetry.cs) | Dashboard | &lt;summary&gt; The keys a dashboard can read and the commands it can run. |
| [`TextureKind`](src-Raytracing-RtMaterial.cs) | Raytracing | Where a shader keeps its main texture, as MainTexture tells them apart: none, \_MainTex, \_MainTexLow alone, or all three bands. |
| [`TexturePixels`](src-Core-TexturePixels.cs) | Core | Pixels of textures that need not be readable, read back through a render texture. |
| [`TextureRead`](src-Raytracing-RtScene.cs) | Raytracing | A material's small texture on its way back from the GPU (AsyncGPUReadback), with the render texture it was drawn into; kept and used again. |
| [`ThreadClock`](src-DxgiProxy-Latency-LoadMonitor.cpp) | DxgiProxy/Latency | One thread's share of a core since its last sample; -1 on the first sample of a handle, or when it could not be read. |
| [`ThrustStep`](src-Engineer-Planner-PlannerView.Thrust.cs) | Engineer | A step as the thrust section shows it, worked out with the budget. |
| [`TimeWarpBar`](src-Hud-TimeWarpBar.cs) | Hud | The copy of the MET button at the end of the warp row (TimeWarpButton). |
| [`TimeWarpBarFlight`](src-Hud-TimeWarpBar.cs) | Hud | Better Time Warp's button in the flight's time panel. |
| [`TimeWarpBarSpaceCentre`](src-Hud-TimeWarpBar.cs) | Hud | Better Time Warp's button in the space centre's time panel. |
| [`TimeWarpButton`](src-Hud-TimeWarpButton.cs) | Hud | Better Time Warp Continued's drop-down button as part of KSP's time panel. |
| [`Tint`](src-Engineer-Planner-PlannerWidgets.cs) | Engineer | A background behind an element's rows, from `left` to `right`, once it is created: an image under its children that takes no part in the layout. |
| [`TintImage`](src-Engineer-Planner-PlannerWidgets.cs) | Engineer | The image Tint.Behind made, once the element is created. |
| [`ToolbarButton`](src-Window-ToolbarButton.cs) | Window | Button in KSP's own toolbar. |
| [`ToolbarHides`](src-Window-ToolbarHides.cs) | Window | Toolbar buttons ReDefinition hides for good, whatever the bundling, where its settings window holds what the button did (ToolbarTakeover.KeepOwn). |
| [`ToolbarTakeover`](src-Window-ToolbarTakeover.cs) | Window | Hides the toolbar buttons of the mods whose settings are bundled here, for the run, and brings them back when the bundling is switched off. |
| [`TooltipText`](src-Ui-TooltipText.cs) | Ui | KSP's tooltip draws its text as one line across the screen: a text breaks its own lines. |
| [`Track`](src-Upscaler-FrameGeneration-RenderInterpolation.cs) | Upscaler | One vessel's way between its steps, against a reference that follows it. |
| [`TrackingStationScaling`](src-Scaling-ScalingAddon.cs) | Scaling | In the tracking station: CommNet's lines. |
| [`TriangleClusterArgs`](src-DxgiProxy-Raytracing-RaytracingMegaGeometry.h) | DxgiProxy/Raytracing | NVAPI\_D3D12\_RAYTRACING\_ACCELERATION\_STRUCTURE\_MULTI\_INDIRECT\_TRIANGLE\_CLUSTER\_ARGS |
| [`TrianglesDesc`](src-DxgiProxy-Raytracing-RaytracingMegaGeometry.h) | DxgiProxy/Raytracing | A build of CLAS from triangles: the bounds the driver sizes the operation by. |
| [`TriangleUv`](src-DxgiProxy-Raytracing-RaytracingOmmBake.h) | DxgiProxy/Raytracing | One triangle's texture coordinates: u, v of its three vertices. |
| [`TufxBackup`](src-Upscaler-Compatibility-HostStack.cs) | Upscaler | A TUFX profile's antialiasing modes before Apply set them to None. |
| [`TufxBehaviour`](src-Settings-Behaviours-TufxBehaviour.cs) | Settings | TUFX applies a post-processing profile per scene, at every scene load and change of camera mode. |
| [`TufxPostProcessing`](src-Upscaler-Compatibility-TufxPostProcessing.cs) | Upscaler | TUFX's post-processing, split around the upscaler. |
| [`Turn`](src-Dashboard-FlyByWire.cs) | Dashboard | What the turn keeps from frame to frame: the vessel's axes and its turning speed worked out from them, the axis the nose turns about, the roll error, the integral parts. |
| [`Turning`](src-Engineer-Planner-Turning.cs) | Engineer | How fast what flies a step can turn (docs/player/planner.md) is the time to turn it by 90 degrees about its pitch or yaw axis, whichever is slower. |
| [`TypeLookup`](src-Core-TypeLookup.cs) | Core | Another mod's type by its full name, from whatever assemblies are loaded. |
| [`UiHygiene`](src-Ui-UiHygiene.cs) | Ui | What every control ReDefinition makes itself has to get right, in one place. |
| [`UiScaling`](src-Scaling-UiScaling.cs) | Scaling | The scale for what KSP draws at a fixed number of pixels, whatever its UI scale (src/Scaling/README.md), and the mods that scale the same things, whose scaling OtherScalers turns off. |
| [`UnityMotionRepair`](src-Upscaler-MotionVectors-UnityMotionRepair.cs) | Upscaler | Unity's motion vectors of the flight camera, repaired where Unity has not written them. |
| [`UnityMouseEvents`](src-Ui-UnityMouseEvents.cs) | Ui | Unity's mouse events (OnMouseDown, OnMouseEnter and the rest, sent to the collider under the cursor) skip every camera that renders into a texture. |
| [`UpscalerBackend`](src-Proxy-NativeUpscalerLink.cs) | Proxy | The technique that upscales, in the order the settings row steps through them (Next). |
| [`UpscalerBackends`](src-Proxy-NativeUpscalerLink.cs) | Proxy | What the settings and the rig ask of an UpscalerBackend. |
| [`UpscalerCameras`](src-Upscaler-Rig-UpscalerCameras.cs) | Upscaler | The rig's cameras: the 3D stack redirected into the render-size texture (CameraRedirect), and the presenter camera behind it that writes the result into the frame buffer before the UI cameras draw on top (UpscalerPresenter). |
| [`UpscalerInputs`](src-Upscaler-Rig-UpscalerInputs.cs) | Upscaler | What the upscalers and frame generation take beside the colour, prepared on the scene camera. |
| [`UpscalerMasks`](src-Upscaler-Rig-UpscalerMasks.cs) | Upscaler | The two masks FSR takes beside colour, depth and motion vectors (docs/development/flow-frame.md, "The masks for FSR 3"). |
| [`UpscalerOverlay`](src-Upscaler-Rig-UpscalerOverlay.cs) | Upscaler | On the rig's overlay camera: the handlers other mods registered for overlays fill its buffer as it culls (UpscalerRig.FillOverlay). |
| [`UpscalerPresenter`](src-Upscaler-Rig-UpscalerPresenter.cs) | Upscaler | Writes the finished image into the frame buffer, from a camera of its own. |
| [`UpscalerRig`](src-Upscaler-Rig-UpscalerRig.CameraMotion.cs) | Upscaler | The rig's part for the camera: the instrument for camera motion and the floating origin, and the Debug switch for fast turns. |
| [`UpscalerRig`](src-Upscaler-Rig-UpscalerRig.Diagnostics.cs) | Upscaler | The rig's part for "Write diagnostics to log": what the cameras, the inputs, the masks and the proxy's textures hold, read back where numbers are needed. |
| [`UpscalerRig`](src-Upscaler-Rig-UpscalerRig.Hooks.cs) | Upscaler | The rig's part for the hooks other mods register (ReDefinition.Api.Hooks, SharedFrame): motion vectors into the capture, the upscaled image, and an overlay after the scene. |
| [`UpscalerRig`](src-Upscaler-Rig-UpscalerRig.HudLess.cs) | Upscaler | The rig's part for frame generation's HUD-less copy: the backbuffer taken after the last camera that draws the scene, before the UI. |
| [`UpscalerRig`](src-Upscaler-Rig-UpscalerRig.Native.cs) | Upscaler | The rig's part for the upscalers that run in the dxgi.dll proxy, DLSS, AMD's DLL and XeSS: the textures handed to it, the packets, and what its state means. |
| [`UpscalerRig`](src-Upscaler-Rig-UpscalerRig.Preview.cs) | Upscaler | The rig's part for the preview of what the upscaler receives, in the diagnostics window. |
| [`UpscalerRig`](src-Upscaler-Rig-UpscalerRig.Reconstruction.cs) | Upscaler | DLSS Ray Reconstruction in DLSS Super Resolution's place while the scene camera is raytraced (docs/development/flow-raytracing.md). |
| [`UpscalerRig`](src-Upscaler-Rig-UpscalerRig.cs) | Upscaler | The upscaler on one scene. |
| [`UpscalerTextures`](src-Upscaler-Rig-UpscalerTextures.cs) | Upscaler | The rig's textures. |
| [`UsageCount`](src-DxgiProxy-Raytracing-RaytracingOmm.h) | DxgiProxy/Raytracing | How many micromaps of one subdivision level and format an array holds, or a geometry's triangles use. |
| [`Use`](src-Vendor-IntelFiles.cs) | Vendor | What a file is fetched for. |
| [`Use`](src-Vendor-NvidiaFiles.cs) | Vendor | What a file is fetched for. |
| [`ValueBlock`](src-Settings-ModRegistration.cs) | Settings | Values of settings for one build (none: every build): a DEFAULTS, PROFILE or ALL\_PROFILES block, taken by ModDefaults.Fitting. |
| [`VendorProbe`](src-Probe-VendorProbe.cs) | Probe | The vendors' own checks of the inputs, driven by the scene probe (-redefinitionProbeVendor): their debug visualizations answer hotkeys, and draw into the frames that go to the screen, which the proxy's desktop recording takes. |
| [`Version`](src-DxgiProxy-FrameGeneration-XessFg.h) | DxgiProxy/FrameGeneration | The DLL's version, as xefgSwapChainGetVersion reports it. |
| [`VertexAttributes`](src-DxgiProxy-Raytracing-Shaders-RtCommon.hlsli) | DxgiProxy/Raytracing | A vertex's attributes as SetMesh lays them out, six floats (Raytracing.h, PendingMesh). |
| [`VesselMotionVectors`](src-Upscaler-MotionVectors-VesselMotionVectors.cs) | Upscaler | The active vessel's depth and motion vectors, and those of the vessels it dropped near it, written by the rig and checked on every pixel. |
| [`VesselShadowLayer`](src-Upscaler-FrameGeneration-VesselShadowLayer.cs) | Upscaler | The active vessel's shadow kept out of frame generation's motion. |
| [`VesselShape`](src-Engineer-Planner-VesselShape.cs) | Engineer | The sections of the vessel as parts of it (src/Engineer/README.md). |
| [`VesselSplit`](src-Engineer-Planner-StageBudget.cs) | Engineer | How the vessel's mass and stages fall into groups (StageBudget): group 0 the rest, each other group a section of the vessel (PlannerState.Sections) less the sections inside it. |
| [`View`](src-DxgiProxy-Raytracing-Raytracing.h) | DxgiProxy/Raytracing | A texture a pass reads or writes: a resource and the format to view it in. |
| [`ViewProbe`](src-Probe-ViewProbe.cs) | Probe | -redefinitionProbeViews "pitch,distance,heading;...": the flight camera is put at each pose in turn. |
| [`WaitingChange`](src-Window-SettingsWindow-SettingsWindow.Waiting.cs) | Window | One change that waits: its row's name, whose it is, and when it arrives. |
| [`WaitKind`](src-DxgiProxy-Latency-WaitStats.h) | DxgiProxy/Latency | The waits told apart, each with its own sum; Count is their number. |
| [`WaitTimer`](src-DxgiProxy-Latency-WaitStats.h) | DxgiProxy/Latency | Times the scope it is made in as a wait of its kind. |
| [`Walk`](src-Engineer-Planner-RouteSteps.cs) | Engineer | The rest and the sections as the steps are walked through, one destination after the other. |
| [`WebSocketServer`](src-Dashboard-WebSocketServer.cs) | Dashboard | &lt;summary&gt; A WebSocket server (RFC 6455) for text frames, which also serves the dashboard's own files over plain HTTP so a phone's browser can open it. |
| [`WhenChanged`](src-Core-ForeignAssumption.cs) | Core | What ReDefinition does where an assumption's code has changed. |
| [`Window`](src-Probe-ModCost.cs) | Probe | What one window of Measure seconds came to. |
| [`WindowBackdrop`](src-Ui-WindowBackdrop.cs) | Ui | How the settings window stands against what is behind it. |
| [`WindowLayout`](src-Settings-WindowLayout.cs) | Settings | Where the bundled settings show in the settings window: tabs by what a setting does, each listing the rows of every mod. |
| [`WindowPause`](src-Window-WindowPause.cs) | Window | The pause button at the top of the settings window: while it is on and the window is open, game time stands still. |
| [`WindowProbe`](src-Probe-WindowProbe.cs) | Probe | -redefinitionProbeWindow "step;step;...": the settings window as the player uses it, for shots of what it shows. |
| [`WorldButton`](src-Hud-WorldButton.cs) | Hud | A button standing in the world, on a canvas of its own in world space that the scene's camera draws with the rest (Canvas.renderMode WorldSpace, on the layer of the vessel's parts). |
| [`XellSetup`](src-DxgiProxy-Latency-LowLatency.h) | DxgiProxy/Latency | What a swapchain proxy tells about XeLL. |
| [`XessFg`](src-DxgiProxy-FrameGeneration-XessFg.h) | DxgiProxy/FrameGeneration | Intel's XeSS frame generation (XeSS-FG) and Xe Low Latency (XeLL), from the player's libxess\_fg.dll and libxell.dll next to KSP\_x64.exe or in xessFgDirectory (Config.h), loaded when a swapchain is made. |
| [`XessUpscaler`](src-DxgiProxy-Upscalers-XessUpscaler.h) | DxgiProxy/Upscalers | Intel's XeSS Super Resolution on the proxy's D3D12 device, from the player's libxess.dll (next to KSP\_x64.exe or in xessDirectory, Config.h). |
| [`XessUpscalerBridge`](src-Proxy-XessUpscalerBridge.cs) | Proxy | The managed half of XeSS; the native half is XessUpscaler.h in the dxgi.dll proxy, which runs Intel's libxess.dll on its D3D12 device and copies the result back into Unity's texture (NativeUpscalerLink). |
