# src/Probe/SceneProbe.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs)

## class `ReDefinition.Probe.SceneProbe`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L31)

A measurement the game runs on its own, started with -redefinitionProbe on KSP's
command line. KSP loads the save ReDefinitionProbe and goes to the flight of the
vessel waiting on the launch pad. It turns the flight camera on a fixed path from
the vessel up into the sky. It writes what the scene camera holds at each stage
of its rendering, around the vessel, into ReDefinitionCaptures\\&lt;time&gt;-probe.
Each run is made twice, with the vessel and with its renderers hidden, so that the
difference is what the vessel does to the sky around it, whatever the clouds.
Then the same is made with each other mod's component and command buffer on the flight's
cameras switched off in turn, and KSP quits. tools/analyze\_probe.py measures the
halo and trail around the vessel in each.

Nothing of it runs without the argument.

### constant `ReDefinition.Probe.SceneProbe.Argument`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L34)

The switch that starts the probe; every other probe switch works only with it.

### field `ReDefinition.Probe.SceneProbe.SaveFolder`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L38)

-redefinitionProbeSave &lt;folder&gt;: another save than ReDefinitionProbe, a copy of a
player's (the probe saves the flight it leaves into it); -redefinitionProbeVessel
&lt;name&gt;: that vessel's flight, wherever it is.

### field `ReDefinition.Probe.SceneProbe.VesselName`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbe.BodyName`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L43)

-redefinitionProbeBody &lt;name&gt;: the sea capsule on that body's sea instead of the
home body's (-redefinitionProbeSea); -redefinitionProbeMoon &lt;name&gt;: the moon the
light probe's "mun-" shots look at instead of the Mun.

### field `ReDefinition.Probe.SceneProbe.MoonName`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L44)

(with the comment of the run above)

### method `ReDefinition.Probe.SceneProbe.ArgumentAfter(string)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L47)

The command line's word after the switch named; null where the switch is not given or ends the line.

### field `ReDefinition.Probe.SceneProbe.Launched`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L55)

Whether the main menu has started the probe's flight already, so that a return to it does not again.

### constant `ReDefinition.Probe.SceneProbe.SeaArgument`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L57)

-redefinitionProbeSea: a capsule afloat out at sea, no land within kilometres.

### constant `ReDefinition.Probe.SceneProbe.CoastArgument`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L59)

-redefinitionProbeCoast, with it: the capsule off the island airfield's shore.

### constant `ReDefinition.Probe.SceneProbe.GrassArgument`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L62)

