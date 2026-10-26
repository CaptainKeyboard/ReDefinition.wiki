# src/Probe/LightProbe.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs)

### class `ReDefinition.Probe.LightProbe`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L22)

The raytracing's light, driven by the scene probe (-redefinitionProbeLight): at
the launch pad by day and, after a time warp, by night with the Mun high over
it, screenshots of the vessel from below and of the ground from above with the
raytracing off and on -- by day at the default moonlight, by night the moonlight at
0, 10, 50 and 150 %, without KSP's night light -- each with the passes' GPU time into KSP.log
("Probe: light ..."), then the settings put back. By day, the ground's albedo as
the G-buffer has it beside the one the rays take (RtTerrainColour).
The screenshots land in ReDefinitionCaptures\\&lt;time&gt;-light.

### constant `ReDefinition.Probe.LightProbe.Argument`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L25)

The switch for the light probe, by day and night at the launch pad.

### constant `ReDefinition.Probe.LightProbe.OceanArgument`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L28)

With it, the ocean out at sea instead: the sun's and the Mun's reflections, each
body low, half up and high, with the raytracing on in full.

### constant `ReDefinition.Probe.LightProbe.RunwayArgument`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L30)

With it, the runway's light pools at night alone (RunwayShots).

### constant `ReDefinition.Probe.LightProbe.PadFxArgument`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L32)

With it, the launch pad's smoke at night as the vessel lifts off (PadFxShots).

### constant `ReDefinition.Probe.LightProbe.PerfArgument`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L35)

With it, frame times by day on the pad with each of ReDefinition's costly parts
off in turn (PerfShots).

### constant `ReDefinition.Probe.LightProbe.FireflyArgument`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L37)

With it, Firefly's effects forced on and off again on the pad (FireflyShots).

### constant `ReDefinition.Probe.LightProbe.CloudLightArgument`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L39)

With it, EVE's clouds by the light of the sun rising and setting and of the Mun at night (CloudShots).

### constant `ReDefinition.Probe.LightProbe.SettleSeconds`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L42)

Seconds each shot waits for the denoiser to settle; the passes' times are averaged over its second half.

### property `ReDefinition.Probe.LightProbe.Requested`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L45)

Whether the light probe was asked for on the command line; the scene probe runs it then.

### struct `ReDefinition.Probe.LightProbe.Pose`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L51)

A camera pose of the pad shots: its name in the file names and its pitch.

### field `ReDefinition.Probe.LightProbe.Pose.Name`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L54)

The name in the shots' file names; the camera's pitch in degrees.

### field `ReDefinition.Probe.LightProbe.Pose.Pitch`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Probe.LightProbe.Poses`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L59)

Below the vessel looking up at its underside; above it looking down on the ground.

### struct `ReDefinition.Probe.LightProbe.SeaCase`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L69)

The ocean's cases (tools/sea\_reflection\_check.py, its CASES): a body's height over
the horizon, and for each the camera's height over the sea and how far it looks
down; one warp to each height, the cases at it one after the other. The camera
looks at the vessel, so from Height / sin(Down) metres out.

### field `ReDefinition.Probe.LightProbe.SeaCase.Name`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L72)

The case's name in the shots ("case01"); the camera's metres over the sea and degrees down.

### field `ReDefinition.Probe.LightProbe.SeaCase.Height, Down`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L73)

(with the comment of the run above)

### constant `ReDefinition.Probe.LightProbe.CasesArgument`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L77)

-redefinitionProbeCases sun-case09,mun-case06: only these shots.

### method `ReDefinition.Probe.LightProbe.Wanted(string)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L80)

Whether the shot is to be taken: every shot without -redefinitionProbeCases, else only those it names.

### struct `ReDefinition.Probe.LightProbe.BodyHeight`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L89)

One height of a body over the horizon, with the sea cases shot there.

### field `ReDefinition.Probe.LightProbe.BodyHeight.Elevation`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L92)

The body's elevation in degrees (warped to within 2.5 of it); the cases at it.

### field `ReDefinition.Probe.LightProbe.BodyHeight.Cases`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L93)

(with the comment of the run above)

### field `ReDefinition.Probe.LightProbe.Heights`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L97)

The ocean's heights, lowest first, each with its cases.

