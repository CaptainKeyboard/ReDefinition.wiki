# src/Probe/SceneProbe.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs)

### class `ReDefinition.Probe.SceneProbe`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L29)

A measurement the game runs on its own, started with -redefinitionProbe on KSP's
command line: KSP loads the save ReDefinitionProbe, goes to the flight of the
vessel waiting on the launch pad, turns the flight camera on a fixed path from
the vessel up into the sky, and writes what the scene camera holds at each stage
of its rendering, around the vessel, into ReDefinitionCaptures\\&lt;time&gt;-probe --
each run twice, with the vessel and with its renderers hidden, so that the
difference is what the vessel does to the sky around it, whatever the clouds;
then the same with each other mod's component and command buffer on the flight's
cameras switched off in turn, and quits. tools/analyze\_probe.py measures the
halo and trail around the vessel in each.

Nothing of it runs without the argument.

### constant `ReDefinition.Probe.SceneProbe.Argument`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L32)

The switch that starts the probe; every other probe switch works only with it.

### field `ReDefinition.Probe.SceneProbe.SaveFolder`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L36)

-redefinitionProbeSave &lt;folder&gt;: another save than ReDefinitionProbe, a copy of a
player's (the probe saves the flight it leaves into it); -redefinitionProbeVessel
&lt;name&gt;: that vessel's flight, wherever it is.

### field `ReDefinition.Probe.SceneProbe.VesselName`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbe.BodyName`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L41)

-redefinitionProbeBody &lt;name&gt;: the sea capsule on that body's sea instead of the
home body's (-redefinitionProbeSea); -redefinitionProbeMoon &lt;name&gt;: the moon the
light probe's "mun-" shots look at instead of the Mun.

### field `ReDefinition.Probe.SceneProbe.MoonName`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L42)

(with the comment of the run above)

### method `ReDefinition.Probe.SceneProbe.ArgumentAfter(string)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L45)

The command line's word after the switch named; null where the switch is not given or ends the line.

### field `ReDefinition.Probe.SceneProbe.Launched`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L53)

Whether the main menu has started the probe's flight already, so that a return to it does not again.

### constant `ReDefinition.Probe.SceneProbe.SeaArgument`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L55)

-redefinitionProbeSea: a capsule afloat out at sea, no land within kilometres.

### constant `ReDefinition.Probe.SceneProbe.CoastArgument`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L57)

-redefinitionProbeCoast, with it: the capsule off the island airfield's shore.

### constant `ReDefinition.Probe.SceneProbe.GrassArgument`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L60)

