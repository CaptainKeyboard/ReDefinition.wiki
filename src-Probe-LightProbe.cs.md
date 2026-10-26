# src/Probe/LightProbe.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs)

## class `ReDefinition.Probe.LightProbe`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L24)

The raytracing's light, driven by the scene probe (-redefinitionProbeLight). The probe works at
the launch pad by day and, after a time warp, by night with the Mun high over
it. It takes screenshots of the vessel from below and of the ground from above with the
raytracing off and on. By day it uses the default moonlight. By night it uses the moonlight at
0, 10, 50 and 150 %, without KSP's night light. Each shot comes with the passes' GPU time in KSP.log
("Probe: light ..."), and then the settings are put back. By day it also gives the ground's albedo as
the G-buffer has it beside the one the rays take (RtTerrainColour).
The screenshots land in ReDefinitionCaptures\\&lt;time&gt;-light.

### constant `ReDefinition.Probe.LightProbe.Argument`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L27)

The switch for the light probe, by day and night at the launch pad.

### constant `ReDefinition.Probe.LightProbe.OceanArgument`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L30)

With it, the ocean out at sea instead: the sun's and the Mun's reflections, each
body low, half up and high, with the raytracing on in full.

### constant `ReDefinition.Probe.LightProbe.RunwayArgument`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L32)

With it, the runway's light pools at night alone (RunwayShots).

### constant `ReDefinition.Probe.LightProbe.PadFxArgument`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L34)

With it, the launch pad's smoke at night as the vessel lifts off (PadFxShots).

### constant `ReDefinition.Probe.LightProbe.PerfArgument`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L37)

With it, frame times by day on the pad with each of ReDefinition's costly parts
off in turn (PerfShots).

### constant `ReDefinition.Probe.LightProbe.FireflyArgument`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L39)

With it, Firefly's effects forced on and off again on the pad (FireflyShots).

### constant `ReDefinition.Probe.LightProbe.CloudLightArgument`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L41)

With it, EVE's clouds by the light of the sun rising and setting and of the Mun at night (CloudShots).

### constant `ReDefinition.Probe.LightProbe.SettleSeconds`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L44)

Seconds each shot waits for the denoiser to settle; the passes' times are averaged over its second half.

### property `ReDefinition.Probe.LightProbe.Requested`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L47)

Whether the light probe was asked for on the command line; the scene probe runs it then.

### field `ReDefinition.Probe.LightProbe.Pose.Name`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L56)

The name in the shots' file names; the camera's pitch in degrees.

### field `ReDefinition.Probe.LightProbe.Pose.Pitch`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Probe.LightProbe.Poses`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L61)

Below the vessel looking up at its underside; above it looking down on the ground.

### field `ReDefinition.Probe.LightProbe.SeaCase.Name`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L74)

The case's name in the shots ("case01"); the camera's metres over the sea and degrees down.

### field `ReDefinition.Probe.LightProbe.SeaCase.Height, Down`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L75)

(with the comment of the run above)

### constant `ReDefinition.Probe.LightProbe.CasesArgument`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L79)

-redefinitionProbeCases sun-case09,mun-case06: only these shots.

### method `ReDefinition.Probe.LightProbe.Wanted(string)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L82)

Whether the shot is to be taken: every shot without -redefinitionProbeCases, else only those it names.

### field `ReDefinition.Probe.LightProbe.BodyHeight.Elevation`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L94)

The body's elevation in degrees (warped to within 2.5 of it); the cases at it.

### field `ReDefinition.Probe.LightProbe.BodyHeight.Cases`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L95)

(with the comment of the run above)

### field `ReDefinition.Probe.LightProbe.Heights`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L99)

The ocean's heights, lowest first, each with its cases.

### method `ReDefinition.Probe.LightProbe.Run(string)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L116)