### method `ReDefinition.Probe.LightProbe.Run(string)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L114)

The probe into folder: one of the single runs a switch asks for (Firefly, clouds, frame times, the pad's
smoke, the runway, the ocean), or else the day and night shots, the mirror and the runway; the
raytracing's mode and light set back at the end.

### method `ReDefinition.Probe.LightProbe.RunwayShots(string)`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L274)

At night on the runway, 3 m over its middle line a little in from one end, along
it: its lights as KSP draws them, without them, and dimmed (Scenery.RunwayLights).
The runway's line from its light meshes: their middle and the direction between
the two farthest apart.

### method `ReDefinition.Probe.LightProbe.PadFxShots(string)`

[line 335](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L335)

At night, the camera beside the pad, 60 m off and 15 m up, the vessel's next stage
activated: the pad's smoke (PadFXReceiver, PadSmokeLvl3) after 1, 2 and 4 seconds.

### method `ReDefinition.Probe.LightProbe.PerfShots(ReDefinitionAddon,OwnSettings,float)`

[line 382](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L382)

Frame times by day at the pad, from the "above" pose, the frame rate free (no
vertical sync, no limit): the player's settings, then each costly part off in
turn, then the player's settings again for the drift. Per variant 3 s to settle
and 6 s measured: the mean and 95th percentile frame time and the raytracing's
passes on the GPU.

### method `ReDefinition.Probe.LightProbe.FireflyShots(string)`

[line 463](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L463)

Firefly's re-entry effects forced through its own override (AtmoFxModule.
OverridePhysics, OverrideEffectStrength 2500, state 1, the air from below) and
taken off again: whether Scenery.FireflyIdle lets them be drawn and idles them
again, a shot of each.

### constant `ReDefinition.Probe.LightProbe.VabLatitude, VabLongitude`

[line 493](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L493)

The VAB's place, west of the pad: its faces and the roads before it, seen flat.

### method `ReDefinition.Probe.LightProbe.BuildingShots(ReDefinitionAddon,string,string)`

[line 497](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L497)

By day, the camera low behind the vessel looking 4 degrees down towards the VAB: the raytracing off, on,
with the G-buffer's shine as Deferred gives it, and the surfaces' overlay.

### method `ReDefinition.Probe.LightProbe.Shots(ReDefinitionAddon,string,string,float,bool)`

[line 528](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L528)

The pad shots of one time of day: by day the buildings first; for each pose the raytracing off, then on
with each moonlight variant, with the G-buffer's specular and the surfaces as PFM beside them, and by
day also the Deferred shine and the surfaces' overlay.

### method `ReDefinition.Probe.LightProbe.CloudShots(ReDefinitionAddon,string)`

[line 591](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L591)

The light's times over the pad for the clouds: the sun rising and setting at 3 degrees, where the
clouds take its light alone; at dusk with the Mun up, the sun 9, 13 and 17 degrees under the
horizon -- the sunset on the clouds still in it, the Mun's light added per pixel on the others
(EveCloudMoonlight, EveCloudRelight) --; and a night with the Mun high, with the per-pixel light's
calibration (CloudCalibration).
Each time with clouds in the sky where they come (WarpUntilCloudy). At each, the clouds in the
sun's light alone ("before") and with the Mun's light on them ("after"), the raytracing on, in the
views CloudShotsAt names.

### method `ReDefinition.Probe.LightProbe.CloudCalibration(string,CelestialBody)`

[line 657](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L657)

At night, the moon's light added per pixel (EveCloudRelight) against the light the
raymarching itself gives the clouds in the moon's light, on the same clouds: first
the clouds' one light the sun's -- deep down, it lights none of them -- with the
moon's direct light per pixel alone and the sky's light it gives alone read; then the
one light the moon's, EVE's buffer read again. The two gains then make the per-pixel
light as bright and of the same colour as the raymarching's, so that the light handed
over after the dusk does not jump. Then the views of the per-pixel light: where each
pixel's cloud point lies, the moon's direct light alone, its sky's, the clouds with
both, and the raymarching's own moonlight to compare.

### method `ReDefinition.Probe.LightProbe.MeanClouds(Camera,Color[])`

[line 752](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L752)

