# src/Raytracing/Ksp/EveCloudRelight.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs)

### class `ReDefinition.Raytracing.EveCloudRelight`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L37)

The moon's light on EVE's raymarched clouds per pixel, as a second sun with the moon's
values, while the sun sets and the clouds still in its light keep it: Scatterer's
raymarching shader lights the clouds with one light, the sun's, and shades each cloud by
the planet's shadow at its place, so that the clouds still in the sunset are lit by it and
the others dark. Right after EVE has reconstructed a camera's clouds for the frame (its
command buffer at AfterForwardOpaque, which DeferredRaymarchedVolumetricCloudsRenderer
.OnPreRender adds), a command buffer of this class adds the moon's light at each pixel's
cloud into a copy of EVE's buffer (ReDefinitionCloudMoonlight.shader) and binds the copy
where EVE bound its own (colorBuffer, scattererReconstructedCloud): EVE's composite,
Scatterer's sky and the upscaler's cloud masks read it this frame, EVE's history stays its
own. No cloud is drawn a second time. EveCloudMoonlight says when and with what light
(Light), and turns the clouds' one light to the moon once the sun reaches none of them in
view, as this light gives way.

Read from EVE (Atmosphere.dll 3.2.2, decompiled; its renderer's source on GitHub,
LGhassen/EnvironmentalVisualEnhancements): the renderer's targetCamera,
renderingEnabled, reflectionProbeCamera, volumesAdded, useFlipUpscalingBuffer (the
history EVE writes this frame, flipped in OnPostRender) and the histories historyRT
(colour, rgb premultiplied light, a the transmittance) and historyDistanceRT (the
distance to the clouds' weighted point in hundreds of metres), indexed by
HistoryManager[flip, right eye, cubemap face]; a volume's RaymarchedCloudMaterial,
which carries Scatterer's atmosphere (SkyNode.InitPostprocessMaterialUniforms) and EVE's
phase functions and colour, and its radii. Only on cameras that are no reflection probe,
in mono.

### constant `ReDefinition.Raytracing.EveCloudRelight.HarmonyId`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L40)

The Harmony id, EVE's renderer and volume types, and the camera event EVE's command buffer runs at.

### constant `ReDefinition.Raytracing.EveCloudRelight.RendererType`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L41)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.EveCloudRelight.VolumeType`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L42)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.EveCloudRelight.Event`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L43)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.EveCloudRelight.DefaultDirectGain`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L51)

The per-pixel light's strength against the light the raymarching gives the clouds in
the moon's light, its direct light's and its sky's: the probe's calibration
(LightProbe, CloudCalibration) at night, the raymarching's moonlight fitted by the
two on the same clouds, in red, green and blue. 2026-10-23, the Mun at 41 degrees
over the pad: the direct light alone matches it within 3 per cent in each colour at
2.284; the sky's light took a weight below 0 in the fit, so it is left out (0).

### constant `ReDefinition.Raytracing.EveCloudRelight.DefaultSkyGain`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.DirectGain`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SkyGain`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.HeldOff`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L57)

For the light probe: the clouds without this light.

### field `ReDefinition.Raytracing.EveCloudRelight.DebugMode`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L63)

-redefinitionCloudRelightDebug 1: each pixel's cloud point green inside the layer's
shell, red outside it, blue without a distance; 2: the moon's direct light alone; 3
its sky's; 4 to 7 the parts of the light (ReDefinitionCloudMoonlight.shader). The
probe sets it too.

### field `ReDefinition.Raytracing.EveCloudRelight.LastMoonLight, LastCloudColour`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L67)

The colours last handed to the shader, for the probe's log: the moon's light, the
clouds' colour, EVE's skylight multiplier times Scatterer's exposure.

### field `ReDefinition.Raytracing.EveCloudRelight.LastSkyScale`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.ProbeAlways`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L72)

For the probe's calibration: the copy made even where no light is to be added, so
that EVE's own buffer can be read.

### field `ReDefinition.Raytracing.EveCloudRelight.ColourBufferId`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L76)

The buffers EVE binds its reconstructed clouds as, which get the copy, and the shader's inputs
(ReDefinitionCloudMoonlight.shader).

### field `ReDefinition.Raytracing.EveCloudRelight.ReconstructedId`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L77)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.DistanceId`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.InvProjectionId`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L79)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.CameraToWorldId`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L80)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.CameraId`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MoonId`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L82)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MoonColourId`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L83)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.HeightsId`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L84)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.BetaRId`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L85)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.BetaMExId`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L86)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.DirectPhaseId`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L87)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MultiplePhaseId`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L88)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.AtlasId`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L89)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.TransmittanceRectId`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L90)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.AtlasSizesId`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L91)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MapId`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L92)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MapRow0Id`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L93)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MapRow1Id`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L94)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MapRow2Id`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L95)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MapFadesId`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L96)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.DebugId`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L97)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SkyColourId`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L98)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.IrradianceRectId`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L99)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SkySizeId`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L100)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SphereCenterId`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L103)

On Scatterer's and EVE's material.

### field `ReDefinition.Raytracing.EveCloudRelight.RgId`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L104)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.RtId`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L105)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.HrId`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L106)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.HmId`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L107)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.BetaRSourceId`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L108)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.BetaMExSourceId`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L109)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.TransmittanceSourceId`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L110)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.AtlasDimensionsId`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L111)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.TransmittanceWId`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.TransmittanceHId`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L113)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.CloudColourId`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L114)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.DirectSourceId`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L115)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MultipleSourceId`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L116)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SkylightId`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L117)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SkylightTintId`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L118)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.ExposureId`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L119)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.IrradianceSourceId`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L120)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SkyWId`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SkyHId`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L122)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.readCamera`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L126)

Compiled getters of EVE's members (InstallHook); whether the hooks are in, whether a failure turned the light
per pixel off for the session, whether it was logged; the material of ReDefinitionCloudMoonlight.shader.

### field `ReDefinition.Raytracing.EveCloudRelight.readRendering, readProbe, readFlip`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L127)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.readVolumes`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L128)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.readColour, readDistance`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L129)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.readMaterial`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L130)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.readInner, readOuter`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L131)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.installed, failed, warned`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L132)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.material`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L133)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.body`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L138)

What EveCloudMoonlight asked for this frame: the body, from its centre towards the
moon, the moon's light on the clouds and its strength; none where `requested` is
older than the frame before.

### field `ReDefinition.Raytracing.EveCloudRelight.Atlas`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L142)

Scatterer's atmosphere atlas of that body (SkyNode.atmosphereAtlas), which
EveCloudMoonlight reads: the cloud materials' shader does not declare it, so a
material does not give it back.

### field `ReDefinition.Raytracing.EveCloudRelight.towardsMoon`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L143)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.moonLight`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L144)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.strength`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L145)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.requested`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L146)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.missed`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L148)

Frames asked for in a row in which the light could not be added.

### class `ReDefinition.Raytracing.EveCloudRelight.PerCamera`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L151)

A camera's pass: its own command buffer and copy, made once.

### field `ReDefinition.Raytracing.EveCloudRelight.PerCamera.Command`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L155)

The command buffer and the copy it fills; EVE's buffer copied this frame; the camera; whether the command
buffer is on the camera; whether the camera was logged; the frame it was last prepared in.

### field `ReDefinition.Raytracing.EveCloudRelight.PerCamera.Target`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L156)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.PerCamera.Source`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L157)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.PerCamera.Camera`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L158)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.PerCamera.Attached`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L159)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.PerCamera.Logged`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L160)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.PerCamera.Frame`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L161)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.cameras`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L165)

By camera instance id: each camera's command buffer and copy.

### property `ReDefinition.Raytracing.EveCloudRelight.Ready`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L170)

Whether the light can be added per pixel: the hooks in, the shader there, and not
asked for in vain for some frames. The shader is loaded the first time this is asked,
in a scene, where the bundle is open.

### field `ReDefinition.Raytracing.EveCloudRelight.shaderTried`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L201)

Whether loading the shader was tried, and the frame the light per pixel paused in (-1: not paused).

### field `ReDefinition.Raytracing.EveCloudRelight.missedSince`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L202)

(with the comment of the run above)

### method `ReDefinition.Raytracing.EveCloudRelight.Light(CelestialBody,Vector3,Color,float)`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L206)

The moon's light for this frame's clouds over `main`: from the planet's centre
towards the moon, its light as the clouds take it, and the share of it added per pixel.

### method `ReDefinition.Raytracing.EveCloudRelight.Describe`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L216)

For the probe's log.

### method `ReDefinition.Raytracing.EveCloudRelight.DebugArgument`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L226)

The number after -redefinitionCloudRelightDebug on the command line; 0 without it.

### method `ReDefinition.Raytracing.EveCloudRelight.InstallHook`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L237)

From the addon's Awake, before any clouds render.

### method `ReDefinition.Raytracing.EveCloudRelight.History(FieldInfo)`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L281)

A getter of one of the renderer's histories at [flip, left eye or mono, face 0].

### method `ReDefinition.Raytracing.EveCloudRelight.AfterPreRender(object)`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L294)

Runs inside EVE, after it added its command buffer for the camera: nothing may escape.

### method `ReDefinition.Raytracing.EveCloudRelight.Unprepared(Camera)`

[line 316](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L316)

Every camera before it renders: where this frame's light was not prepared for it --
EVE renders no clouds there this frame, or its renderer was turned off before its
OnPostRender took ours off -- our command buffer off, so that it never binds a copy of
an older frame. Whether Unity calls this before or after EVE's OnPreRender, a command
buffer prepared this frame stays and one from before goes.

### method `ReDefinition.Raytracing.EveCloudRelight.BeforePostRender(object)`

[line 326](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L326)

Before EVE takes its command buffer off the camera: ours off too.

### method `ReDefinition.Raytracing.EveCloudRelight.Prepare(object)`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L345)

For one camera of EVE's renderer, after it set up its clouds: where the light was asked for this frame and all
inputs are there, the copy sized to EVE's buffer, the command buffer filled with the moon's light, the
atmosphere and the rays' cloud map, and attached once; otherwise a missed frame.

### field `ReDefinition.Raytracing.EveCloudRelight.missesLogged`

[line 467](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L467)

A frame in which the light could not be added, and why: each reason logged the
first time it comes.

### method `ReDefinition.Raytracing.EveCloudRelight.Miss(string)`

[line 470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L470)

Counts a missed frame towards the pause in Ready and logs its reason once by its first 24 characters.

### method `ReDefinition.Raytracing.EveCloudRelight.For(Camera)`

[line 478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L478)

The camera's state, made with its command buffer the first time; a new camera sweeps the gone ones first.

### field `ReDefinition.Raytracing.EveCloudRelight.gone`

[line 489](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L489)

The cameras gone since, with their targets.

### method `ReDefinition.Raytracing.EveCloudRelight.Sweep`

[line 492](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L492)

Drops the cameras that are gone, releasing their command buffers and copies.

### method `ReDefinition.Raytracing.EveCloudRelight.MeanColour(Camera,Color,Color)`

[line 515](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L515)

For the probe's calibration: the mean light over the frame of EVE's clouds as EVE
reconstructed them and of the copy (with DebugMode 2 or 3 the one light alone), of the
camera's last frame with this pass; false where there was none this frame or the one
before.

### method `ReDefinition.Raytracing.EveCloudRelight.Mean(RenderTexture)`

[line 528](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L528)

The mean red, green and blue of a render texture, read back on the CPU: for the probe only, as it stalls.