Runs the probe into folder. It runs one of the single runs a switch asks for (Firefly, clouds, frame times,
the pad's smoke, the runway, the ocean), or else the day and night shots, the mirror and the runway.
The raytracing's mode and light are set back at the end.

### method `ReDefinition.Probe.LightProbe.RunwayShots(string)`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L276)

At night on the runway, 3 m over its middle line a little in from one end, along
it: its lights as KSP draws them, without them, and dimmed (Scenery.RunwayLights).
The runway's line from its light meshes: their middle and the direction between
the two farthest apart.

### method `ReDefinition.Probe.LightProbe.PadFxShots(string)`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L337)

At night, the camera beside the pad, 60 m off and 15 m up, the vessel's next stage
activated: the pad's smoke (PadFXReceiver, PadSmokeLvl3) after 1, 2 and 4 seconds.

### method `ReDefinition.Probe.LightProbe.PerfShots(ReDefinitionAddon,OwnSettings,float)`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L384)

Frame times by day at the pad, from the "above" pose, the frame rate free (no
vertical sync, no limit): the player's settings, then each costly part off in
turn, then the player's settings again for the drift. Per variant 3 s to settle
and 6 s measured: the mean and 95th percentile frame time and the raytracing's
passes on the GPU.

### method `ReDefinition.Probe.LightProbe.FireflyShots(string)`

[line 465](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L465)

Firefly's re-entry effects forced through its own override (AtmoFxModule.
OverridePhysics, OverrideEffectStrength 2500, state 1, the air from below) and
taken off again: whether Scenery.FireflyIdle lets them be drawn and idles them
again, a shot of each.

### constant `ReDefinition.Probe.LightProbe.VabLatitude, VabLongitude`

[line 495](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L495)

The VAB's place, west of the pad: its faces and the roads before it, seen flat.

### method `ReDefinition.Probe.LightProbe.BuildingShots(ReDefinitionAddon,string,string)`

[line 499](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L499)

By day, the camera low behind the vessel looking 4 degrees down towards the VAB: the raytracing off, on,
with the G-buffer's shine as Deferred gives it, and the surfaces' overlay.

### method `ReDefinition.Probe.LightProbe.Shots(ReDefinitionAddon,string,string,float,bool)`

[line 530](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L530)

The pad shots of one time of day. By day the buildings come first. For each pose the raytracing is off, then
on with each moonlight variant, with the G-buffer's specular and the surfaces as PFM beside them. By
day the Deferred shine and the surfaces' overlay are also shot.

### method `ReDefinition.Probe.LightProbe.CloudShots(ReDefinitionAddon,string)`

[line 591](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L591)

The light's times over the pad for the clouds: the sun rising and setting at 3 degrees (the clouds
take its light alone), dusk with the Mun up, and a night with the Mun high. At dusk the sun is 9, 13
and 17 degrees under the horizon, with the sunset on the clouds still in it and the Mun's light added
per pixel on the others (EveCloudMoonlight, EveCloudRelight). The night has the per-pixel light's
calibration (CloudCalibration).
Each time has clouds in the sky where they come (WarpUntilCloudy). CloudShotsAt takes the shots.

### method `ReDefinition.Probe.LightProbe.CloudCalibration(string,CelestialBody)`

[line 655](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L655)

At night, the moon's light added per pixel (EveCloudRelight) against the light the
raymarching itself gives the clouds in the moon's light, on the same clouds.
First the clouds' one light is the sun's (deep down, it lights none of them), with the
moon's direct light per pixel alone and the sky's light it gives alone read.
Then the one light is the moon's, EVE's buffer read again. The two gains then make the
per-pixel light as bright and of the same colour as the raymarching's, so that the light
handed over after the dusk does not jump.

### method `ReDefinition.Probe.LightProbe.MeanClouds(Camera,Color[])`

[line 753](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L753)

The mean light over the frame of EVE's clouds and of the copy with the moon's light
per pixel, over eight frames once EVE's light volume and history have settled; the
frames read in [2].r.

### method `ReDefinition.Probe.LightProbe.MeanCloudsIn(Camera,float,Color[])`

[line 776](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L776)

MeanClouds with EveCloudRelight's debug mode set to mode first.

### method `ReDefinition.Probe.LightProbe.Rgb(Color)`

[line 783](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L783)

A colour's red, green and blue for the log, six decimals, in brackets.

### constant `ReDefinition.Probe.LightProbe.CloudyEnough`

[line 790](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L790)

The cloud cover (CloudCover) from which the sky counts as cloudy.

### method `ReDefinition.Probe.LightProbe.CloudCover(Vector3)`

[line 795](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L795)

