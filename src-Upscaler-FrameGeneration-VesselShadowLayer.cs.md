# src/Upscaler/FrameGeneration/VesselShadowLayer.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs)

## class `ReDefinition.Upscaler.VesselShadowLayer`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L33)

The active vessel's shadow kept out of frame generation's motion.

Frame generation moves each pixel of the HUD-less image with its motion vector, the
motion of the surface. The vessel's shadow on that surface moves with the vessel. On
a runway under a vessel the camera follows, the shadow stands on the screen while the
ground under it runs, and the generated frames dragged the shadow along with the
ground. Measured in a recording at 2560x1440, the shadow of a canard was 90 px off in each
generated frame, or gone. Given the HUD-less image with the shadow taken out, DLSS
frame generation treats the difference to the frame, the shadow, like the interface
and does not move it (measured in the proxy harness's replay of that recording).

Per pixel, since a shadow has no one motion: nearer and farther parts of it, parts on
a slope or on a building, the shadows of different parts each move otherwise.
Four things are worked out there, described at FindLight, KeepModels, Compose and
EnsureDisplayTargets. Begin handles the floating origin.

Left alone: a frame with a history reset since the one before, and anything drawn
over the shadow (engine plumes, dust), which is taken out with it where the shadow
is.

### constant `ReDefinition.Upscaler.VesselShadowLayer.LightMapSize`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L38)

The light map's side in texels. The shader's passes follow: the vessel into the light map, the weight, full
shadow and lit ground for the local means, the composition. Then come the local scenery's layer, and how
often the light is looked for again and the counts are logged, in seconds.

### constant `ReDefinition.Upscaler.VesselShadowLayer.CasterPass`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L39)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.WeightPass`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L40)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.ShadowedPass`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L41)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.LitPass`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L42)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.ComposePass`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L43)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.LocalLayer`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L44)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.LightSearchSeconds`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L45)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.ReportSeconds`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L46)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.DepthBias`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L49)

Bias along the light, and how far from the shadow the lit ground it is compared
with may lie, both in metres.

### constant `ReDefinition.Upscaler.VesselShadowLayer.NearReachMetres`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L50)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.TakePartMetres`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L53)

How far the vessel may stand from a point in the light and still take part in its
shadow: wider than the soft edge Unity draws, metres.

### constant `ReDefinition.Upscaler.VesselShadowLayer.FinestMip`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L55)

Local means from blocks of about 32 to 256 display pixels.

### constant `ReDefinition.Upscaler.VesselShadowLayer.CoarsestMip`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.Enabled`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L59)

The Debug switch; on at every start.

### field `ReDefinition.Upscaler.VesselShadowLayer.LightRasterId`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L63)

The shader's inputs: the light map's matrices and the light, the casters' previous matrices, the rig's
depth and motion, Unity's mask, the frame's matrices, sizes and parameters, and the composition's textures.

### field `ReDefinition.Upscaler.VesselShadowLayer.LightViewProjectionId`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.LightId`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.PreviousModelId`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.DepthId`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.MotionId`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.MaskId`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.LightMapId`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.RasterInverseId`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.ViewProjectionId`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.PreviousViewProjectionId`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.TexelId`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L74)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.ParamsId`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L75)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.ReachId`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L76)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.ReceiverShiftId`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L77)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.WeightId`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.ShadowedId`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L79)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.LitId`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L80)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.MipsId`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.ColourId`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L82)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.casting`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L85)

Which of the casters CastersBounds took this frame, by index.

### field `ReDefinition.Upscaler.VesselShadowLayer.Caster.Renderer`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L91)

The renderer, drawn with the light map's pass.

### field `ReDefinition.Upscaler.VesselShadowLayer.Caster.Submeshes`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L95)

The submeshes with an opaque material: a transparent one (Waterfall's
plumes, Firefly, translucent parts) casts no shadow of its own on the
ground, the same filter as the rays' (RtFilter.Opaque).

### field `ReDefinition.Upscaler.VesselShadowLayer.casters`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L100)

The active vessel's casters; a scratch list of opaque submeshes; each caster's matrix of the frame before;
and the vessel and part count the casters were chosen for, to choose them again when either changes.

### field `ReDefinition.Upscaler.VesselShadowLayer.opaque`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L101)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.previousModel`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.castersOf`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.castersPartCount`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L104)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.material`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L111)

The shader's material, or why it could not be made. Then the light map, Unity's mask copied for the light,
the weight; the textures the last Compose recorded, the half-size shadowed and lit images with their mips.
Last the command buffer on the light that copies its mask, the light, and when it is looked for next.
The light map is the vessel alone drawn from the sun, so the shadows of terrain, buildings, grass and
clouds never count.

### field `ReDefinition.Upscaler.VesselShadowLayer.state`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.lightMap`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L113)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.mask`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L114)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.weight`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L115)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.composedWeight, composedShadowed, composedLit`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L116)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.shadowed`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L117)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.lit`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L118)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.maskBuffer`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L119)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.light`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L120)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.lightSearch`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.active`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L124)

This frame's, from Begin.

### field `ReDefinition.Upscaler.VesselShadowLayer.continuous`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L125)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.viewProjection`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L126)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.rasterInverse`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L127)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.previousViewProjection`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L128)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.originShift`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L130)

This frame's origin shift, and where the surface lay before against the vessel.

### field `ReDefinition.Upscaler.VesselShadowLayer.receiverShift`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L131)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.previousFrame`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L132)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.size`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L133)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.framesDrawn`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L134)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.framesSkipped`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L135)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselShadowLayer.SampleWidth`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L140)

What the frame's passes found, read back once a report with the diagnostic
measurements on: a sample grid over the mask and the weight, so the log says
which step holds where the shadow is not taken out.

### constant `ReDefinition.Upscaler.VesselShadowLayer.SampleHeight`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L141)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.maskSample`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L142)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.weightSample`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L143)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.sampleRequested`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L144)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.sampleLine`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L145)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselShadowLayer.dumpFolder`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L149)

The diagnostics window's screen recording: the next frame's inputs and results of the
layer written beside it, to follow each step away from the game.

### method `ReDefinition.Upscaler.VesselShadowLayer.DumpNextFrame`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L152)

From the screen recording: dump the next frame's inputs and results into a new folder.

### field `ReDefinition.Upscaler.VesselShadowLayer.windowStart`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L159)

Where the current report window began, in unscaled seconds; below 0 before the first frame.

### method `ReDefinition.Upscaler.VesselShadowLayer.Disable`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L163)

When the rig is taken down or leaves flight: the mask buffer off the light, the textures, the material and
the casters let go.

### method `ReDefinition.Upscaler.VesselShadowLayer.Begin(Camera,Vector2Int)`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L188)

In the scene camera's OnPreCull, after SharedFrame has begun the frame: its
matrices without the jitter, which CameraRedirect adds in OnPreRender, whether the
frame before describes the motion to this one, and the origin shift between them.
KSP's floating origin and Krakensbane move the world between frames: the vessel and
the camera by minus SharedFrame.OriginShift, the ground and the bodies by minus
BodyShift, which holds the Krakensbane step in fast flight. The previous frame's
view-projection and part matrices are carried into this frame's coordinates by the
first, and the surface the shadow fell on lay off by the difference of the two.

### method `ReDefinition.Upscaler.VesselShadowLayer.Record(CommandBuffer,RenderTexture,RenderTexture)`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L222)

In the scene camera's OnPreRender, after every OnPreCull, where Unity has built the shadow cascades
from the light (CameraRedirect): the light map and the weight,
appended to the capture at BeforeImageEffects after its depth,
motion vectors and hooks. A frame without a weight clears it, so the HUD-less
composition, recorded once, never uses an old one.

### method `ReDefinition.Upscaler.VesselShadowLayer.Compose(CommandBuffer,RenderTargetIdentifier,RenderTexture,Vector2Int)`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L314)

Into the HUD-less capture, in place of the plain copy: the frame with the
vessel's shadow taken out by this frame's weight. False where there is no
weight for this frame; the caller then copies as before. Left in place the shadow is off by its own
screen motion, so it is moved with the surface by the difference to the surface's motion vector, and the
weight goes over to the smaller error. A vessel standing still under a turning camera keeps its shadow in
the HUD-less image, as before.

### method `ReDefinition.Upscaler.VesselShadowLayer.ComposedCurrent(RenderTexture)`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L339)

Whether the textures Compose recorded are still the ones in place. A recorded
buffer keeps the textures it was recorded with; Prepare and EnsureDisplayTargets
make new ones where Unity let one go, or after Disable.

### method `ReDefinition.Upscaler.VesselShadowLayer.Clear(CommandBuffer)`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L347)

A frame without a weight: the weight cleared, so the composition takes nothing out.

### method `ReDefinition.Upscaler.VesselShadowLayer.KeepModels`

[line 357](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L357)

Every caster's matrix of this frame, kept for the next one's motion. The shader works out where a bit
of shadow lay in the frame before. That is the occluding point, as far along the light as the light map says,
moved as its renderer moved, and its shadow along the light onto a plane through the surface point here.

### method `ReDefinition.Upscaler.VesselShadowLayer.CastersBounds(Vector3,Bounds)`

[line 365](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L365)

The bounds of the casters that cast a shadow this frame, around the vessel at anchor, marked in casting; false
where none does.

### method `ReDefinition.Upscaler.VesselShadowLayer.ChooseCasters(Vessel)`

[line 390](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L390)

The vessel's renderers with a mesh and at least one opaque submesh, chosen anew for another vessel or part count.

### method `ReDefinition.Upscaler.VesselShadowLayer.FindLight`

[line 434](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L434)

The light that casts the local scenery's shadows, looked for every few seconds and
whenever the one found is gone or switched off. It is the brightest enabled directional light casting
shadows that lights the local scenery (layer 15). With several stars (Kopernicus) only the brightest
one's shadow is handled. The shader takes how much of the sun the vessel takes there from Unity's own
screen-space shadow mask for the light (LightEvent.AfterScreenspaceMask). The mask holds the half shadow,
cascades and filtering as drawn, where the light map says the vessel is in the way.

### method `ReDefinition.Upscaler.VesselShadowLayer.DetachLight`

[line 467](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L467)

Takes the mask buffer off the light and lets go of both.

### method `ReDefinition.Upscaler.VesselShadowLayer.Prepare(Vector2Int)`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L480)

The material and the render-size textures, made where missing or lost; false where any is not there, and for
good where the shader is missing.

### method `ReDefinition.Upscaler.VesselShadowLayer.EnsureDisplayTargets(RenderTexture)`

[line 530](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L530)

Half the display size with mips, for the local means. They give how dark full shadow is in the finished
image, per channel: the local mean colour in full shadow against the lit ground next to it, from mip
chains of both. Whatever the sun's colour, the shadow strength, the atmosphere or the post processing do
to it is measured, not assumed.

### method `ReDefinition.Upscaler.VesselShadowLayer.EnsureMipped(RenderTexture,int,int,string)`

[line 539](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L539)

A mipped half-float texture at the size, made anew where missing, lost or of another size; false where it fails.

### method `ReDefinition.Upscaler.VesselShadowLayer.DumpState(string)`

[line 556](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L556)

Without a frame drawn: why, and the light and settings, so the dump says it.

### method `ReDefinition.Upscaler.VesselShadowLayer.Settings`

[line 566](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L566)

The frame, the light, Unity's shadow settings and this layer's state as text, for the dump.

### method `ReDefinition.Upscaler.VesselShadowLayer.Dump(CommandBuffer,RenderTexture,RenderTexture,Bounds,float,Matrix4x4,Matrix4x4,Vector4)`

[line 597](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L597)

This frame's inputs and results into the dump folder: the state and matrices as text, the textures as raw
bytes read back from the GPU.

### method `ReDefinition.Upscaler.VesselShadowLayer.Save(CommandBuffer,RenderTexture,string)`

[line 626](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L626)

A texture's raw bytes read back from the GPU into the file, once the readback is done.

### method `ReDefinition.Upscaler.VesselShadowLayer.F(float)`

[line 636](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L636)

A float as text that reads back to the same value, independent of the culture.

### method `ReDefinition.Upscaler.VesselShadowLayer.V(Vector3)`

[line 642](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L642)

A vector as three floats, separated by spaces.

### method `ReDefinition.Upscaler.VesselShadowLayer.M(StringBuilder,string,Matrix4x4)`

[line 648](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L648)

A matrix as a name and its sixteen floats, row by row.

### method `ReDefinition.Upscaler.VesselShadowLayer.RequestSample(CommandBuffer)`

[line 659](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L659)

Once a report window, with the debug mode on: the mask and the weight scaled down to the sample grid and read
back, for Summarise.

### method `ReDefinition.Upscaler.VesselShadowLayer.Summarise(NativeArray<ushort>,NativeArray<ushort>)`

[line 691](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L691)

Per sample: Unity's mask (the mask's r); the weight (r), the share of the sun
the vessel takes (g) and lit ground near the shadow (b) of the weight texture.

