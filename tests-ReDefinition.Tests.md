# ReDefinition.Tests

The unit tests: the mod's decisions that need no game, and the tests that hold the parts of the
repository to what they share.

## Start here

| File | Read it for |
|---|---|
| [`tests/ReDefinition.Tests/ReDefinition.Tests.csproj`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReDefinition.Tests.csproj) | The target (.NET Framework 4.8, MSTest) and the KSP assemblies it references |
| [`tests/ReDefinition.Tests/ArchitectureTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ArchitectureTests.cs) | The table of which area of `src` may use which |
| [`tests/ReDefinition.Tests/ProxyContractTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProxyContractTests.cs) | The render events' ids against the proxy's header |
| [`tests/ReDefinition.Tests/RtContractTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtContractTests.cs) | The raytracing constants and packet layouts against the contract |
| [`tests/ReDefinition.Tests/DeveloperDocumentationTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DeveloperDocumentationTests.cs) | The comment check of [`tools/DocLock`](https://github.com/CaptainKeyboard/ReDefinition/tree/main/tools/DocLock) |
| [`tests/ReDefinition.Tests/Fakes.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fakes.cs) | A fake mod and host for the settings store |

## What it does

Run it from the repository, with KSP 1.12.5 and HarmonyKSP installed:

```
dotnet test tests/ReDefinition.Tests
```

- The tests run without the game. KSP's `ConfigNode` and Unity's types come from the game's
  assemblies, which the build copies beside the tests. Types of the test assembly take the place
  of mods ([`tests/ReDefinition.Tests/RegistrationTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs)).
- The tests cover the settings store, `bundled.cfg`, the settings window's edit model, the
  registrations, the modules, the key bindings and the diagnostics window's options. Each is
  tested as data, with stand-in mods.
- The upscaler, frame generation and the proxy's files are tested without a GPU. They check
  which techniques a card allows and the choices of the rows. They also check NVIDIA's and Intel's
  file lists on archives made here, and Streamline's camera matrices.
- The dashboard's pages and the flight and editor readings are tested as data. The planner's
  route and the stage budget are checked against figures worked out by hand and the stock crafts.
- [`tests/ReDefinition.Tests/ForeignAssumptionTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs) and
  [`tests/ReDefinition.Tests/ScalingHookTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ScalingHookTests.cs) check the mod's reliance on other code: the
  fingerprints of another mod's methods, and Harmony's targets in KSP's own assembly.

## The tests that hold the parts together