The mean light over the frame of EVE's clouds and of the copy with the moon's light
per pixel, over eight frames once EVE's light volume and history have settled; the
frames read in [2].r.

### method `ReDefinition.Probe.LightProbe.MeanCloudsIn(Camera,float,Color[])`

[line 775](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L775)

MeanClouds with EveCloudRelight's debug mode set to mode first.

### method `ReDefinition.Probe.LightProbe.Rgb(Color)`

[line 782](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L782)

A colour's red, green and blue for the log, six decimals, in brackets.

### constant `ReDefinition.Probe.LightProbe.CloudyEnough`

[line 789](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L789)

The cloud cover (CloudCover) from which the sky counts as cloudy.

### method `ReDefinition.Probe.LightProbe.CloudCover(Vector3)`

[line 794](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L794)

How much cloud there is to see from the vessel: EVE's density along rays 8 degrees up
in 16 directions, through the layer's shell, the densest direction's mean; the
direction into `towards` (flat, world). -1 where EVE's layer is not in the rays.

### method `ReDefinition.Probe.LightProbe.Cloudy`

[line 835](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L835)

Whether the cloud cover reaches CloudyEnough.

### method `ReDefinition.Probe.LightProbe.WarpUntilCloudy(string,Func<bool>,Action<bool>,double)`

[line 844](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L844)

WarpUntil with clouds in the sky as well, checked only where the rest holds (the
densities cost a few hundred calls); and without them where none come within the
first two thirds of the time.

### method `ReDefinition.Probe.LightProbe.SunMoving(CelestialBody,bool,float,float)`

[line 855](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L855)

Whether the sun stands between `lowest` and `highest` degrees, rising or setting as asked.

### method `ReDefinition.Probe.LightProbe.SlowWarpUntil(string,Func<bool>,Action<bool>)`

[line 870](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L870)

Time warp at 50 times on rails until `wanted` holds, a minute at most: the sun moves a
degree in some seconds then, so a narrow window is not stepped over.

### method `ReDefinition.Probe.LightProbe.CloudShotsAt(ReDefinitionAddon,string,string,CelestialBody,RaytracingMode,float,float)`

[line 892](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L892)

The cloud shots at one time of CloudShots, by the light of the body named: logged with the body's and the
sun's elevation, then the views below.

### method `ReDefinition.Probe.LightProbe.MirrorShots(ReDefinitionAddon,string)`

[line 948](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L948)

