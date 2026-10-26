# src/Upscaler/VesselShadowLayer.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs)

### class `ReDefinition.Upscaler.VesselShadowLayer`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L58)

The active vessel's shadow kept out of frame generation's motion.

Frame generation moves each pixel of the HUD-less image with its motion vector, the
motion of the surface. The vessel's shadow on that surface moves with the vessel. On
a runway under a vessel the camera follows, the shadow stands on the screen while the
ground under it runs, and the generated frames dragged the shadow along with the
ground: measured in a recording at 2560x1440, the shadow of a canard 90 px off in each
generated frame, or gone. Given the HUD-less image with the shadow taken out, DLSS
frame generation treats the difference to the frame, the shadow, like the interface
and does not move it (measured in the proxy harness's replay of that recording).

Per pixel, since a shadow has no one motion: nearer and farther parts of it, parts on
a slope or on a building, the shadows of different parts each move otherwise.
- How much of the sun the vessel takes there: Unity's own screen-space shadow mask
for the light (LightEvent.AfterScreenspaceMask), which holds the half shadow,
cascades and filtering as drawn, where the light map says the vessel is in the way.
The light map is the vessel alone drawn from the sun, so the shadows of terrain,
buildings, grass and clouds never count.
- Where that bit of shadow lay in the frame before: the occluding point, as far along
the light as the light map says, moved as its renderer moved, and its shadow along
the light onto a plane through the surface point here.
- Left in place the shadow is off by its own screen motion, moved with the surface by
the difference to the surface's motion vector; the weight goes over to the smaller
error. A vessel standing still under a turning camera keeps its shadow in the
HUD-less image, as before.
- How dark full shadow is in the finished image, per channel: the local mean colour
in full shadow against the lit ground next to it, from mip chains of both, so
whatever the sun's colour, the shadow strength, the atmosphere or the post
processing do to it is measured, not assumed.

The light: the brightest enabled directional light casting shadows that lights the
local scenery (layer 15); with several stars (Kopernicus) only the brightest one's
shadow is handled. Its direction is read in the scene camera's OnPreRender, after
every OnPreCull, where Unity has built the shadow cascades from it (CameraRedirect).

KSP's floating origin and Krakensbane move the world between frames: the vessel and
the camera by minus SharedFrame.OriginShift, the ground and the bodies by minus
BodyShift, which holds the Krakensbane step in fast flight. The previous frame's
view-projection and part matrices are carried into this frame's coordinates by the
first, and the surface the shadow fell on lay off by the difference of the two.

Left alone: a frame with a history reset since the one before, and anything drawn
over the shadow (engine plumes, dust), which is taken out with it where the shadow
is.

### constant `ReDefinition.Upscaler.VesselShadowLayer.LightMapSize`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L63)

The light map's side in texels; the shader's passes (the vessel into the light map, the weight, full shadow
and lit ground for the local means, the composition); the local scenery's layer; and how often the light
is looked for again and the counts are logged, in seconds.

### constant `ReDefinition.Upscaler.VesselShadowLayer.CasterPass`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L64)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.WeightPass`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L65)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.ShadowedPass`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L66)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.LitPass`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L67)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.ComposePass`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L68)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.LocalLayer`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L69)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.LightSearchSeconds`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L70)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.ReportSeconds`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L71)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.DepthBias`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L74)

Bias along the light, and how far from the shadow the lit ground it is compared
with may lie, both in metres.

### constant `ReDefinition.Upscaler.VesselShadowLayer.NearReachMetres`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L75)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.TakePartMetres`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L78)

How far the vessel may stand from a point in the light and still take part in its
shadow: wider than the soft edge Unity draws, metres.

### constant `ReDefinition.Upscaler.VesselShadowLayer.FinestMip`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L80)

Local means from blocks of about 32 to 256 display pixels.

### constant `ReDefinition.Upscaler.VesselShadowLayer.CoarsestMip`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.Enabled`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L84)

The Debug switch; on at every start.

### field `ReDefinition.Upscaler.VesselShadowLayer.LightRasterId`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L88)

The shader's inputs: the light map's matrices and the light, the casters' previous matrices, the rig's
depth and motion, Unity's mask, the frame's matrices, sizes and parameters, and the composition's textures.

### field `ReDefinition.Upscaler.VesselShadowLayer.LightViewProjectionId`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L89)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.LightId`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L90)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.PreviousModelId`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L91)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.DepthId`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L92)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.MotionId`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L93)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.MaskId`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L94)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.LightMapId`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L95)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.RasterInverseId`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L96)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.ViewProjectionId`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L97)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.PreviousViewProjectionId`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L98)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.TexelId`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L99)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.ParamsId`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L100)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.ReachId`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L101)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.ReceiverShiftId`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.WeightId`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.ShadowedId`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L104)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.LitId`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L105)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.MipsId`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L106)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.ColourId`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L107)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.casting`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L110)

Which of the casters CastersBounds took this frame, by index.

### struct `ReDefinition.Upscaler.VesselShadowLayer.Caster`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L113)

A renderer of the active vessel that is drawn into the light map.

### field `ReDefinition.Upscaler.VesselShadowLayer.Caster.Renderer`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L116)

The renderer, drawn with the light map's pass.

### field `ReDefinition.Upscaler.VesselShadowLayer.Caster.Submeshes`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L120)

The submeshes with an opaque material: a transparent one (Waterfall's
plumes, Firefly, translucent parts) casts no shadow of its own on the
ground, the same filter as the rays' (RtFilter.Opaque).

### field `ReDefinition.Upscaler.VesselShadowLayer.casters`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L125)

The active vessel's casters; a scratch list of opaque submeshes; each caster's matrix of the frame before;
and the vessel and part count the casters were chosen for, to choose them again when either changes.

### field `ReDefinition.Upscaler.VesselShadowLayer.opaque`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L126)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.previousModel`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L127)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.castersOf`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L128)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.castersPartCount`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L129)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.material`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L134)

The shader's material, or why it could not be made; the light map, Unity's mask copied for the light, the
weight; the textures the last Compose recorded, the half-size shadowed and lit images with their mips; the
command buffer on the light that copies its mask; the light; and when it is looked for next.

### field `ReDefinition.Upscaler.VesselShadowLayer.state`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L135)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.lightMap`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L136)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.mask`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L137)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.weight`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L138)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.composedWeight, composedShadowed, composedLit`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L139)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.shadowed`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L140)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.lit`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L141)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.maskBuffer`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L142)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.light`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L143)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.lightSearch`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L144)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.active`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L147)

This frame's, from Begin.

### field `ReDefinition.Upscaler.VesselShadowLayer.continuous`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L148)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.viewProjection`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L149)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.rasterInverse`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L150)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.previousViewProjection`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L151)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.originShift`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L153)

This frame's origin shift, and where the surface lay before against the vessel.

### field `ReDefinition.Upscaler.VesselShadowLayer.receiverShift`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L154)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.previousFrame`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L155)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.size`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L156)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.framesDrawn`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L157)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.framesSkipped`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L158)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.SampleWidth`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L163)

What the frame's passes found, read back once a report with the diagnostic
measurements on: a sample grid over the mask and the weight, so the log says
which step holds where the shadow is not taken out.

### constant `ReDefinition.Upscaler.VesselShadowLayer.SampleHeight`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L164)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.maskSample`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L165)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.weightSample`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L166)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.sampleRequested`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L167)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.sampleLine`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L168)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.dumpFolder`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L172)

The diagnostics window's screen recording: the next frame's inputs and results of the
layer written beside it, to follow each step away from the game.

### method `ReDefinition.Upscaler.VesselShadowLayer.DumpNextFrame`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L175)

From the screen recording: dump the next frame's inputs and results into a new folder.

### field `ReDefinition.Upscaler.VesselShadowLayer.windowStart`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L182)

Where the current report window began, in unscaled seconds; below 0 before the first frame.

### method `ReDefinition.Upscaler.VesselShadowLayer.Disable`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L186)

When the rig is taken down or leaves flight: the mask buffer off the light, the textures, the material and
the casters let go.

### method `ReDefinition.Upscaler.VesselShadowLayer.Begin(Camera,Vector2Int)`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L206)

In the scene camera's OnPreCull, after SharedFrame has begun the frame: its
matrices without the jitter, which CameraRedirect adds in OnPreRender, whether the
frame before describes the motion to this one, and the origin shift between them.

### method `ReDefinition.Upscaler.VesselShadowLayer.Record(CommandBuffer,RenderTexture,RenderTexture)`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L239)

In the scene camera's OnPreRender, after the shadow cascades are built: the light
map and the weight, appended to the capture at BeforeImageEffects after its depth,
motion vectors and hooks. A frame without a weight clears it, so the HUD-less
composition, recorded once, never uses an old one.

### method `ReDefinition.Upscaler.VesselShadowLayer.Compose(CommandBuffer,RenderTargetIdentifier,RenderTexture,Vector2Int)`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L328)

Into the HUD-less capture, in place of the plain copy: the frame with the
vessel's shadow taken out by this frame's weight. False where there is no
weight for this frame; the caller then copies as before.

### method `ReDefinition.Upscaler.VesselShadowLayer.ComposedCurrent(RenderTexture)`

[line 353](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L353)

Whether the textures Compose recorded are still the ones in place. A recorded
buffer keeps the textures it was recorded with; Prepare and EnsureDisplayTargets
make new ones where Unity let one go, or after Disable.

### method `ReDefinition.Upscaler.VesselShadowLayer.Clear(CommandBuffer)`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L361)

A frame without a weight: the weight cleared, so the composition takes nothing out.

### method `ReDefinition.Upscaler.VesselShadowLayer.KeepModels`

[line 369](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L369)

Every caster's matrix of this frame, kept for the next one's motion.

### method `ReDefinition.Upscaler.VesselShadowLayer.CastersBounds(Vector3,Bounds)`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L377)

The bounds of the casters that cast a shadow this frame, around the vessel at anchor, marked in casting; false
where none does.

### method `ReDefinition.Upscaler.VesselShadowLayer.ChooseCasters(Vessel)`

[line 402](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L402)

The vessel's renderers with a mesh and at least one opaque submesh, chosen anew for another vessel or part count.

### method `ReDefinition.Upscaler.VesselShadowLayer.FindLight`

[line 442](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L442)

The light that casts the local scenery's shadows, looked for every few seconds and
whenever the one found is gone or switched off.

### method `ReDefinition.Upscaler.VesselShadowLayer.DetachLight`

[line 475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L475)

Takes the mask buffer off the light and lets go of both.

### method `ReDefinition.Upscaler.VesselShadowLayer.Prepare(Vector2Int)`

[line 488](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L488)

The material and the render-size textures, made where missing or lost; false where any is not there, and for
good where the shader is missing.

### method `ReDefinition.Upscaler.VesselShadowLayer.EnsureDisplayTargets(RenderTexture)`

[line 535](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L535)

Half the display size with mips, for the local means.

### method `ReDefinition.Upscaler.VesselShadowLayer.EnsureMipped(RenderTexture,int,int,string)`

[line 544](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L544)

A mipped half-float texture at the size, made anew where missing, lost or of another size; false where it fails.

### method `ReDefinition.Upscaler.VesselShadowLayer.DumpState(string)`

[line 561](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L561)

Without a frame drawn: why, and the light and settings, so the dump says it.

### method `ReDefinition.Upscaler.VesselShadowLayer.Settings`

[line 571](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L571)

The frame, the light, Unity's shadow settings and this layer's state as text, for the dump.

### method `ReDefinition.Upscaler.VesselShadowLayer.Dump(CommandBuffer,RenderTexture,RenderTexture,Bounds,float,Matrix4x4,Matrix4x4,Vector4)`

[line 602](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L602)

This frame's inputs and results into the dump folder: the state and matrices as text, the textures as raw
bytes read back from the GPU.

### method `ReDefinition.Upscaler.VesselShadowLayer.Save(CommandBuffer,RenderTexture,string)`

[line 631](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L631)

A texture's raw bytes read back from the GPU into the file, once the readback is done.

### method `ReDefinition.Upscaler.VesselShadowLayer.F(float)`

[line 641](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L641)

A float as text that reads back to the same value, independent of the culture.

### method `ReDefinition.Upscaler.VesselShadowLayer.V(Vector3)`

[line 647](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L647)

A vector as three floats, separated by spaces.

### method `ReDefinition.Upscaler.VesselShadowLayer.M(StringBuilder,string,Matrix4x4)`

[line 653](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L653)

A matrix as a name and its sixteen floats, row by row.

### method `ReDefinition.Upscaler.VesselShadowLayer.RequestSample(CommandBuffer)`

[line 664](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L664)

Once a report window, with the debug mode on: the mask and the weight scaled down to the sample grid and read
back, for Summarise.

### method `ReDefinition.Upscaler.VesselShadowLayer.Summarise(NativeArray<ushort>,NativeArray<ushort>)`

[line 696](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L696)

Per sample: Unity's mask (the mask's r); the weight (r), the share of the sun
the vessel takes (g) and lit ground near the shadow (b) of the weight texture.

### method `ReDefinition.Upscaler.VesselShadowLayer.Report`

[line 725](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L725)

Every ReportSeconds: frames drawn and left out, the light and the casters into the log, and the sample line
with the debug mode on; a new sample is asked for after it.

### class `ReDefinition.Upscaler.CasterBounds`

[line 745](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L745)

Which renderer bounds may size VesselShadowLayer's light map: finite, no side longer
than MaxExtentMetres, the centre within MaxDistanceMetres of the vessel. Measured in
flight: one of a spaceplane's 74 renderers reported extents of 10^18 m, which made the
light map as wide, its texels larger than the vessel, and the lit ground next to the
shadow was never found. Such renderers are effects and are not drawn into the map.

### constant `ReDefinition.Upscaler.CasterBounds.MaxExtentMetres`

[line 748](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L748)

No renderer side longer, and no centre farther from the vessel, in metres.

### constant `ReDefinition.Upscaler.CasterBounds.MaxDistanceMetres`

[line 749](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L749)

(with the comment of the run above)

### method `ReDefinition.Upscaler.CasterBounds.Plausible(Bounds,Vector3)`

[line 752](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselShadowLayer.cs#L752)

Whether the bounds are finite and within the limits around the anchor, the vessel's position.