How much cloud there is to see from the vessel. It is EVE's density along rays 8 degrees up
in 16 directions, through the layer's shell, the densest direction's mean. The
direction goes into `towards` (flat, world). It is -1 where EVE's layer is not in the rays.

### method `ReDefinition.Probe.LightProbe.Cloudy`

[line 836](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L836)

Whether the cloud cover reaches CloudyEnough.

### method `ReDefinition.Probe.LightProbe.WarpUntilCloudy(string,Func<bool>,Action<bool>,double)`

[line 845](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L845)

WarpUntil with clouds in the sky as well, checked only where the rest holds (the
densities cost a few hundred calls); and without them where none come within the
first two thirds of the time.

### method `ReDefinition.Probe.LightProbe.SunMoving(CelestialBody,bool,float,float)`

[line 856](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L856)

Whether the sun stands between `lowest` and `highest` degrees, rising or setting as asked.

### method `ReDefinition.Probe.LightProbe.SlowWarpUntil(string,Func<bool>,Action<bool>)`

[line 871](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L871)

Time warp at 50 times on rails until `wanted` holds, a minute at most: the sun moves a
degree in some seconds then, so a narrow window is not stepped over.

### method `ReDefinition.Probe.LightProbe.CloudShotsAt(ReDefinitionAddon,string,string,CelestialBody,RaytracingMode,float,float)`

[line 894](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L894)

The cloud shots at one time of CloudShots, by the light of the body named: logged with the body's and the
sun's elevation, then the views below. The clouds are shot in the sun's light alone ("before") and with
the Mun's light on them ("after"), the raytracing on.

### method `ReDefinition.Probe.LightProbe.MirrorShots(ReDefinitionAddon,string)`

[line 950](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L950)