The vessel and the ground under it seen from where they would mirror the Mun, 20 m
out: the raytracing off (Deferred's reflection probe), on with the parts'
smoothness as KSP's highlight (RtCommon.hlsli, LegacySmoothness) and on with
Deferred's.

### method `ReDefinition.Probe.LightProbe.PhaseAngle(CelestialBody,CelestialBody)`

[line 988](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L988)

The angle at a body between the star and the active vessel, in degrees: 0 full.

### method `ReDefinition.Probe.LightProbe.Elevation(CelestialBody)`

[line 996](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L996)

A body's elevation over the active vessel's horizon, in degrees.

### method `ReDefinition.Probe.LightProbe.RailsWarp`

[line 1007](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1007)

Time warp on rails at 10 000 times: once the vessel moves less than 0.2 m/s, as
KSP otherwise warps with physics, at most 4 times; a minute at most for the waves
to let a floating capsule settle.

### method `ReDefinition.Probe.LightProbe.WarpUntil(string,Func<bool>,Action<bool>,double)`

[line 1022](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1022)

Time warp until `wanted` holds, `longest` seconds of game time at most.

### method `ReDefinition.Probe.LightProbe.LookTowards(CelestialBody,float,float,bool)`

[line 1043](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1043)

The flight camera turned towards a body's direction over the horizon, looking
down by `pitch`, from `distance` out. SetCamCoordsFromPosition takes the camera's
place relative to the vessel (KerbalEngineer's TargetSelector passes it so);
where the camera then does not look the body's way, its world place.

### method `ReDefinition.Probe.LightProbe.LookAlong(Vector3,float,float,string)`

[line 1054](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1054)

The same along a flat world direction.

### field `ReDefinition.Probe.LightProbe.cloudsHidden`

[line 1075](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1075)

Whether HideClouds has hidden the clouds already.

### method `ReDefinition.Probe.LightProbe.HideClouds`

[line 1079](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1079)

The clouds out of the frame for the ocean's checks: EVE's components (namespace
Atmosphere) and every renderer drawing with one of its shaders (EVE/...).

### method `ReDefinition.Probe.LightProbe.OceanShot(ReDefinitionAddon,string,string,float)`

[line 1134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1134)

The ocean with the raytracing on in full, the clouds hidden, the interface away.

### field `ReDefinition.Probe.LightProbe.WaterDebugId`

[line 1169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1169)

The ocean's raytraced reflections as the last frame left them: the share of
pixels the ocean covers with a weight, and of the traced ones that met something.
The traced reflections averaged over TracedSamples frames TracedSpacing seconds
apart, as the waves move on: near by, where a pixel shows single glints and a few
waves tilt all the water in view, what the sea gives over time.

### method `ReDefinition.Probe.LightProbe.WavesInPlace(string,string)`

[line 1175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1175)

Whether the waves stay on the water as the camera moves
(tools/sea\_reflection\_check.py --waves): the water's normals with the waves' time
held, before and after the camera moved a tenth further out, once with the sea's
frame fixed to the body (RtCamera.Sea) and once with the plane under the camera.

### method `ReDefinition.Probe.LightProbe.WriteNormals(string,string,RtCamera)`

[line 1208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1208)

The ocean's traced reflections, the frame's depth and the ocean's own depth as PFM, with the shot's data.

### constant `ReDefinition.Probe.LightProbe.TracedSamples`

[line 1223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1223)

How many frames of the traced reflections AverageTraced reads, and the seconds between them.

### constant `ReDefinition.Probe.LightProbe.TracedSpacing`

[line 1224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1224)

(with the comment of the run above)

### method `ReDefinition.Probe.LightProbe.AverageTraced(Action<Color[]>)`

[line 1228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1228)

The ocean's traced reflections averaged over TracedSamples frames, into done; null where there are none or
the texture changes meanwhile.

### method `ReDefinition.Probe.LightProbe.LogOceanTextures(string,string,Color[])`

[line 1259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1259)

The ocean's reflection textures of a shot: written as pictures beside it (the traced light, its mean when
given, roughness, normals, depth, G-buffer) with the shot's data, and summed up into the log.

### method `ReDefinition.Probe.LightProbe.WritePfm(string,Color[],int,int,Func<Color,Color>)`

[line 1380](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1380)

A colour PFM file (little-endian floats, bottom row first, as Unity's pixels come), each pixel through value.

### method `ReDefinition.Probe.LightProbe.WriteShotData(string,RtCamera,RenderTexture)`

[line 1398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1398)

The camera, the sea's sphere and the lights as the raytracing was given them for a
shot, world space, JSON.

### method `ReDefinition.Probe.LightProbe.Read(RenderTexture)`

[line 1446](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1446)

A render texture's pixels read back to the CPU as linear floats.

### method `ReDefinition.Probe.LightProbe.Set(ReDefinitionAddon,RaytracingMode,float,float)`

[line 1459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1459)

The raytracing's mode, moonlight and night light in per cent applied as the settings window would.

### method `ReDefinition.Probe.LightProbe.GroundAlbedo(ReDefinitionAddon,float)`

[line 1473](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1473)

From above: for terrain quads of the main body in view, the albedo the G-buffer
holds at each one's middle (what the terrain shader drew) beside the one the rays
take for it -- its material's colour plus its vertex colours times the factor
(RtTerrainColour) -- in Unity's colour space.

### method `ReDefinition.Probe.LightProbe.Triple(double,double,double)`

[line 1561](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1561)

Three values for the log, three decimals, comma-separated.

### method `ReDefinition.Probe.LightProbe.Shot(string,string)`

[line 1569](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1569)

Settled for the denoiser, the passes' GPU time averaged meanwhile, then the
finished frame.

### method `ReDefinition.Probe.LightProbe.WarpToMoonNight(Action<bool>)`

[line 1602](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1602)

Time warp until the sun is under the pad's horizon and the Mun high over it.

### method `ReDefinition.Probe.LightProbe.Elevation(Vector3d,Vector3d)`

[line 1640](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/LightProbe.cs#L1640)

The degrees towards stands over the plane up is normal to, whole, for the log.