-redefinitionProbeGrass: a capsule on a field of Parallax's grass, kilometres from the
space centre, instead of the launch pad (the benchmark's grass scene).

### constant `ReDefinition.Probe.SceneProbe.GrassVesselName`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L63)

The grass scene's vessel; one left in a save the probe loaded from "persistent" is taken out
before the next is made, so that two capsules never stand on the same spot.

### constant `ReDefinition.Probe.SceneProbe.StayArgument`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L67)

-redefinitionProbeStay: the flight left to the player, the clouds hidden, no
measurement, KSP left running (with -redefinitionProbeSea: a capsule at sea to
look at the water's reflections oneself).

### field `ReDefinition.Probe.SceneProbe.ScenesLeft`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L73)

-redefinitionProbeScenes &lt;n&gt;: n round trips from the flight to the space
centre and back, each flight settled, for what scene changes leave behind
in the logs (memory, devices, the upscaler's and raytracing's setup). -1
where not asked for.

### field `ReDefinition.Probe.SceneProbe.EditorVisited`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L75)

On each round trip the space centre first opens the VAB, then the flight.

### method `ReDefinition.Probe.SceneProbe.SceneCount`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L78)

The round trips -redefinitionProbeScenes asks for; -1 without it.

### property `ReDefinition.Probe.SceneProbe.Variants`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L89)

The variants to run, -redefinitionProbeVariants &lt;part of their name, or all&gt;:
none without it. The baseline first says at which stage the halo enters.

### property `ReDefinition.Probe.SceneProbe.Requested`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L102)

Whether -redefinitionProbe is on the command line, in any case.

### class `ReDefinition.Probe.SceneProbeLauncher`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L114)

In the main menu: the save's flight, once.

### method `ReDefinition.Probe.SceneProbeLauncher.Start`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L119)

3 s after the menu stands: a profile applied and KSP quit (-redefinitionProbeProfile), or the probe's
save loaded and the flight of its vessel started.

### method `ReDefinition.Probe.SceneProbeLauncher.GrassCapsule(Game)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L223)

A Mk1 command pod on the ground where Parallax's Kerbin grass grows thick: the first
place, by distance from the launch pad, in the Grasslands biome (Kerbin.cfg's grass
scatters grow from 25 m of altitude and are blacklisted from water, deserts and
ice), on level ground that is grassland and above 80 m all round, 3 km from the pad
at least. Made as KSP makes a vessel and set on the ground by KSP.

### method `ReDefinition.Probe.SceneProbeLauncher.SeaCapsule(Game)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L290)

A Mk1 command pod afloat out at sea east of the space centre, no land within
kilometres: the first of a few places where the sea floor lies deep there and
round it. Made as KSP makes a vessel (ProtoVessel.CreateVesselNode), splashed at
sea level and not set down on the ground, which there is the sea floor.

### class `ReDefinition.Probe.SceneProbeReturn`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L348)

At the space centre during the scene round trips: back to the vessel's flight.

### method `ReDefinition.Probe.SceneProbeReturn.Start`

[line 353](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L353)

A pending new launch of the staging probe first; else, 10 s in, every other round trip into the VAB,
the others back to the flight of the vessel on the pad.

### class `ReDefinition.Probe.SceneProbeEditor`

[line 388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L388)

In the VAB during the scene round trips: back to the space centre.

### method `ReDefinition.Probe.SceneProbeEditor.Start`

[line 392](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L392)

35 s in: the VAB's shots, then the space centre.

### class `ReDefinition.Probe.SceneProbeRunner`

[line 423](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L423)

In the probe's flight: whichever measurement the switches ask for, by default the camera path's stages
around the vessel with and without it, for each variant; then KSP quits.

### method `ReDefinition.Probe.SceneProbeRunner.KspCpuSample(int,string)`

[line 428](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L428)

The proxy's CPU sampler (src/DxgiProxy/CpuSampler.h): the main thread sampled for seconds into path; 1
started, 0 not.

### constant `ReDefinition.Probe.SceneProbeRunner.Crop`

[line 435](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L435)

The crop around the vessel, in pixels, and the frames of a run: steady, then
the camera pitched up by a degree a frame, then steady again. Per frame, not
per second, so the path is the same at any frame rate.

### constant `ReDefinition.Probe.SceneProbeRunner.SteadyFrames`

[line 436](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L436)

(with the comment of the run above)

### constant `ReDefinition.Probe.SceneProbeRunner.StartPitchDegrees`

[line 438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L438)

Below the vessel's middle, looking up past it into the sky.

### constant `ReDefinition.Probe.SceneProbeRunner.SettleSeconds`

[line 439](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L439)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.CameraNames`

[line 442](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L442)

The flight's cameras whose foreign components and command buffers the variants switch off in turn.

### struct `ReDefinition.Probe.SceneProbeRunner.Station`

[line 445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L445)

A stage of the scene camera's rendering a capture crops.

### field `ReDefinition.Probe.SceneProbeRunner.Station.Name`

[line 448](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L448)

Its name in the files (&lt;capture&gt;-&lt;name&gt;.bin); the camera event at whose end it is copied.

### field `ReDefinition.Probe.SceneProbeRunner.Station.Event`

[line 449](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L449)

(with the comment of the run above)

### class `ReDefinition.Probe.SceneProbeRunner.Read`

[line 453](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L453)

A crop waiting to be read back: the file it goes to and the texture it is in.

### field `ReDefinition.Probe.SceneProbeRunner.Read.Path`

[line 456](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L456)

The file the crop's bytes are written to; the texture, released once read.

### field `ReDefinition.Probe.SceneProbeRunner.Read.Texture`

[line 457](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L457)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.scene`

[line 464](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L464)

The scene camera (Camera 00); the run's folder; meta.txt's lines; the stations; the probe's command buffer
on each event; the crops waiting to be read and 1 while one is read; the vessel's mask material and the
full-size mask; the variant running; the capture's number and file prefix ("h" without the vessel); the
path's segment being captured; the heading both passes start from; whether a sweep captures in RenderDoc.

### field `ReDefinition.Probe.SceneProbeRunner.folder`

[line 465](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L465)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.meta`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L466)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.stations`

[line 467](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L467)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.buffers`

[line 468](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L468)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.reads`

[line 469](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L469)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.busy`

[line 470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L470)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.maskMaterial`

[line 471](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L471)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.fullMask`

[line 472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L472)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.variant`

[line 473](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L473)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.captureIndex`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L474)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.capturePrefix`

[line 475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L475)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.phase`

[line 476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L476)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.startHeading`

[line 477](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L477)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.captureDuringSweep`

[line 478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L478)

(with the comment of the run above)

### property `ReDefinition.Probe.SceneProbeRunner.CaptureStep`

[line 481](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L481)

The sweep's step RenderDoc captures: where its turn reverses, of the
frames the halo shows in (-redefinitionProbeCaptureStep, default 21).

### field `ReDefinition.Probe.SceneProbeRunner.sweepSubdivide`

[line 492](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L492)

The sweep in this many frames a step of the path (FlipProbe).

### method `ReDefinition.Probe.SceneProbeRunner.EnvironmentFaces(string,string)`

[line 496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L496)

The reflection probe the rays see the sky in (RtKsp, Environment), its six faces
into `folder` as &lt;shot&gt;-env&lt;face&gt;.ppm, clamped to 0..1.

### field `ReDefinition.Probe.SceneProbeRunner.StageEvents`

[line 540](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L540)

The camera events at whose end Stages reads the camera's target.

### method `ReDefinition.Probe.SceneProbeRunner.Stages(string)`

[line 549](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L549)

At the nearest visible renderer so named (&lt;name&gt;@&lt;parent's name&gt;), a 32-pixel window of Camera 00's target
at each of StageEvents: the brightest pixel and the mean into the log.

### method `ReDefinition.Probe.SceneProbeRunner.LightBuffer(string,string)`

[line 623](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L623)

Camera 00's target after the G-buffer and before the lighting, each as &lt;shot&gt;-&lt;event&gt;.bin: width, height,
then RGBA floats.

### method `ReDefinition.Probe.SceneProbeRunner.WritePrivateProfileString(string,string,string,string)`

[line 669](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L669)

Windows' ini writer, for ReDefinitionProxy.ini's keys.

### method `ReDefinition.Probe.SceneProbeRunner.GetPrivateProfileString(string,string,string,StringBuilder,uint,string)`

[line 673](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L673)

Windows' ini reader: a key's value, or fallback where it is missing.

### method `ReDefinition.Probe.SceneProbeRunner.DiagnosticsShots(string)`

[line 680](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L680)

The diagnostics window, step by step: each step's commands applied, 2 s for the window and
its strip to settle, then the frame as the screen shows it, window included. 20 s in
first, for the upscaler and the frame generation to be set up.

### method `ReDefinition.Probe.SceneProbeRunner.IniShots(string,string,string)`

[line 701](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L701)

A key mod.&lt;key&gt; is one of ReDefinition's own settings (OwnSettings, its key in
settings.cfg: mod.technique=Dlss, mod.raytracing=Full, mod.rayReconstruction=False),
applied as the settings window applies it; every other key the proxy's ini.

### method `ReDefinition.Probe.SceneProbeRunner.Rgb(Color)`

[line 776](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L776)

A colour's red, green and blue for the log, four decimals, space-separated.

### method `ReDefinition.Probe.SceneProbeRunner.LightValues`

[line 785](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L785)

The raytraced camera's light at a few places of the pad's view, into the log: the
traced diffuse light (linear), the sun's visibility, the forward ratio (k, w),
Unity's ambient probe up / side / down and the sun's colour.

### method `ReDefinition.Probe.SceneProbeRunner.Start`

[line 970](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L970)

Only in the probe's flight, once it stands: the switches' single runs (each quits KSP), the scene round
trips, else the default measurement -- the baseline, each variant asked for, the baseline again -- the
reads finished, meta.txt written, and KSP quit.

### method `ReDefinition.Probe.SceneProbeRunner.Wanted(string,string)`

[line 1412](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1412)

Whether the variant is asked for: "all", or its name holds the text asked for, ignoring case.

### method `ReDefinition.Probe.SceneProbeRunner.Find(string)`

[line 1419](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1419)

The enabled camera so named; null where there is none.

### method `ReDefinition.Probe.SceneProbeRunner.Foreign(Type)`

[line 1427](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1427)

Whether a component is another mod's: not Unity's, KSP's or ReDefinition's own.

### method `ReDefinition.Probe.SceneProbeRunner.Safe(string)`

[line 1435](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1435)

A name for a folder: every character but letters and digits an underscore; "unnamed" for none.

### method `ReDefinition.Probe.SceneProbeRunner.LogMotionModes(Vessel)`

[line 1445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1445)

Unity draws a ForceNoMotion renderer into the motion vectors with zero
motion; the vessel's renderers by mode, to read next to a capture.

### method `ReDefinition.Probe.SceneProbeRunner.Run(string)`

[line 1472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1472)

One variant: the camera path with the vessel, then without.

### method `ReDefinition.Probe.SceneProbeRunner.IntArgument(string)`

[line 1493](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1493)

The whole number after the switch named; 0 without it.

### property `ReDefinition.Probe.SceneProbeRunner.SoakSeconds`

[line 1502](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1502)

The soak's seconds, -redefinitionProbeSoak &lt;seconds&gt;; 0 without it.

### property `ReDefinition.Probe.SceneProbeRunner.Freeze`

[line 1514](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1514)

Whether -redefinitionProbeFreeze stops game time for both passes of a variant.

### method `ReDefinition.Probe.SceneProbeRunner.HideVessel`

[line 1520](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1520)

The active vessel's enabled renderers disabled; those it disabled, to enable again.

### method `ReDefinition.Probe.SceneProbeRunner.Sweep(string)`

[line 1535](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1535)

For the vendors' checks: from below the vessel, the sky moving past it left
and right, without captures of its own.

### struct `ReDefinition.Probe.SceneProbeRunner.Segment`

[line 1559](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1559)

A stretch of the path: per frame the change of heading and pitch, in degrees.

### field `ReDefinition.Probe.SceneProbeRunner.Segment.Name`

[line 1562](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1562)

Its name, a capture's phase in meta.txt; the heading's and the pitch's change a frame; its frames.

### field `ReDefinition.Probe.SceneProbeRunner.Segment.Heading`

[line 1563](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1563)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.Segment.Pitch`

[line 1564](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1564)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.Segment.Frames`

[line 1565](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1565)

(with the comment of the run above)

### field `ReDefinition.Probe.SceneProbeRunner.Segments`

[line 1570](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1570)

From below the vessel, the sky behind it, the camera moves the sky past it to
each side: left, right, down, up, each followed by a steady stretch.

### method `ReDefinition.Probe.SceneProbeRunner.Turn(string)`

[line 1585](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1585)

The camera path, with captures in the middle of each move and at the end of
each steady stretch.

### method `ReDefinition.Probe.SceneProbeRunner.Capture`

[line 1617](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1617)

The stages of this frame's scene camera, around the vessel.

### method `ReDefinition.Probe.SceneProbeRunner.Target(RenderTextureFormat)`

[line 1687](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1687)

A new linear crop texture, Crop pixels square.

### method `ReDefinition.Probe.SceneProbeRunner.Buffer(CameraEvent)`

[line 1695](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1695)

The probe's command buffer on the scene camera's event, added the first time it is asked for.

### method `ReDefinition.Probe.SceneProbeRunner.Detach`

[line 1708](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1708)

The probe's command buffers taken off the scene camera.

### method `ReDefinition.Probe.SceneProbeRunner.ReadNext`

[line 1716](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/SceneProbe.cs#L1716)

One read-back at a time, written by a thread.