### method `ReDefinition.Upscaler.VesselShadowLayer.Report`

[line 720](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L720)

Every ReportSeconds: frames drawn and left out, the light and the casters into the log, and the sample line
with the debug mode on; a new sample is asked for after it.

## struct `ReDefinition.Upscaler.VesselShadowLayer.Caster`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L88)

A renderer of the active vessel that is drawn into the light map.

## class `ReDefinition.Upscaler.CasterBounds`

[line 740](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L740)

Which renderer bounds may size VesselShadowLayer's light map: finite, no side longer
than MaxExtentMetres, the centre within MaxDistanceMetres of the vessel. Measured in
flight: one of a spaceplane's 74 renderers reported extents of 10^18 m, which made the
light map as wide, its texels larger than the vessel, and the lit ground next to the
shadow was never found. Such renderers are effects and are not drawn into the map.

### constant `ReDefinition.Upscaler.CasterBounds.MaxExtentMetres`

[line 743](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L743)

No renderer side longer, and no centre farther from the vessel, in metres.

### constant `ReDefinition.Upscaler.CasterBounds.MaxDistanceMetres`

[line 744](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L744)

(with the comment of the run above)

### method `ReDefinition.Upscaler.CasterBounds.Plausible(Bounds,Vector3)`

[line 747](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/VesselShadowLayer.cs#L747)

Whether the bounds are finite and within the limits around the anchor, the vessel's position.