The vessel and the ground under it seen from where they would mirror the Mun, 20 m
out. The shots have the raytracing off (Deferred's reflection probe), on with the parts'
smoothness as KSP's highlight (RtCommon.hlsli, LegacySmoothness) and on with
Deferred's.

### method `ReDefinition.Probe.LightProbe.PhaseAngle(CelestialBody,CelestialBody)`

[line 990](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L990)

The angle at a body between the star and the active vessel, in degrees: 0 full.

### method `ReDefinition.Probe.LightProbe.Elevation(CelestialBody)`

[line 998](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L998)

A body's elevation over the active vessel's horizon, in degrees.

### method `ReDefinition.Probe.LightProbe.RailsWarp`

[line 1009](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1009)

Time warp on rails at 10 000 times, once the vessel moves less than 0.2 m/s. KSP
otherwise warps with physics, at most 4 times. It waits a minute at most for the waves
to let a floating capsule settle.

### method `ReDefinition.Probe.LightProbe.WarpUntil(string,Func<bool>,Action<bool>,double)`

[line 1024](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1024)

Time warp until `wanted` holds, `longest` seconds of game time at most.

### method `ReDefinition.Probe.LightProbe.LookTowards(CelestialBody,float,float,bool)`

[line 1045](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1045)

The flight camera turned towards a body's direction over the horizon, looking
down by `pitch`, from `distance` out. SetCamCoordsFromPosition takes the camera's
place relative to the vessel (KerbalEngineer's TargetSelector passes it so);
where the camera then does not look the body's way, its world place.

### method `ReDefinition.Probe.LightProbe.LookAlong(Vector3,float,float,string)`

[line 1056](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1056)

The same along a flat world direction.

### field `ReDefinition.Probe.LightProbe.cloudsHidden`

[line 1077](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1077)

Whether HideClouds has hidden the clouds already.

### method `ReDefinition.Probe.LightProbe.HideClouds`

[line 1081](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1081)

The clouds out of the frame for the ocean's checks: EVE's components (namespace
Atmosphere) and every renderer drawing with one of its shaders (EVE/...).

### method `ReDefinition.Probe.LightProbe.OceanShot(ReDefinitionAddon,string,string,float)`

[line 1136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1136)

The ocean with the raytracing on in full, the clouds hidden, the interface away.

### field `ReDefinition.Probe.LightProbe.WaterDebugId`

[line 1171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1171)

The ocean's raytraced reflections as the last frame left them: the share of
pixels the ocean covers with a weight, and of the traced ones that met something.
The traced reflections averaged over TracedSamples frames TracedSpacing seconds
apart, as the waves move on: near by, where a pixel shows single glints and a few
waves tilt all the water in view, what the sea gives over time.

### method `ReDefinition.Probe.LightProbe.WavesInPlace(string,string)`

[line 1177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1177)

Whether the waves stay on the water as the camera moves
(tools/sea\_reflection\_check.py --waves). It reads the water's normals with the waves' time
held, before and after the camera moved a tenth further out. It does so once with the sea's
frame fixed to the body (RtCamera.Sea) and once with the plane under the camera.

### method `ReDefinition.Probe.LightProbe.WriteNormals(string,string,RtCamera)`

[line 1210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1210)

The ocean's traced reflections, the frame's depth and the ocean's own depth as PFM, with the shot's data.

### constant `ReDefinition.Probe.LightProbe.TracedSamples`

[line 1225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1225)

How many frames of the traced reflections AverageTraced reads, and the seconds between them.

### constant `ReDefinition.Probe.LightProbe.TracedSpacing`

[line 1226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1226)

(with the comment of the run above)

### method `ReDefinition.Probe.LightProbe.AverageTraced(Action<Color[]>)`

[line 1230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1230)

The ocean's traced reflections averaged over TracedSamples frames, into done; null where there are none or
the texture changes meanwhile.

### method `ReDefinition.Probe.LightProbe.LogOceanTextures(string,string,Color[])`

[line 1261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1261)

The ocean's reflection textures of a shot: written as pictures beside it (the traced light, its mean when
given, roughness, normals, depth, G-buffer) with the shot's data, and summed up into the log.

### method `ReDefinition.Probe.LightProbe.WritePfm(string,Color[],int,int,Func<Color,Color>)`

[line 1382](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1382)

A colour PFM file (little-endian floats, bottom row first, as Unity's pixels come), each pixel through value.

### method `ReDefinition.Probe.LightProbe.WriteShotData(string,RtCamera,RenderTexture)`

[line 1400](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1400)

The camera, the sea's sphere and the lights as the raytracing was given them for a
shot, world space, JSON.

### method `ReDefinition.Probe.LightProbe.Read(RenderTexture)`

[line 1448](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1448)

A render texture's pixels read back to the CPU as linear floats.

### method `ReDefinition.Probe.LightProbe.Set(ReDefinitionAddon,RaytracingMode,float,float)`

[line 1461](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1461)

The raytracing's mode, moonlight and night light in per cent applied as the settings window would.

### method `ReDefinition.Probe.LightProbe.GroundAlbedo(ReDefinitionAddon,float)`

[line 1475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1475)

Compares, from above, the albedo the G-buffer holds at the middle of each terrain quad
of the main body in view (what the terrain shader drew) with the one the rays
take for it, in Unity's colour space. The rays take its material's colour plus its
vertex colours times the factor (RtTerrainColour).

### method `ReDefinition.Probe.LightProbe.Triple(double,double,double)`

[line 1563](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1563)

Three values for the log, three decimals, comma-separated.

### method `ReDefinition.Probe.LightProbe.Shot(string,string)`

[line 1571](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1571)

Settled for the denoiser, the passes' GPU time averaged meanwhile, then the
finished frame.

### method `ReDefinition.Probe.LightProbe.WarpToMoonNight(Action<bool>)`

[line 1604](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1604)

Time warp until the sun is under the pad's horizon and the Mun high over it.

### method `ReDefinition.Probe.LightProbe.Elevation(Vector3d,Vector3d)`

[line 1642](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1642)

The degrees towards stands over the plane up is normal to, whole, for the log.

## struct `ReDefinition.Probe.LightProbe.Pose`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L53)

A camera pose of the pad shots: its name in the file names and its pitch.

## struct `ReDefinition.Probe.LightProbe.SeaCase`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L71)

The ocean's cases (tools/sea\_reflection\_check.py, its CASES). A case is a body's height over
the horizon, and for each the camera's height over the sea and how far it looks
down. There is one warp to each height, the cases at it one after the other. The camera
looks at the vessel, so from Height / sin(Down) metres out.

## struct `ReDefinition.Probe.LightProbe.BodyHeight`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L91)

One height of a body over the horizon, with the sea cases shot there.