| Test | Holds | Fails when |
|---|---|---|
| `ArchitectureTests` | The usings between areas of `src` against a table | A using is not in the table, or a table entry is no longer needed |
| `ProxyContractTests` | `ProxyEvents` against [`src/DxgiProxy/Managed/ProxyContract.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h) | An event differs in value, is missing on either side, or shares an id |
| `RtContractTests` | `RtNative` against [`src/DxgiProxy/Raytracing/Shaders/RtContract.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h) | A constant, a packet offset or a record size differs |
| `FramePacketLayoutTests` | The mod's frame packet against the sizes `FrameGeneration.h` asserts | A size or offset moved |
| `DlssPacketLayoutTests` | The mod's DLSS packet and size query against the sizes `Dlss.h` asserts | A size or offset moved |
| `Fsr3ConstantsLayoutTests` | FSR 3's constants struct against the shaders' | The sizes differ, which shifts the constants without an error |
| `SharedFoundationTests` | The mod's Direct3D 12 packets against the proxy's | A size or offset differs |
| `ShippedRegistrationTests` | The registrations in [`GameData/ReDefinition/Mods`](https://github.com/CaptainKeyboard/ReDefinition/tree/main/GameData/ReDefinition/Mods) | One reads with a problem |
| `RaytracingPlayerStubTests` | The test player's stub against the rig | The stub's sharpness ceiling differs |
| `DeveloperDocumentationTests` | Every element documented, none dirty | `tools/DocLock check` exits 1 |

## Rules of the area

- [`tests/ReDefinition.Tests/ArchitectureTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ArchitectureTests.cs) fails both ways. The table only grows or shrinks
  by a decision made in that file. [`src/DxgiProxy`](https://github.com/CaptainKeyboard/ReDefinition/tree/main/src/DxgiProxy) is not part of it.
- The contract tests find the header by walking up from the working folder, so they run inside the
  repository. Change both sides of a contract in one commit.
- `DeveloperDocumentationTests` runs [`tools/DocLock`](https://github.com/CaptainKeyboard/ReDefinition/tree/main/tools/DocLock) with its `check` command through `dotnet run`.
  It puts the output in the failure message and needs `dotnet` on the path.
- [`tests/ReDefinition.Tests/StockCrafts.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StockCrafts.cs) is generated by [`tools/craft_stages.py`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/craft_stages.py). Do not edit
  it.
- [The four channels to native code](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-native-channels.md) says which
  of these tests catches which disagreement between the mod and the proxy.
- Building the tests builds the mod, and the mod's build deploys into the game
  ([Building and testing](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/building-and-testing.md)). Use
  `-p:DeployToGameData=false` to leave the game alone.

921 elements in 66 files, 100.0 % documented.

| File | What it is |
|---|---|
| [AmpereOptionsTests.cs](tests-ReDefinition.Tests-AmpereOptionsTests.cs) | The choices of dlssg\_for\_sm86's dlssg\_sm86.ini as the settings window reads and writes them (AmpereOptions): a file laid out like the package's, with its comments. |
| [AmperePackageTests.cs](tests-ReDefinition.Tests-AmperePackageTests.cs) | dlssg\_for\_sm86's release zip as the install finds and takes it apart (AmperePackage): a zip made here the way the project's release is laid out. |
| [ArchitectureTests.cs](tests-ReDefinition.Tests-ArchitectureTests.cs) | The layering of src/: which area may use which other, as the usings between areas say. |
| [AutoAltimeterTests.cs](tests-ReDefinition.Tests-AutoAltimeterTests.cs) | The altimeter's rule (AutoAltimeter.Rule): the ground below 5 km and on it, the sea above 6 km, and between them what it was. |
| [AutoSettingsTests.cs](tests-ReDefinition.Tests-AutoSettingsTests.cs) | What Auto resolves to (AutoSettings): the technique by the card, the mode by the screen and the height the profile aims for, Ray Reconstruction by the card. |
| [BindingMembersTests.cs](tests-ReDefinition.Tests-BindingMembersTests.cs) | How many modifiers a binding offers follows the members that hold them, and a write never gives a member what it cannot hold. |
| [BundledFileTests.cs](tests-ReDefinition.Tests-BundledFileTests.cs) | bundled.cfg (BundledFile), written and read with KSP's ConfigNode in a folder of the test's own. |
| [BundledStoreTests.cs](tests-ReDefinition.Tests-BundledStoreTests.cs) | What reaches the mods, and when (BundledStore): each test one decision the store makes, with mods and a game that are stand-ins. |
| [CloudLightBlendTests.cs](tests-ReDefinition.Tests-CloudLightBlendTests.cs) | The clouds' one light from the sun and a moon as the sun sets (CloudLightBlend). |
| [CommandLineTests.cs](tests-ReDefinition.Tests-CommandLineTests.cs) | The command line reader (src/Core/CommandLine.cs): a switch the test host was not started with is not found. |
| [DashboardTests.cs](tests-ReDefinition.Tests-DashboardTests.cs) | The dashboard's parts free of the game: its settings and rows, the JSON it speaks and the QR code a phone opens it with. |
| [DebugOptionsTests.cs](tests-ReDefinition.Tests-DebugOptionsTests.cs) | The diagnostics window's options as data (DebugOption, DebugOptionSet, DebugPins): what the search and the "Changed" filter let through, what the reset puts back, which rows are greyed out, and the pinned ids and frame times the strip keeps. |
| [DeveloperDocumentationTests.cs](tests-ReDefinition.Tests-DeveloperDocumentationTests.cs) | The developer documentation, which lives in the code (tools/DocLock), checked: every element documented, none dirty, every element in the lock, and no comment naming a file, switch or member that does not exist. |
| [DiagnosticsWindowTests.cs](tests-ReDefinition.Tests-DiagnosticsWindowTests.cs) | The diagnostics window's decisions that need no game. |
| [DialogRegistrationTests.cs](tests-ReDefinition.Tests-DialogRegistrationTests.cs) | DIALOG blocks: read, checked against the mod's members, and placed as rows without being settings. |
| [DlssModelTests.cs](tests-ReDefinition.Tests-DlssModelTests.cs) | The DLSS model setting (DlssModel): which preset each model asks NVIDIA for, its default, its row, and what the bundled profiles choose. |
| [DlssPacketLayoutTests.cs](tests-ReDefinition.Tests-DlssPacketLayoutTests.cs) | DLSS's packet and size query as the proxy lays them out (Dlss.h, DlssPacket and DlssSizeQuery, whose static\_asserts name the same sizes): a mismatch stops DLSS in the game, and is cheaper found here. |
| [EditorTelemetryTests.cs](tests-ReDefinition.Tests-EditorTelemetryTests.cs) | The dashboard's VAB and SPH page as the mod gives it: its keys and commands known in every scene. |
| [EngineDryTests.cs](tests-ReDefinition.Tests-EngineDryTests.cs) | Where the dashboard's resource tapes mark engines running dry (FuelTelemetry.Marks): the planner's own simulation run on the vessel as it flies. |
| [EngineerTests.cs](tests-ReDefinition.Tests-EngineerTests.cs) | The planner's numbers: how they are written (EngineerFormat) and the rocket equation (StageTable). |
| [EveCloudMotionTests.cs](tests-ReDefinition.Tests-EveCloudMotionTests.cs) | The jitter handed to EVE's clouds (EveCloudMotion): what it does to EVE's motion vectors, which CloudMotionVectors takes out again. |
| [Fakes.cs](tests-ReDefinition.Tests-Fakes.cs) | A mod as the store sees one: its settings held in a dictionary, read and written as the mod's own fields would be, and a save routine that counts. |
| [FlyByWireTests.cs](tests-ReDefinition.Tests-FlyByWireTests.cs) | The dashboard's turn to a target attitude (FlyByWire.Inputs), flown on a rigid body whose input on each axis changes its turning speed about that axis by the vessel's alpha. |
| [ForeignAssumptionTests.cs](tests-ReDefinition.Tests-ForeignAssumptionTests.cs) | What ForeignAssumption makes of another mod's code (ForeignAssumptions' catalogue): the states, and what holds under each policy. |
| [FrameGenerationChoiceTests.cs](tests-ReDefinition.Tests-FrameGenerationChoiceTests.cs) | The frame generation row's choices and which of them the technique that runs allows (FrameGenerationChoice, from the proxy's KspFgLimits). |
| [FrameGenerationTechniqueTests.cs](tests-ReDefinition.Tests-FrameGenerationTechniqueTests.cs) | The frame generation row's text for what the proxy's swapchain presents with (FrameGenerationBridge.TechniqueLabel, from KspFgTechnique): 1 FSR, 2 DLSS, 3 XeSS, with the frames shown per rendered frame while DLSS or XeSS generates. |
| [FramePacketLayoutTests.cs](tests-ReDefinition.Tests-FramePacketLayoutTests.cs) | The frame packet as the proxy lays it out (FrameGeneration.h, FramePacket, whose static\_asserts name the same sizes): a mismatch turns frame generation off in the game, and is cheaper found here. |
| [Fsr3ConstantsLayoutTests.cs](tests-ReDefinition.Tests-Fsr3ConstantsLayoutTests.cs) | FSR 3's constants go to the shaders as one element of a StructuredBuffer (tools/port\_fsr3\_shaders.py), so the C# struct and the shaders' struct KspCb\_cbFSR3Upscaler must have the same size. |
| [GaugeReadingTests.cs](tests-ReDefinition.Tests-GaugeReadingTests.cs) | The round gauge's figures (GaugeReadings): the arc has to show what the digits show, on a scale that stays as it is. |
| [GpuClassTests.cs](tests-ReDefinition.Tests-GpuClassTests.cs) | The class a graphics card falls in (GpuClasses.Of), which a profile's values are chosen by. |
| [IntelFilesTests.cs](tests-ReDefinition.Tests-IntelFilesTests.cs) | Intel's DLLs as the download finds, checks and places them (IntelFiles), without the network. |
| [KeyBindingTests.cs](tests-ReDefinition.Tests-KeyBindingTests.cs) | The Controls tab's decisions without the game: what a KEY block in a registration means, which rows share a combination, and what KSP's field names are called in the window. |
| [KeyCombinationTests.cs](tests-ReDefinition.Tests-KeyCombinationTests.cs) | The key binding as text: what the registrations, the store and KSP's settings.cfg hold, and what the Controls tab shows. |
| [KscTelemetryTests.cs](tests-ReDefinition.Tests-KscTelemetryTests.cs) | The dashboard's Space Center page as the mod gives it: the buildings by their facility, the vessels it lists, and its keys and commands known in every scene. |
| [KspSettingsTests.cs](tests-ReDefinition.Tests-KspSettingsTests.cs) | What the registration format gained for KSP's whole settings screen: the tabs beyond graphics, a group's heading, a percentage, settings set directly, and a mod whose rows are set directly with the bundling off. |
| [MenuTelemetryTests.cs](tests-ReDefinition.Tests-MenuTelemetryTests.cs) | The dashboard's menu page as the mod gives it: the saves from their folders and summaries, KSP's loading progress, and its keys known in every scene. |
| [NavballSpeedsTests.cs](tests-ReDefinition.Tests-NavballSpeedsTests.cs) | How the navball's speed fields write a speed (NavballSpeeds.Speed). |
| [NotShownTests.cs](tests-ReDefinition.Tests-NotShownTests.cs) | What the settings window is told it cannot show: only a row a build really lacks, and a setting a build saves that no registration names -- never a version on its own. |
| [NvidiaFilesTests.cs](tests-ReDefinition.Tests-NvidiaFilesTests.cs) | NVIDIA's DLLs as the download finds, checks and places them (NvidiaFiles), without the network: an archive made here the way NVIDIA's is laid out. |
| [OurModulesTests.cs](tests-ReDefinition.Tests-OurModulesTests.cs) | ReDefinition's own features as modules (OurModules): what a profile's MODULE node sets, and the rows under General. |
| [OwnSettingsTests.cs](tests-ReDefinition.Tests-OwnSettingsTests.cs) | OwnSettings' table of settings: every public field is in it, so it is saved, compared and, where the add-on reads it live, copied. |
| [PlannerTests.cs](tests-ReDefinition.Tests-PlannerTests.cs) | The planner's route (RoutePlanner) against the stock system's known delta-v figures, and the stage budget (StageBudget). |
| [ProvidedSettingsTests.cs](tests-ReDefinition.Tests-ProvidedSettingsTests.cs) | A mod's own behaviour: `behaviour` naming a type of the mod instead of one of ReDefinition's names. |
| [ProxyContractTests.cs](tests-ReDefinition.Tests-ProxyContractTests.cs) | The render events' ids (src/DxgiProxy/Managed/ProxyContract.h), which the proxy's dispatcher and the harness include: ProxyEvents has each as the header does. |
| [RaytracingPlayerStubTests.cs](tests-ReDefinition.Tests-RaytracingPlayerStubTests.cs) | The raytracing test player compiles the FSR 3 port without the rig and takes the one value the port reads from a stub (tests/RaytracingPlayer/.../UpscalerRigStub.cs). |
| [ReadoutMathTests.cs](tests-ReDefinition.Tests-ReadoutMathTests.cs) | The readouts' sums (ReadoutMath), against cases worked out by hand. |
| [RegistrationTests.cs](tests-ReDefinition.Tests-RegistrationTests.cs) | What registrations build (RegisteredMod, ModRegistry), the defaults they give (ModDefaults) and a profile's MODULE node (ProfileApplier), with types of the tests' own standing in for a mod. |
| [RtContractTests.cs](tests-ReDefinition.Tests-RtContractTests.cs) | The raytracing contract (src/DxgiProxy/Raytracing/Shaders/RtContract.h), which the proxy and its shaders include: RtNative's constants and its packets' layouts as it gives them. |
| [RtFramePacketLayoutTests.cs](tests-ReDefinition.Tests-RtFramePacketLayoutTests.cs) | The raytracing frame packet's copy; its layout is RtContractTests'. |
| [RtReflectorLightTests.cs](tests-ReDefinition.Tests-RtReflectorLightTests.cs) | The light of a body the sun lights (RtReflectorLight): Lambert's sphere, and the raytracing's brightness for it. |
| [ScalingHookTests.cs](tests-ReDefinition.Tests-ScalingHookTests.cs) | The UI scaling's Harmony targets against KSP's own assembly: every method found, and every postfix parameter Harmony binds by name present on it. |
| [SceneMotionTests.cs](tests-ReDefinition.Tests-SceneMotionTests.cs) | The scene camera's move as a clip-space matrix (SceneMotion), against the geometry it has to reproduce. |
| [SettingsEditTests.cs](tests-ReDefinition.Tests-SettingsEditTests.cs) | What the settings window edits (SettingsEdit): rows, where their values came from, the status line, and Apply's steps. |
| [SharedFoundationTests.cs](tests-ReDefinition.Tests-SharedFoundationTests.cs) | The shared foundation for mods (docs/development/flow-mod-interface.md): the history reset's rules, the hooks' guarding, the Direct3D 12 packets as the proxy lays them out, and the wrapper mods copy against the interface. |
| [ShippedRegistrationTests.cs](tests-ReDefinition.Tests-ShippedRegistrationTests.cs) | The registrations ReDefinition ships (GameData/ReDefinition/Mods), read as the game reads them: no problem in any, and the values the compatibility audit checked against the mods' code. |
| [SituationTests.cs](tests-ReDefinition.Tests-SituationTests.cs) | The situation the flight panel and the round gauge follow (FlightProfiles.Classify), with the bounds it keeps once on, and the round gauge's fixed scales. |
| [StepInterpolatorTests.cs](tests-ReDefinition.Tests-StepInterpolatorTests.cs) | RenderInterpolation's arithmetic against Unity's loop as KSP runs it: physics steps of 0.02 s, frames of 1/59 s, a body in steady motion. |
| [StockCraftTests.cs](tests-ReDefinition.Tests-StockCraftTests.cs) | The stock crafts flown through the planner's model as the planner does in the editor (PlannerView.Evaluate). |
| [StockCrafts.cs](tests-ReDefinition.Tests-StockCrafts.cs) |  |
| [StreamlineCameraTests.cs](tests-ReDefinition.Tests-StreamlineCameraTests.cs) | The camera matrices DLSS frame generation gets (StreamlineCamera). |
| [TechniqueAvailabilityTests.cs](tests-ReDefinition.Tests-TechniqueAvailabilityTests.cs) | Which buttons of the upscaler and frame generation rows are greyed out (the card or the proxy rules the technique out) and which wait for files (lit; choosing them opens the download) -- TechniqueAvailability. |
| [TufxPostProcessingTests.cs](tests-ReDefinition.Tests-TufxPostProcessingTests.cs) | Which of TUFX's post-processing effects are drawn after the upscaler (TufxPostProcessing). |
| [TurningTests.cs](tests-ReDefinition.Tests-TurningTests.cs) | How fast a vessel turns (Turning), against cases worked out by hand. |
| [UiScaleDefaultTests.cs](tests-ReDefinition.Tests-UiScaleDefaultTests.cs) | KSP's UI scale default by the screen's height (KspBehaviour.Default). |
| [UpscalerBackendTests.cs](tests-ReDefinition.Tests-UpscalerBackendTests.cs) | The upscaling techniques (UpscalerBackend): their order in the technique row, their names, and how the row reads and writes them. |
| [VesselShadowLayerTests.cs](tests-ReDefinition.Tests-VesselShadowLayerTests.cs) | CasterBounds.Plausible: which renderer bounds may size the light map. |
