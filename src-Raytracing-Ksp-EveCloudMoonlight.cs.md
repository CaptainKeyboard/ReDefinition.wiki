# src/Raytracing/Ksp/EveCloudMoonlight.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs)

### class `ReDefinition.Raytracing.EveCloudMoonlight`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L35)

A moon's light on EVE's clouds, while the raytracing lights the ground with it
(RtReflectors). Where Scatterer integrates EVE's clouds it puts in shaders of its own
for them and sets their light each frame (SkyNode.UpdateEVECloudMaterials, in its
OnPreRender), the main sun's alone; a postfix sets it anew for the body the camera is
at:

- The raymarched layers (Scatterer-EVE/RaymarchCloud) take one directional light,
\_Sun\_WorldSunDir and \_sunColor; EVE's light volume is filled with the same material
(LightVolume.Update, its passes 4 to 7). As the sun sets the moon's light is added
at each cloud by its own place (EveCloudRelight), the sun staying their light, until
the sun reaches none of them in view; then that light turns to the moon, and back as
the sun rises; by day it is the sun's as before. Where the light per pixel cannot
run, the one light turns from the sun to the moon for all clouds together, by the
layers' heights (CloudLightBlend).
- The 2D layers, which show from orbit (Scatterer-EVE/Cloud), take up to four lights
beside the sun, as Scatterer sets a secondary sun's (ProlandManager
.UpdateSecondarySuns): the moon in the first row, its position relative to the
planet, its colour times its strength. Only where Scatterer has its secondary
lights off on that material, which then are this class's to turn on and off.

The moon's light is the raytracing's moons' together (RtReflectors.Combined), in units
of the sunlight, at CloudShare of it, times the brightness of the sun's colour
Scatterer sets on the material; the 2D layers take it from the brightest moon's
place. Without Scatterer, EVE's own
clouds take the sun's direction alone, without a colour to dim: nothing here then.

### constant `ReDefinition.Raytracing.EveCloudMoonlight.HarmonyId`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L39)

The Harmony id; the 2D cloud shader's keywords for its secondary lights; the cloud shaders' properties:
the raymarched layers' one light, the 2D layers' sun colour and secondary lights, the layers' radii.

### constant `ReDefinition.Raytracing.EveCloudMoonlight.Keyword`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L40)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.EveCloudMoonlight.KeywordOff`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.SunDirId`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.SunColourId`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.CloudSunColourId`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.SourcesId`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.ColoursId`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.InnerId`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.OuterId`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.bodyNameField, handlerField, layersField, flatField, raymarchedField, probeField, atlasField`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L51)

Scatterer's members read (InstallHook), and whether a failure inside Scatterer was logged.

### field `ReDefinition.Raytracing.EveCloudMoonlight.scattererInstance`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.warned`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.lit2D`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L56)

The 2D materials whose secondary lights this class turned on, to turn off again.

### field `ReDefinition.Raytracing.EveCloudMoonlight.raymarched`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.flat`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.sunDir, moonDir, lightDir`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.state`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudMoonlight.lastReach`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L61)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.EveCloudMoonlight.CloudShare`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L69)

The share of the raytracing's moonlight the clouds take. EVE's clouds answer their
light far more brightly than the raytraced ground does: from 14 km over the pad,
the clouds came out 17 times as bright as the land under them in the sun and 49
times in the full Mun's light (light probe, 2026-10-23, the brightest clouds
against the land's median, linear), and the player found them too bright at night.
At this share they stand to the land as in the sun.

### field `ReDefinition.Raytracing.EveCloudMoonlight.HeldOff`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L72)

For the light probe: the clouds in the sun's light alone, as without this, to compare.

### method `ReDefinition.Raytracing.EveCloudMoonlight.Describe`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L75)

The light last set, for the probe's log.

### method `ReDefinition.Raytracing.EveCloudMoonlight.InstallHook`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L82)

From the addon's Awake, before any scene has clouds.

### method `ReDefinition.Raytracing.EveCloudMoonlight.AfterUpdate(object)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L119)

Runs inside Scatterer: nothing may escape.

### method `ReDefinition.Raytracing.EveCloudMoonlight.Apply(object)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L136)

After Scatterer set the clouds' light for the body of `skyNode`: the moon's light set for the body the camera
is at, and taken back from another body's 2D layers.

### method `ReDefinition.Raytracing.EveCloudMoonlight.LightPerPixel(CelestialBody,CelestialBody,Vector3d,Vector3d,Vector3,Color,Color,double,double)`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L229)

With the moon's light per pixel (EveCloudRelight): the sun stays the raymarched
layers' light as Scatterer set it, each cloud in its own sunset, and the moon's light
is added at each cloud by its own place, from the dusk on and while the moon reaches
a cloud in view. Once the sun reaches none of them, the layers' light turns to the
moon and the per-pixel light gives way, over CloudLightBlend.HandoffWindow.

### field `ReDefinition.Raytracing.EveCloudMoonlight.ProbeHandoff`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L260)

For the light probe: the moon's share of the clouds' one light with the light per
pixel, forced; below 0 as the sun's place gives it.

### field `ReDefinition.Raytracing.EveCloudMoonlight.ProbeShare`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L263)

The same for the share of the moon's light added per pixel.

### method `ReDefinition.Raytracing.EveCloudMoonlight.Collect(string)`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L267)

The body's cloud materials Scatterer keeps, into raymarched and flat; false where
it keeps none.

### method `ReDefinition.Raytracing.EveCloudMoonlight.Light2D(bool,CelestialBody,CelestialBody,Color)`

[line 293](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L293)

The moon as the 2D layers' second light, or off again where this class turned it on.

### field `ReDefinition.Raytracing.EveCloudMoonlight.stateKind`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L329)

0 the sun's alone, 1 from the sun to the moon, 2 the moon's alone; with the light
per pixel 3 the sun's with the moon's per pixel, 4 from the sun to the moon while
the per-pixel light gives way.

### field `ReDefinition.Raytracing.EveCloudMoonlight.stateMoon`

[line 330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L330)

(with the comment of the run above)

### method `ReDefinition.Raytracing.EveCloudMoonlight.Report(int,CelestialBody)`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L333)

Notes the cloud light's kind (stateKind) for Describe and logs it when kind or moon change.

### method `ReDefinition.Raytracing.EveCloudMoonlight.Luminance(Color)`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudMoonlight.cs#L346)

Rec. 709 luminance of a linear colour.

