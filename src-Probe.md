# Probe

The measurement runs and test scenes that KSP's command line starts. A probe here is a run driven
by a switch, never a Unity light probe.

## Start here

| File | Read it for |
|---|---|
| [`src/Probe/SceneProbe.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs) | `-redefinitionProbe`: the flight that most other probes ride on. |
| [`src/Probe/LightProbe.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs) | The raytracing's light by day and night, with GPU times and shots. |
| [`src/Probe/GpuProfiler.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs) | `-redefinitionGpuProfile`: GPU time by camera, pass and mod. |
| [`src/Probe/PerfMonitor.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs) | `-redefinitionPerfMonitor`: ReDefinition's cost on the main thread. |
| [`src/Probe/ModCost.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs) | `-redefinitionProbeModCost`: what each graphics mod costs, switched off in turn. |
| [`src/Probe/WindowProbe.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/WindowProbe.cs) | `-redefinitionProbeWindow`: the settings window driven for shots. |

## What it does

- `SceneProbe` loads the save `ReDefinitionProbe`, flies the camera on a fixed path and writes the
  scene camera's stages into `ReDefinitionCaptures`.
- `LightProbe`, `ViewProbe`, `ShotVariant`, `ScreenCheck`, `VendorProbe`, `FlipProbe`,
  `StagingProbe`, `DownloadProbe` and `WindowProbe` each add one measurement or one set of shots to
  that flight.
- `GpuProfiler` puts markers into Unity's render stream and reports the GPU time between them.
- `PerfMonitor` times the Unity methods ReDefinition has on the main thread through Harmony.
- `ModCost` switches each graphics mod off and on and measures the difference.
- `KscGrassGap` and `ShaderInventory` measure one thing in the scene and write it to the log or a
  file.
- `RenderDocCapture` triggers a frame capture where KSP runs under RenderDoc.
- `ProbeSwitchReset` turns the light probe's switches off at every scene start.

## What it uses and what uses it

It uses Core, Modules, Proxy, Raytracing, Scenery, Settings, Ui, Upscaler, Vendor and Window.
The add-on in the root, Menu, Modules, Raytracing and Upscaler name it, for its markers and
switches.

## Rules of the area

- A probe does nothing without its switch. Only `ProbeSwitchReset` always runs, to turn switches off.
- The scene probe's other switches work only with `-redefinitionProbe` (`SceneProbe.Argument`).
- While `SceneProbe.Requested` is true, ReDefinition does not save the player's settings, so the
  probe's changes stay off the disk (`ReDefinitionAddon.SaveSettingsIfChanged`).
- `ProbeSwitchReset` runs at every scene. A switch the light probe adds needs its line there.
- `DownloadProbe` clicks the vendors' licence acceptance, so it runs only where its caller asked
  for it.
- `RenderDocCapture` does nothing where `renderdoc.dll` is not in the process.
- The scripts that read a probe's output are in `tools`, for example [`tools/analyze_probe.py`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/analyze_probe.py),
  [`tools/flip_probe.ps1`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/flip_probe.ps1) and [`tools/renderdoc_probe.ps1`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/renderdoc_probe.ps1).

462 elements in 17 files, 100.0 % documented.

**Uses:** [Core](src-Core), [Modules](src-Modules), [Proxy](src-Proxy), [Raytracing](src-Raytracing), [Scenery](src-Scenery), [Settings](src-Settings), [Ui](src-Ui), [Vendor](src-Vendor), [Window](src-Window)

| File | What it is |
|---|---|
| [DownloadProbe.cs](src-Probe-DownloadProbe.cs) | -redefinitionProbeDownloads chooses a technique whose files are missing, as the player does. |
| [FlipProbe.cs](src-Probe-FlipProbe.cs) | A recording of the scene probe's camera sweep for FLIP (tools/flip\_probe.ps1): -redefinitionProbeFlip records what the monitor shows while the camera sweeps, and quits. |
| [GpuProfiler.cs](src-Probe-GpuProfiler.cs) | With -redefinitionGpuProfile: where the GPU's time goes inside Unity's frame, named by camera, pass and the mod whose work it is. |
| [KscGrassGap.cs](src-Probe-KscGrassGap.cs) | With -redefinitionKscGrassGap, in a flight at the space centre, the probe logs how far the space centre's grass surfaces (its ground meshes' grass materials) stand above the terrain under them (PQS.GetSurfaceHeight with the KSC's flattening). |
| [LightProbe.cs](src-Probe-LightProbe.cs) | The raytracing's light, driven by the scene probe (-redefinitionProbeLight). |
| [ModCost.cs](src-Probe-ModCost.cs) | With -redefinitionProbeModCost, in a probe flight left to run (-redefinitionProbeStay, with -redefinitionGpuProfile): what each graphics mod costs the frame, by switching it off for a while. |
| [PerfMonitor.cs](src-Probe-PerfMonitor.cs) | With -redefinitionPerfMonitor: what ReDefinition costs the main thread, without switching anything off. |
| [ProbeSwitchReset.cs](src-Probe-ProbeSwitchReset.cs) | The light probe's switches (RtCamera.ResetProbeSwitches, MoonGlow.HeldOff, the clouds' moonlight, the water debug view) off at every scene's start. |
| [RenderDocCapture.cs](src-Probe-RenderDocCapture.cs) | RenderDoc's in-application API, where KSP was started under RenderDoc (tools/renderdoc\_probe.ps1): the scene probe takes a frame capture in the middle of its camera move, to look at Unity's motion vector pass draw by draw. |
| [SceneProbe.cs](src-Probe-SceneProbe.cs) | A measurement the game runs on its own, started with -redefinitionProbe on KSP's command line. |
| [ScreenCheck.cs](src-Probe-ScreenCheck.cs) | -redefinitionProbeScreenCheck, with the scene probe's flight: whether the screen's pixels hold for the cameras the upscaler draws into its texture (Upscaler/ScreenCoordinates), then KSP quits. |
| [ShaderInventory.cs](src-Probe-ShaderInventory.cs) | With -redefinitionShaderInventory, six seconds into each scene, the probe writes every renderer's materials grouped by shader. |
| [ShotVariant.cs](src-Probe-ShotVariant.cs) | -redefinitionProbeShotVariant &lt;name&gt;: the probe's flight with one thing changed, from 5 s into it. |
| [StagingProbe.cs](src-Probe-StagingProbe.cs) | -redefinitionProbeLaunch &lt;craft&gt; makes the probe save's flight a new launch of that craft from the VAB's ships (Ships/VAB/&lt;craft&gt;.craft), its first seat crewed, in place of the vessel on the pad. |
| [VendorProbe.cs](src-Probe-VendorProbe.cs) | The vendors' own checks of the inputs, driven by the scene probe (-redefinitionProbeVendor): their debug visualizations answer hotkeys, and draw into the frames that go to the screen, which the proxy's desktop recording takes. |
| [ViewProbe.cs](src-Probe-ViewProbe.cs) | -redefinitionProbeViews "pitch,distance,heading;...": the flight camera is put at each pose in turn. |
| [WindowProbe.cs](src-Probe-WindowProbe.cs) | -redefinitionProbeWindow "step;step;...": the settings window as the player uses it, for shots of what it shows. |