-redefinitionProbeGrass: a capsule on a field of Parallax's grass, kilometres from the
space centre, instead of the launch pad (the benchmark's grass scene).

### constant `ReDefinition.Probe.SceneProbe.GrassVesselName`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L65)

The grass scene's vessel; one left in a save the probe loaded from "persistent" is taken out
before the next is made, so that two capsules never stand on the same spot.

### constant `ReDefinition.Probe.SceneProbe.StayArgument`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L69)

-redefinitionProbeStay: the flight left to the player, the clouds hidden, no
measurement, KSP left running (with -redefinitionProbeSea: a capsule at sea to
look at the water's reflections oneself).

### field `ReDefinition.Probe.SceneProbe.ScenesLeft`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L75)

-redefinitionProbeScenes &lt;n&gt;: n round trips from the flight to the space
centre and back, each flight settled, for what scene changes leave behind
in the logs (memory, devices, the upscaler's and raytracing's setup). -1
where not asked for.

### field `ReDefinition.Probe.SceneProbe.EditorVisited`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L77)

On each round trip the space centre first opens the VAB, then the flight.

### method `ReDefinition.Probe.SceneProbe.SceneCount`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L80)

The round trips -redefinitionProbeScenes asks for; -1 without it.

### property `ReDefinition.Probe.SceneProbe.Variants`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L91)

The variants to run, -redefinitionProbeVariants &lt;part of their name, or all&gt;:
none without it. The baseline first says at which stage the halo enters.

### property `ReDefinition.Probe.SceneProbe.Requested`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L104)

Whether -redefinitionProbe is on the command line, in any case.

## class `ReDefinition.Probe.SceneProbeLauncher`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L116)

In the main menu: the save's flight, once.

### method `ReDefinition.Probe.SceneProbeLauncher.Start`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L121)

3 s after the menu stands: a profile applied and KSP quit (-redefinitionProbeProfile), or the probe's
save loaded and the flight of its vessel started.

### method `ReDefinition.Probe.SceneProbeLauncher.GrassCapsule(Game)`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L225)

A Mk1 command pod on the ground where Parallax's Kerbin grass grows thick. It stands at the first
place, by distance from the launch pad, in the Grasslands biome (Kerbin.cfg's grass
scatters grow from 25 m of altitude and are blacklisted from water, deserts and
ice). The place is on level ground that is grassland and above 80 m all round, 3 km from the pad
at least. The pod is made as KSP makes a vessel and set on the ground by KSP.

### method `ReDefinition.Probe.SceneProbeLauncher.SeaCapsule(Game)`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L292)

A Mk1 command pod afloat out at sea east of the space centre, no land within
kilometres: the first of a few places where the sea floor lies deep there and
round it. Made as KSP makes a vessel (ProtoVessel.CreateVesselNode), splashed at
sea level and not set down on the ground, which there is the sea floor.

## class `ReDefinition.Probe.SceneProbeReturn`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L350)

At the space centre during the scene round trips: back to the vessel's flight.

### method `ReDefinition.Probe.SceneProbeReturn.Start`

[line 355](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L355)

A pending new launch of the staging probe first; else, 10 s in, every other round trip into the VAB,
the others back to the flight of the vessel on the pad.

## class `ReDefinition.Probe.SceneProbeEditor`

[line 390](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L390)

In the VAB during the scene round trips: back to the space centre.

### method `ReDefinition.Probe.SceneProbeEditor.Start`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L394)

35 s in: the VAB's shots, then the space centre.

## class `ReDefinition.Probe.SceneProbeRunner`

[line 425](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L425)

In the probe's flight: whichever measurement the switches ask for, by default the camera path's stages
around the vessel with and without it, for each variant; then KSP quits.

### method `ReDefinition.Probe.SceneProbeRunner.KspCpuSample(int,string)`

[line 430](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L430)

The proxy's CPU sampler (src/DxgiProxy/Latency/CpuSampler.h): the main thread sampled for seconds into path; 1
started, 0 not.

### constant `ReDefinition.Probe.SceneProbeRunner.Crop`

[line 437](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L437)

The crop around the vessel, in pixels, and the frames of a run: steady, then
the camera pitched up by a degree a frame, then steady again. Per frame, not
per second, so the path is the same at any frame rate.

### constant `ReDefinition.Probe.SceneProbeRunner.SteadyFrames`

[line 438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L438)

(with the comment of the run above)

### constant `ReDefinition.Probe.SceneProbeRunner.StartPitchDegrees`

[line 440](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L440)

Below the vessel's middle, looking up past it into the sky.

### constant `ReDefinition.Probe.SceneProbeRunner.SettleSeconds`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L441)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.CameraNames`

[line 444](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L444)

The flight's cameras whose foreign components and command buffers the variants switch off in turn.

### field `ReDefinition.Probe.SceneProbeRunner.Station.Name`

[line 450](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L450)

Its name in the files (&lt;capture&gt;-&lt;name&gt;.bin); the camera event at whose end it is copied.

### field `ReDefinition.Probe.SceneProbeRunner.Station.Event`

[line 451](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L451)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.Read.Path`

[line 458](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L458)

The file the crop's bytes are written to; the texture, released once read.

### field `ReDefinition.Probe.SceneProbeRunner.Read.Texture`

[line 459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L459)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.scene`

[line 467](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L467)

The scene camera (Camera 00), the run's folder and meta.txt's lines. Then come the stations, the probe's
command buffer on each event, and the crops waiting to be read and 1 while one is read. Then come the
vessel's mask material and the full-size mask, and the variant running. Then come the capture's number
and file prefix ("h" without the vessel), the path's segment being captured, and the heading both passes
start from. The last field says whether a sweep captures in RenderDoc.

### field `ReDefinition.Probe.SceneProbeRunner.folder`

[line 468](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L468)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.meta`

[line 469](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L469)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.stations`

[line 470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L470)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.buffers`

[line 471](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L471)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.reads`

[line 472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L472)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.busy`

[line 473](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L473)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.maskMaterial`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L474)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.fullMask`

[line 475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L475)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.variant`

[line 476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L476)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.captureIndex`

[line 477](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L477)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.capturePrefix`

[line 478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L478)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.phase`

[line 479](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L479)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.startHeading`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L480)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.captureDuringSweep`

[line 481](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L481)

(with the comment of the run above)

### property `ReDefinition.Probe.SceneProbeRunner.CaptureStep`

[line 484](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L484)

The sweep's step RenderDoc captures: where its turn reverses, of the
frames the halo shows in (-redefinitionProbeCaptureStep, default 21).

### field `ReDefinition.Probe.SceneProbeRunner.sweepSubdivide`

[line 495](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L495)

The sweep in this many frames a step of the path (FlipProbe).

### method `ReDefinition.Probe.SceneProbeRunner.EnvironmentFaces(string,string)`

[line 499](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L499)

The reflection probe the rays see the sky in (RtKsp, Environment), its six faces
into `folder` as &lt;shot&gt;-env&lt;face&gt;.ppm, clamped to 0..1.

### field `ReDefinition.Probe.SceneProbeRunner.StageEvents`

[line 543](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L543)

The camera events at whose end Stages reads the camera's target.

### method `ReDefinition.Probe.SceneProbeRunner.Stages(string)`

[line 552](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L552)

At the nearest visible renderer so named (&lt;name&gt;@&lt;parent's name&gt;), a 32-pixel window of Camera 00's target
at each of StageEvents: the brightest pixel and the mean into the log.

### method `ReDefinition.Probe.SceneProbeRunner.LightBuffer(string,string)`

[line 626](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L626)

Camera 00's target after the G-buffer and before the lighting, each as &lt;shot&gt;-&lt;event&gt;.bin: width, height,
then RGBA floats.

### method `ReDefinition.Probe.SceneProbeRunner.WritePrivateProfileString(string,string,string,string)`

[line 672](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L672)

Windows' ini writer, for ReDefinitionProxy.ini's keys.

### method `ReDefinition.Probe.SceneProbeRunner.GetPrivateProfileString(string,string,string,StringBuilder,uint,string)`

[line 676](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L676)

Windows' ini reader: a key's value, or fallback where it is missing.

### method `ReDefinition.Probe.SceneProbeRunner.DiagnosticsShots(string)`

[line 683](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L683)

Shoots the diagnostics window, step by step. Each step's commands are applied, then 2 s pass for the
window and its strip to settle, then the frame is shot as the screen shows it, window included. It waits
20 s first, for the upscaler and the frame generation to be set up.

### method `ReDefinition.Probe.SceneProbeRunner.IniShots(string,string,string)`

[line 704](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L704)

A key mod.&lt;key&gt; is one of ReDefinition's own settings (OwnSettings, its key in
settings.cfg: mod.technique=Dlss, mod.raytracing=Full, mod.rayReconstruction=False),
applied as the settings window applies it; every other key the proxy's ini.

### method `ReDefinition.Probe.SceneProbeRunner.Rgb(Color)`

[line 779](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L779)

A colour's red, green and blue for the log, four decimals, space-separated.

### method `ReDefinition.Probe.SceneProbeRunner.LightValues`

[line 788](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L788)

Logs the raytraced camera's light at a few places of the pad's view. It logs the
traced diffuse light (linear), the sun's visibility, the forward ratio (k, w),
Unity's ambient probe up / side / down and the sun's colour.

### method `ReDefinition.Probe.SceneProbeRunner.Start`

[line 973](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L973)

Runs only in the probe's flight, once it stands. It does the switches' single runs (each quits KSP), the
scene round trips, else the default measurement. That measurement is the baseline, each variant asked for,
and the baseline again. Then the reads are finished, meta.txt is written, and KSP quits.

### method `ReDefinition.Probe.SceneProbeRunner.Wanted(string,string)`

[line 1415](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1415)

Whether the variant is asked for: "all", or its name holds the text asked for, ignoring case.

### method `ReDefinition.Probe.SceneProbeRunner.Find(string)`

[line 1422](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1422)

The enabled camera so named; null where there is none.

### method `ReDefinition.Probe.SceneProbeRunner.Foreign(Type)`

[line 1430](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1430)

Whether a component is another mod's: not Unity's, KSP's or ReDefinition's own.

### method `ReDefinition.Probe.SceneProbeRunner.Safe(string)`

[line 1438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1438)

A name for a folder: every character but letters and digits an underscore; "unnamed" for none.

### method `ReDefinition.Probe.SceneProbeRunner.LogMotionModes(Vessel)`

[line 1448](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1448)

Unity draws a ForceNoMotion renderer into the motion vectors with zero
motion; the vessel's renderers by mode, to read next to a capture.

### method `ReDefinition.Probe.SceneProbeRunner.Run(string)`

[line 1475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1475)

One variant: the camera path with the vessel, then without.

### method `ReDefinition.Probe.SceneProbeRunner.IntArgument(string)`

[line 1496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1496)

The whole number after the switch named; 0 without it.

### property `ReDefinition.Probe.SceneProbeRunner.SoakSeconds`

[line 1505](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1505)

The soak's seconds, -redefinitionProbeSoak &lt;seconds&gt;; 0 without it.

### property `ReDefinition.Probe.SceneProbeRunner.Freeze`

[line 1517](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1517)

Whether -redefinitionProbeFreeze stops game time for both passes of a variant.

### method `ReDefinition.Probe.SceneProbeRunner.HideVessel`

[line 1523](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1523)

The active vessel's enabled renderers disabled; those it disabled, to enable again.

### method `ReDefinition.Probe.SceneProbeRunner.Sweep(string)`

[line 1538](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1538)

For the vendors' checks: from below the vessel, the sky moving past it left
and right, without captures of its own.

### field `ReDefinition.Probe.SceneProbeRunner.Segment.Name`

[line 1565](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1565)

Its name, a capture's phase in meta.txt; the heading's and the pitch's change a frame; its frames.

### field `ReDefinition.Probe.SceneProbeRunner.Segment.Heading`

[line 1566](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1566)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.Segment.Pitch`

