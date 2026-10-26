# src/Probe/ShotVariant.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs)

### class `ReDefinition.Probe.ShotVariant`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L29)

-redefinitionProbeShotVariant &lt;name&gt;: the probe's flight with one thing changed,
from 5 s into it, and its shot (-redefinitionProbeShot) to compare with one
without the change, "none", at the same place and moment
(docs/development/performance-findings.md). Only for that run.
cascades2      two shadow cascades instead of the quality level's
cascades1Low   one cascade at low resolution, the shadow distance kept
distanceHalf   the shadow distance halved
shadowsMinimal one cascade, 200 m, low resolution: where only the raytracing
shades the sun, and where the shadow maps still show
noDeferredAo   Deferred's ambient occlusion command buffers taken off the cameras
noTufxAo       TUFX's ambient occlusion switched off in its volumes' profiles
portraitLayers the crew portraits' cameras drawing only the layers their
interiors and kerbals are on, in place of every layer
portraitShadows the shadow distance 10 m while a crew portrait renders
noSun          KSP's sun lights at intensity 0
noLocalLights  every point and spot light off, each logged
detailAsDiffuse KSP/Scenery/Diffuse Detail drawn with KSP/Scenery/Diffuse
flagProbes     the renderers named flag set to blend the light probes
noFlags        the renderers named flag hidden

### method `ReDefinition.Probe.ShotVariant.Apply`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L32)

The variant the switch names, changed once in the flight, then two seconds to settle.

### method `ReDefinition.Probe.ShotVariant.Change(string)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L52)

Makes the named change and says what it did, for the log.

### method `ReDefinition.Probe.ShotVariant.PortraitLayers`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L108)

The layers the renderers under the vessel's internal spaces and the IVA kerbals
are on, and those cameras' masks set to them.

### field `ReDefinition.Probe.ShotVariant.heldDistance`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L134)

The shadow distance held while a portrait renders with 10 m; -1 while none does.

### method `ReDefinition.Probe.ShotVariant.IsPortrait(Camera)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L137)

Whether a camera is one of the crew portraits' (pilotCamera...).

### method `ReDefinition.Probe.ShotVariant.SunOff(Camera)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L144)

KSP's sun lights (Sun.sunLight, the scaled space's and the IVA's), which KSP and
Parallax set again every frame: what of a surface's light is the sun's.

### method `ReDefinition.Probe.ShotVariant.LocalLightsOff`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L153)

Every point and spot light switched off, each logged with its distance from the
camera: what of a surface's light is theirs.

### method `ReDefinition.Probe.ShotVariant.DetailAsDiffuse`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L175)

The materials on KSP/Scenery/Diffuse Detail, each logged with its shader's passes,
drawn with KSP/Scenery/Diffuse instead, their textures kept: what of their light
is that shader's.

### method `ReDefinition.Probe.ShotVariant.FlagProbes`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L199)

The renderers named Flag, each logged with how it takes its ambient light, then
set to blend the light probes as the scene around them does.

### method `ReDefinition.Probe.ShotVariant.ShortShadows(Camera)`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L217)

Camera.onPreCull for portraitShadows: a portrait's camera renders with a shadow distance of 10 m.

### method `ReDefinition.Probe.ShotVariant.ShadowsBack(Camera)`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L225)

Camera.onPostRender for portraitShadows: the held shadow distance back after the portrait.

### method `ReDefinition.Probe.ShotVariant.RemoveBuffers(string)`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L233)

Takes every command buffer whose name holds the keyword off every camera in a scene; how many.

### method `ReDefinition.Probe.ShotVariant.TufxAmbientOcclusionOff`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L253)

Unity's post-processing stack, as TUFX loads it: each PostProcessVolume's
profile holds its effects' settings, AmbientOcclusion among them, each with an
"enabled" parameter whose value switches it.

### method `ReDefinition.Probe.ShotVariant.Read(object,string)`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ShotVariant.cs#L281)

A field's or unindexed property's value by name, public or not; null where there is none.

