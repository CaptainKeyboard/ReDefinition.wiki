# src/Raytracing/Ksp/RtEveClouds.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs)

## class `ReDefinition.Raytracing.RtEveClouds`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L25)

EVE's cloud layer over the main body, for the rays (RtCommon.hlsli: CloudTransmittance,
CloudOverSky). The moons' light, the sun's and the moons' discs on the water and the
sun's light at the rays' hits are darkened under it as EVE darkens the sun's light on
the frame. Rays that escape the scene see it. Read from EVE (Blackrack's, with the
raymarched volumetric layer; its assembly decompiled, 1.12 builds of 2026-10):
GenericEVEManager&lt;CloudsObject&gt;.ObjectList (static, not public) holds the loaded
bodies' layers. A CloudsObject has Body, Layer2D (Clouds2D) and LayerRaymarchedVolume
(CloudsRaymarchedVolume). The volume's material carries the maps (CloudCoverage,
CloudType, DensityCurve, their alpha masks) and radii, its CloudRotationMatrix the
world-to-map transform EVE sets each frame, its CurrentTimeFade\* the fades. The 2D
layer's ScreenSpaceShadowMaterial carries the shadow's sphere (\_Radius), strength
(\_ShadowFactor, \_Color's alpha), colour and fades (cloudTimeFadeDensity, mapViewFade).
The maps go into one texture of ours (ReDefinitionRtClouds.shader), packed again every
few seconds and when they change. Nothing without EVE or its volumetric layer; another
build of it turns this off with one warning.

### constant `ReDefinition.Raytracing.RtEveClouds.Width, Height`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L29)

4096 by 2048, two bytes a texel (16 MB): at 2048 by 1024 the layer's fine structure averaged out and the
shadow came out 0.62 where EVE's own is 0.76 (measured at sea, 2026-10-13).

### constant `ReDefinition.Raytracing.RtEveClouds.RepackSeconds`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.ProbeMode`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L33)

-redefinitionProbeCloudValue 1, 2, 3: with the probe's cloud check, the rays write
the map's u, v or coverage (RtCommon.hlsli, CloudProbeValue); the brightness 1 else.

### field `ReDefinition.Raytracing.RtEveClouds.TimeFadeDensityId`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.MapViewFadeId`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L35)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtEveClouds.ProbeArgument`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L38)

The value of -redefinitionProbeCloudValue as the rays take it: 10 plus the mode, 1 without it.

### field `ReDefinition.Raytracing.RtEveClouds.failed, resolved`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L48)

Whether reading EVE threw (the clouds are then left out) and whether its members were looked up; EVE's cloud
objects list and the properties read from its cloud objects, volumes and 2D layers.

### field `ReDefinition.Raytracing.RtEveClouds.objectList`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.bodyName, layer2D, volume, volumeEnabled, rotation, fadeCoverage, fadeDensity, scaledFade, volumeMaterial, inner, outer, shadowMaterial, scaled2D, coverageMap, typeMap`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.curves, wrapperType, wrapperMask`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L55)

The volume's density curve (private), and a TextureWrapper's texture, type and alpha
mask: the maps are not properties of EVE's raymarching shader, so its material does
not give them back.

### field `ReDefinition.Raytracing.RtEveClouds.wrapperTexture`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.readEnabled, readScaled2D`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L59)

The value-typed members read every frame, through compiled getters: a
PropertyInfo's GetValue boxes each (CompiledGetter).

### field `ReDefinition.Raytracing.RtEveClouds.readRotation`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.readInner, readOuter, readFadeCoverage, readFadeDensity, readScaledFade`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L61)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.namedBody`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L64)

The body whose name was read last, and its name: Object.name is a new string
each time it is read.

### field `ReDefinition.Raytracing.RtEveClouds.bodyNameOf`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.packed`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.packedHandle`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.pack`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.packedCoverage`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.packedRadius, packedAt`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.loggedBody`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L71)

(with the comment of the run above)

### property `ReDefinition.Raytracing.RtEveClouds.Texture`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L74)

The packed map's native texture, for the packet; zero for none.

### method `ReDefinition.Raytracing.RtEveClouds.Fill(float[],CelestialBody,Vector3)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L78)

The packet's cloud constants (Raytracing.h, RtFramePacket.clouds) for the body's
layer, relative to `camera`; false and all 0 where there is none.

### method `ReDefinition.Raytracing.RtEveClouds.Resolve`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L96)

EVE's members looked up once; false without EVE, with another build of it, or where one is missing.

### method `ReDefinition.Raytracing.RtEveClouds.FillFrom(float[],CelestialBody,Vector3)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L156)

Fill's work: the first of the body's cloud objects with an enabled volume and a 2D layer out of scaled space,
packed and turned into the packet's constants; false and a logged reason where none is.

### field `ReDefinition.Raytracing.RtEveClouds.whyLogged, whyBody`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L260)

What the last "no clouds" line said, for which body and with how many cloud objects, and whether one was
logged: the line comes again only when one of them changes.

### field `ReDefinition.Raytracing.RtEveClouds.whyCount`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L261)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.whyAny`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L262)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtEveClouds.Pack(object,float,float,float)`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L266)

The maps packed at the shadow's height, when they or the height change and every
few seconds (the coverage map is loaded on demand).

### method `ReDefinition.Raytracing.RtEveClouds.Mask(object,string,string)`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L309)

A map's alpha mask as EVE's TextureWrapper.SetAlphaMask sets it: where its type is
an alpha map, the channel its alphaMask names (ALPHAMAP\_R..A); otherwise none.

### property `ReDefinition.Raytracing.RtEveClouds.Last`

[line 327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L327)

The last layer filled, for the probe's check (EvePrediction) and the moon's light on
the clouds (EveCloudRelight).

### property `ReDefinition.Raytracing.RtEveClouds.PackedMap`

[line 331](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L331)

The packed map of the layer filled in the last frame or the one before, for the
moon's light on the clouds; null for none.

### property `ReDefinition.Raytracing.RtEveClouds.MapFromCentre`

[line 334](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L334)

From the planet's centre, world axes, to the packed map's direction.

### property `ReDefinition.Raytracing.RtEveClouds.MapFades`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L337)

The layer's coverage fade, density fade and its other fades together, as the rays take them.

### field `ReDefinition.Raytracing.RtEveClouds.filledFrame`

[line 340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L340)

The frame Fill last filled a layer in.

### property `ReDefinition.Raytracing.RtEveClouds.FilledFrame`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L343)

The frame the layer was last filled in, for the log.

### field `ReDefinition.Raytracing.RtEveClouds.lastLayer`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L346)

The last layer filled, its shadow's radius and its body's centre, for the probe's checks; EVE's
SampleCoverage, looked up on first use.

### field `ReDefinition.Raytracing.RtEveClouds.lastRadius`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L347)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.lastCentre`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L348)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtEveClouds.sampleCoverage`

[line 349](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L349)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtEveClouds.EvePrediction(Vector3,Vector3,Color,float)`

[line 355](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L355)

What EVE's own code (CloudsRaymarchedVolume.SampleCoverage: coverage times the
density curve, CPU) gives where the light's ray from `world` towards the sun leaves
the shadow's sphere. It is the transmittance and the shadow the rays take there
(RtCommon.hlsli, CloudTransmittance, its fades 1). It is -1 where there is no layer.

### method `ReDefinition.Raytracing.RtEveClouds.DensityAt(Vector3)`

[line 376](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L376)

For the probe: EVE's own density of the last layer filled at a world point
(CloudsRaymarchedVolume.SampleCoverage, CPU), 0 to 1; -1 where there is none.

### method `ReDefinition.Raytracing.RtEveClouds.Shell(float,float)`

[line 387](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L387)

The layer's shell, from the planet's centre, for the probe; false where none is filled.

### method `ReDefinition.Raytracing.RtEveClouds.EveRaw(Vector3,Vector3)`

[line 399](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L399)

For the probe: at the exit point towards the sun, EVE's density, its coverage and type
maps there (TextureWrapper.Sample), the map's direction, and our packed map's texel
at the same place as the CPU reads it.

### method `ReDefinition.Raytracing.RtEveClouds.MapCheck`

[line 446](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L446)

For the probe: EVE's coverage map against our packed map at random directions, as
packed and with v flipped; the mean differences.

### method `ReDefinition.Raytracing.RtEveClouds.None(float[])`

[line 475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L475)

No layer: the constants all 0, no texture.

### method `ReDefinition.Raytracing.RtEveClouds.Release`

[line 482](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtEveClouds.cs#L482)

Frees the packed map and its material; the next Fill packs anew.