[line 1567](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1567)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.Segment.Frames`

[line 1568](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1568)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.Segments`

[line 1573](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1573)

From below the vessel, the sky behind it, the camera moves the sky past it to
each side: left, right, down, up, each followed by a steady stretch.

### method `ReDefinition.Probe.SceneProbeRunner.Turn(string)`

[line 1588](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1588)

The camera path, with captures in the middle of each move and at the end of
each steady stretch.

### method `ReDefinition.Probe.SceneProbeRunner.Capture`

[line 1620](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1620)

The stages of this frame's scene camera, around the vessel.

### method `ReDefinition.Probe.SceneProbeRunner.Target(RenderTextureFormat)`

[line 1690](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1690)

A new linear crop texture, Crop pixels square.

### method `ReDefinition.Probe.SceneProbeRunner.Buffer(CameraEvent)`

[line 1698](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1698)

The probe's command buffer on the scene camera's event, added the first time it is asked for.

### method `ReDefinition.Probe.SceneProbeRunner.Detach`

[line 1711](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1711)

The probe's command buffers taken off the scene camera.

### method `ReDefinition.Probe.SceneProbeRunner.ReadNext`

[line 1719](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1719)

One read-back at a time, written by a thread.

## struct `ReDefinition.Probe.SceneProbeRunner.Station`

[line 447](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L447)

A stage of the scene camera's rendering a capture crops.

## class `ReDefinition.Probe.SceneProbeRunner.Read`

[line 455](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L455)

A crop waiting to be read back: the file it goes to and the texture it is in.

## struct `ReDefinition.Probe.SceneProbeRunner.Segment`

[line 1562](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1562)

A stretch of the path: per frame the change of heading and pitch, in degrees.

