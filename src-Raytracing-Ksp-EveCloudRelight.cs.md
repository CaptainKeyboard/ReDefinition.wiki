# src/Raytracing/Ksp/EveCloudRelight.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs)

## class `ReDefinition.Raytracing.EveCloudRelight`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L27)

The moon's light on EVE's raymarched clouds per pixel, as a second sun with the moon's
values, while the sun sets and the clouds still in its light keep it. Scatterer's
raymarching shader lights the clouds with one light, the sun's. It shades each cloud by
the planet's shadow at its place, so that the clouds still in the sunset are lit by it and
the others dark. Right after EVE has reconstructed a camera's clouds for the frame (its
command buffer at AfterForwardOpaque, which DeferredRaymarchedVolumetricCloudsRenderer
.OnPreRender adds), a command buffer of this class adds the moon's light at each pixel's
cloud. It adds it into a copy of EVE's buffer (ReDefinitionCloudMoonlight.shader) and binds the copy
where EVE bound its own (colorBuffer, scattererReconstructedCloud). EVE's composite,
Scatterer's sky and the upscaler's cloud masks read it this frame, and EVE's history stays its
own. No cloud is drawn a second time. EveCloudMoonlight says when and with what light
(Light), and turns the clouds' one light to the moon once the sun reaches none of them in
view, as this light gives way. Only on cameras that are no reflection probe, in mono.
The compiled getters below read EVE's members.

### constant `ReDefinition.Raytracing.EveCloudRelight.HarmonyId`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L30)

The Harmony id, EVE's renderer and volume types, and the camera event EVE's command buffer runs at.

### constant `ReDefinition.Raytracing.EveCloudRelight.RendererType`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L31)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.EveCloudRelight.VolumeType`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L32)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.EveCloudRelight.Event`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L33)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.EveCloudRelight.DefaultDirectGain`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L41)

The per-pixel light's strength against the light the raymarching gives the clouds in
the moon's light, its direct light's and its sky's. It is the probe's calibration
(LightProbe, CloudCalibration) at night: the raymarching's moonlight fitted by the
two on the same clouds, in red, green and blue. Measured 2026-10-23 with the Mun at 41 degrees
over the pad: the direct light alone matches it within 3 per cent in each colour at
2.284. The sky's light took a weight below 0 in the fit, so it is left out (0).

### constant `ReDefinition.Raytracing.EveCloudRelight.DefaultSkyGain`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.DirectGain`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SkyGain`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.HeldOff`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L47)

For the light probe: the clouds without this light.

### field `ReDefinition.Raytracing.EveCloudRelight.DebugMode`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L53)

The value of -redefinitionCloudRelightDebug. With 1 each pixel's cloud point is green inside the
layer's shell, red outside it, blue without a distance. With 2 the image is the moon's direct
light alone, with 3 its sky's, with 4 to 7 the parts of the light (ReDefinitionCloudMoonlight.shader).
The probe sets it too.

### field `ReDefinition.Raytracing.EveCloudRelight.LastMoonLight, LastCloudColour`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L57)

The colours last handed to the shader, for the probe's log: the moon's light, the
clouds' colour, EVE's skylight multiplier times Scatterer's exposure.

### field `ReDefinition.Raytracing.EveCloudRelight.LastSkyScale`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.ProbeAlways`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L62)

For the probe's calibration: the copy made even where no light is to be added, so
that EVE's own buffer can be read.

### field `ReDefinition.Raytracing.EveCloudRelight.ColourBufferId`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L66)

The buffers EVE binds its reconstructed clouds as, which get the copy, and the shader's inputs
(ReDefinitionCloudMoonlight.shader).

### field `ReDefinition.Raytracing.EveCloudRelight.ReconstructedId`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.DistanceId`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.InvProjectionId`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.CameraToWorldId`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.CameraId`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MoonId`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MoonColourId`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.HeightsId`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L74)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.BetaRId`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L75)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.BetaMExId`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L76)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.DirectPhaseId`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L77)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MultiplePhaseId`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.AtlasId`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L79)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.TransmittanceRectId`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L80)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.AtlasSizesId`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MapId`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L82)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MapRow0Id`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L83)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MapRow1Id`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L84)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MapRow2Id`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L85)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MapFadesId`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L86)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.DebugId`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L87)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SkyColourId`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L88)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.IrradianceRectId`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L89)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SkySizeId`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L90)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SphereCenterId`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L93)

