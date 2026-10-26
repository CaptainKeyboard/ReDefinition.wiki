# src/Raytracing/Ksp/EveCloudMoonlight.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs)

## class `ReDefinition.Raytracing.EveCloudMoonlight`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L28)

A moon's light on EVE's clouds, while the raytracing lights the ground with it
(RtReflectors). Where Scatterer integrates EVE's clouds it puts in shaders of its own
for them. It sets their light each frame (SkyNode.UpdateEVECloudMaterials, in its
OnPreRender), the main sun's alone. A postfix sets it anew for the body the camera is
at.

The raymarched layers (Scatterer-EVE/RaymarchCloud) take one directional light,
\_Sun\_WorldSunDir and \_sunColor. As the sun sets the moon's light is added
at each cloud by its own place (EveCloudRelight), the sun staying their light, until
the sun reaches none of them in view. Then that light turns to the moon, and back as
the sun rises. By day it is the sun's as before. Where the light per pixel cannot
run, the one light turns from the sun to the moon for all clouds together, by the
layers' heights (CloudLightBlend). Light2D carries the 2D layers.

The moon's light is the raytracing's moons' together (RtReflectors.Combined), in units
of the sunlight, at CloudShare of it, times the brightness of the sun's colour
Scatterer sets on the material. Without Scatterer, EVE's own
clouds take the sun's direction alone, without a colour to dim: nothing here then.

### constant `ReDefinition.Raytracing.EveCloudMoonlight.HarmonyId`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L32)

The Harmony id; the 2D cloud shader's keywords for its secondary lights; the cloud shaders' properties:
the raymarched layers' one light, the 2D layers' sun colour and secondary lights, the layers' radii.

### constant `ReDefinition.Raytracing.EveCloudMoonlight.Keyword`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L33)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.EveCloudMoonlight.KeywordOff`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.SunDirId`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.SunColourId`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.CloudSunColourId`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.SourcesId`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.ColoursId`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.InnerId`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.OuterId`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.bodyNameField, handlerField, layersField, flatField, raymarchedField, probeField, atlasField`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L44)

Scatterer's members read (InstallHook), and whether a failure inside Scatterer was logged.

### field `ReDefinition.Raytracing.EveCloudMoonlight.scattererInstance`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.warned`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.lit2D`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L49)

The 2D materials whose secondary lights this class turned on, to turn off again.

### field `ReDefinition.Raytracing.EveCloudMoonlight.raymarched`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.flat`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.sunDir, moonDir, lightDir`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.state`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.lastReach`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L54)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.EveCloudMoonlight.CloudShare`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L62)

The share of the raytracing's moonlight the clouds take. EVE's clouds answer their
light far more brightly than the raytraced ground does. From 14 km over the pad,
the clouds came out 17 times as bright as the land under them in the sun and 49
times in the full Mun's light. That is the light probe of 2026-10-23: the brightest clouds
against the land's median, linear. The player found them too bright at night.
At this share they stand to the land as in the sun.

### field `ReDefinition.Raytracing.EveCloudMoonlight.HeldOff`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L65)

For the light probe: the clouds in the sun's light alone, as without this, to compare.

### method `ReDefinition.Raytracing.EveCloudMoonlight.Describe`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L68)

The light last set, for the probe's log.

### method `ReDefinition.Raytracing.EveCloudMoonlight.InstallHook`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L75)

From the addon's Awake, before any scene has clouds.

### method `ReDefinition.Raytracing.EveCloudMoonlight.AfterUpdate(object)`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L112)

Runs inside Scatterer: nothing may escape.

### method `ReDefinition.Raytracing.EveCloudMoonlight.Apply(object)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L129)

After Scatterer set the clouds' light for the body of `skyNode`: the moon's light set for the body the camera
is at, and taken back from another body's 2D layers.

### method `ReDefinition.Raytracing.EveCloudMoonlight.LightPerPixel(CelestialBody,CelestialBody,Vector3d,Vector3d,Vector3,Color,Color,double,double)`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L222)

With the moon's light per pixel (EveCloudRelight), the sun stays the raymarched
layers' light as Scatterer set it, each cloud in its own sunset. The moon's light
is added at each cloud by its own place, from the dusk on and while the moon reaches
a cloud in view. Once the sun reaches none of them, the layers' light turns to the
moon and the per-pixel light gives way, over CloudLightBlend.HandoffWindow.

### field `ReDefinition.Raytracing.EveCloudMoonlight.ProbeHandoff`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L253)

For the light probe: the moon's share of the clouds' one light with the light per
pixel, forced; below 0 as the sun's place gives it.

### field `ReDefinition.Raytracing.EveCloudMoonlight.ProbeShare`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L256)

The same for the share of the moon's light added per pixel.

### method `ReDefinition.Raytracing.EveCloudMoonlight.Collect(string)`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L261)

The body's cloud materials Scatterer keeps, into raymarched and flat; false where
it keeps none. EVE's light volume is filled with the same material as the raymarched
layers' (LightVolume.Update, its passes 4 to 7).

### method `ReDefinition.Raytracing.EveCloudMoonlight.Light2D(bool,CelestialBody,CelestialBody,Color)`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L292)

The moon as the 2D layers' second light, or off again where this class turned it on.
The 2D layers, which show from orbit (Scatterer-EVE/Cloud), take up to four lights
beside the sun, as Scatterer sets a secondary sun's (ProlandManager.UpdateSecondarySuns).
The moon goes in the first row, its position relative to the planet, its colour times its
strength. They take it from the brightest moon's place, only where Scatterer has its
secondary lights off on that material, which then are this class's to turn on and off.

### field `ReDefinition.Raytracing.EveCloudMoonlight.stateKind`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L328)

The kind of the cloud light. Kind 0 is the sun's alone, 1 from the sun to the moon, 2 the moon's
alone. With the light per pixel, 3 is the sun's with the moon's per pixel, and 4 from the sun
to the moon while the per-pixel light gives way.

### field `ReDefinition.Raytracing.EveCloudMoonlight.stateMoon`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L329)

(with the comment of the run above)

### method `ReDefinition.Raytracing.EveCloudMoonlight.Report(int,CelestialBody)`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L332)

Notes the cloud light's kind (stateKind) for Describe and logs it when kind or moon change.

### method `ReDefinition.Raytracing.EveCloudMoonlight.Luminance(Color)`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L345)

Rec. 709 luminance of a linear colour.