On Scatterer's and EVE's material.

### field `ReDefinition.Raytracing.EveCloudRelight.RgId`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L94)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.RtId`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L95)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.HrId`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L96)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.HmId`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L97)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.BetaRSourceId`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L98)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.BetaMExSourceId`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L99)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.TransmittanceSourceId`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L100)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.AtlasDimensionsId`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L101)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.TransmittanceWId`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.TransmittanceHId`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.CloudColourId`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L104)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.DirectSourceId`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L105)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.MultipleSourceId`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L106)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SkylightId`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L107)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SkylightTintId`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L108)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.ExposureId`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L109)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.IrradianceSourceId`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L110)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SkyWId`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L111)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.SkyHId`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.readCamera`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L116)

Compiled getters of EVE's members (InstallHook), read from Atmosphere.dll 3.2.2, decompiled
(its renderer's source on GitHub, LGhassen/EnvironmentalVisualEnhancements): the renderer's targetCamera.

### field `ReDefinition.Raytracing.EveCloudRelight.readRendering, readProbe, readFlip`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L119)

The renderer's renderingEnabled, reflectionProbeCamera and useFlipUpscalingBuffer (the
history EVE writes this frame, flipped in OnPostRender).

### field `ReDefinition.Raytracing.EveCloudRelight.readVolumes`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L121)

The renderer's volumesAdded.

### field `ReDefinition.Raytracing.EveCloudRelight.readColour, readDistance`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L125)

The histories historyRT (colour, rgb premultiplied light, a the transmittance) and historyDistanceRT
(the distance to the clouds' weighted point in hundreds of metres), indexed by
HistoryManager[flip, right eye, cubemap face].

### field `ReDefinition.Raytracing.EveCloudRelight.readMaterial`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L128)

A volume's RaymarchedCloudMaterial, which carries Scatterer's atmosphere
(SkyNode.InitPostprocessMaterialUniforms) and EVE's phase functions and colour.

### field `ReDefinition.Raytracing.EveCloudRelight.readInner, readOuter`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L130)

A volume's radii.

### field `ReDefinition.Raytracing.EveCloudRelight.installed, failed, warned`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L133)

Whether the hooks are in, whether a failure turned the light per pixel off for the session, whether it
was logged.

### field `ReDefinition.Raytracing.EveCloudRelight.material`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L135)

The material of ReDefinitionCloudMoonlight.shader.

### field `ReDefinition.Raytracing.EveCloudRelight.body`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L140)

What EveCloudMoonlight asked for this frame: the body, from its centre towards the
moon, the moon's light on the clouds and its strength; none where `requested` is
older than the frame before.

### field `ReDefinition.Raytracing.EveCloudRelight.Atlas`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L144)

Scatterer's atmosphere atlas of that body (SkyNode.atmosphereAtlas), which
EveCloudMoonlight reads: the cloud materials' shader does not declare it, so a
material does not give it back.

### field `ReDefinition.Raytracing.EveCloudRelight.towardsMoon`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L145)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.moonLight`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L146)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.strength`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L147)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.requested`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L148)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.missed`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L150)

Frames asked for in a row in which the light could not be added.

### field `ReDefinition.Raytracing.EveCloudRelight.PerCamera.Command`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L157)

The command buffer and the copy it fills; EVE's buffer copied this frame; the camera; whether the command
buffer is on the camera; whether the camera was logged; the frame it was last prepared in.

### field `ReDefinition.Raytracing.EveCloudRelight.PerCamera.Target`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L158)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.PerCamera.Source`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L159)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.PerCamera.Camera`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L160)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.PerCamera.Attached`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L161)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.PerCamera.Logged`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L162)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.PerCamera.Frame`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L163)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EveCloudRelight.cameras`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L167)

By camera instance id: each camera's command buffer and copy.

### property `ReDefinition.Raytracing.EveCloudRelight.Ready`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L172)

Whether the light can be added per pixel: the hooks in, the shader there, and not
asked for in vain for some frames. The shader is loaded the first time this is asked,
in a scene, where the bundle is open.

### field `ReDefinition.Raytracing.EveCloudRelight.shaderTried`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L203)

Whether loading the shader was tried, and the frame the light per pixel paused in (-1: not paused).

### field `ReDefinition.Raytracing.EveCloudRelight.missedSince`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L204)

(with the comment of the run above)

### method `ReDefinition.Raytracing.EveCloudRelight.Light(CelestialBody,Vector3,Color,float)`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L208)

The moon's light for this frame's clouds over `main`: from the planet's centre
towards the moon, its light as the clouds take it, and the share of it added per pixel.

### method `ReDefinition.Raytracing.EveCloudRelight.Describe`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L218)

For the probe's log.

### method `ReDefinition.Raytracing.EveCloudRelight.DebugArgument`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L228)

The number after -redefinitionCloudRelightDebug on the command line; 0 without it.

### method `ReDefinition.Raytracing.EveCloudRelight.InstallHook`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L239)

From the addon's Awake, before any clouds render.

### method `ReDefinition.Raytracing.EveCloudRelight.History(FieldInfo)`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L283)

A getter of one of the renderer's histories at [flip, left eye or mono, face 0].

### method `ReDefinition.Raytracing.EveCloudRelight.AfterPreRender(object)`

[line 296](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L296)

Runs inside EVE, after it added its command buffer for the camera: nothing may escape.

### method `ReDefinition.Raytracing.EveCloudRelight.Unprepared(Camera)`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L318)

Runs for every camera before it renders. Where this frame's light was not prepared for it, our
command buffer comes off, so that it never binds a copy of an older frame. That happens where
EVE renders no clouds there this frame, or where its renderer was turned off before its
OnPostRender took ours off. Whether Unity calls this before or after EVE's OnPreRender, a command
buffer prepared this frame stays and one from before goes.

### method `ReDefinition.Raytracing.EveCloudRelight.BeforePostRender(object)`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L328)

Before EVE takes its command buffer off the camera: ours off too.

### method `ReDefinition.Raytracing.EveCloudRelight.Prepare(object)`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L347)

Runs for one camera of EVE's renderer, after it set up its clouds. Where the light was asked for this frame
and all inputs are there, it sizes the copy to EVE's buffer. It fills the command buffer with the moon's light,
the atmosphere and the rays' cloud map, and attaches it once. Otherwise the frame counts as missed.

### field `ReDefinition.Raytracing.EveCloudRelight.missesLogged`

[line 469](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L469)

A frame in which the light could not be added, and why: each reason logged the
first time it comes.

### method `ReDefinition.Raytracing.EveCloudRelight.Miss(string)`

[line 472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L472)

Counts a missed frame towards the pause in Ready and logs its reason once by its first 24 characters.

### method `ReDefinition.Raytracing.EveCloudRelight.For(Camera)`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L480)

The camera's state, made with its command buffer the first time; a new camera sweeps the gone ones first.

### field `ReDefinition.Raytracing.EveCloudRelight.gone`

[line 491](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L491)

The cameras gone since, with their targets.

### method `ReDefinition.Raytracing.EveCloudRelight.Sweep`

[line 494](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L494)

Drops the cameras that are gone, releasing their command buffers and copies.

### method `ReDefinition.Raytracing.EveCloudRelight.MeanColour(Camera,Color,Color)`

[line 517](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L517)

For the probe's calibration. It gives the mean light over the frame of EVE's clouds as EVE
reconstructed them and of the copy (with DebugMode 2 or 3 the one light alone). It reads the
camera's last frame with this pass, and returns false where there was none this frame or the one
before.

### method `ReDefinition.Raytracing.EveCloudRelight.Mean(RenderTexture)`

[line 530](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L530)

The mean red, green and blue of a render texture, read back on the CPU: for the probe only, as it stalls.

## class `ReDefinition.Raytracing.EveCloudRelight.PerCamera`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EveCloudRelight.cs#L153)

A camera's pass: its own command buffer and copy, made once.

