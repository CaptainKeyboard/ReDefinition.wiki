# src/Upscaler/MotionVectors/VesselMotionVectors.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs)

## class `ReDefinition.Upscaler.VesselMotionVectors`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L25)

The active vessel's depth and motion vectors, and those of the vessels it dropped near it, written by the
rig and checked on every pixel.

Parts KSP draws in the forward pass were missing from the depth every upscaler and
frame generation read (RecordDepth). In NVIDIA's alignment test the parts under the vessel showed
through it, and frame generation placed the whole vessel wrong from some angles.
While the aircraft rolled fast, part of its pixels carried Unity's camera
motion instead of the part's own (RepairEnabled).

At the end of the capture each of the vessel's mesh renderers is drawn once more
with Hidden/ReDefinition/MotionAudit, rasterised with the scene camera's jittered
projection so it covers the pixels it covered in the image (Draw). The repair has a Debug switch, not
saved, for a look with and without.

### constant `ReDefinition.Upscaler.VesselMotionVectors.AuditPass`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L30)

The shader's passes (audit, repair, depth), and the most parts tallied. Then the error in pixels that
counts a pixel as off, and the share of them that counts a frame as off. Last how often the audit
reports, and how many of the parts most off the report names.

### constant `ReDefinition.Upscaler.VesselMotionVectors.RepairPass`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L31)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselMotionVectors.DepthPass`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L32)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselMotionVectors.MaxParts`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L33)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselMotionVectors.BadPixels`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L34)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselMotionVectors.BadFrameShare`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L35)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselMotionVectors.ReportSeconds`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselMotionVectors.PartsListed`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.RasterId`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L40)

The MotionAudit shader's properties, set on the capture before each pass.

### field `ReDefinition.Upscaler.VesselMotionVectors.ViewProjectionId`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.PreviousViewProjectionId`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.PreviousModelId`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.PartId`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.BadPixelsId`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.TexelId`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.MotionId`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.DepthId`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.RepairEnabled`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L55)

The Debug switch; on at every start. Measured on the runway with DLSS presets L and M. While the aircraft
rolled fast, 0.5 to 1.2% of its pixels, in up to a quarter of the frames, carried Unity's camera motion
(the motion of standing ground at that depth) instead of the part's own. They were off by up to a
hundred pixels, most on the canards, the elevons, the nose and the landing gear. At a standstill both
agree and it does not show. The upscalers then blend in the wrong history at those edges, which flickers.

### field `ReDefinition.Upscaler.VesselMotionVectors.Drawn.Renderer`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L61)

The renderer, its part's index (the audit's tally slot), and the submeshes that have a material.

### field `ReDefinition.Upscaler.VesselMotionVectors.Drawn.Part`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.Drawn.Submeshes`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.PartTally.Pixels`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L70)

Pixels checked, those off by more than BadPixels, and the largest error in sixteenths of a pixel.

### field `ReDefinition.Upscaler.VesselMotionVectors.PartTally.Bad`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.PartTally.LargestSixteenths`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.drawn`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L76)

The mesh renderers whose motion is repaired and audited: opaque, not skinned.

### field `ReDefinition.Upscaler.VesselMotionVectors.depthDrawn`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L79)

Every opaque renderer of the vessel, skinned ones too: their depth needs no
previous pose.

### field `ReDefinition.Upscaler.VesselMotionVectors.parts`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L80)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.previousModel`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.tallies`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L82)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.zeros`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L83)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.drawnFor`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L84)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.partCount`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L86)

The signature of the vessels the renderers were chosen from (LoadedSignature).

### field `ReDefinition.Upscaler.VesselMotionVectors.stats`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L87)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.material`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L88)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.target`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L89)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.state`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L90)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.previousViewProjection`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L91)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.previousFrame`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L92)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.windowStart`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L93)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.active`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L96)

This frame's, from Begin.

### field `ReDefinition.Upscaler.VesselMotionVectors.continuous`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L97)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.stepped`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L98)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.viewProjection`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L99)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.raster`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L100)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.size`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L101)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.repairedThisWindow`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.physicsSteps`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L105)

KSP's physics steps counted so far, and the count at the frame before: whether a step fell in between.

### field `ReDefinition.Upscaler.VesselMotionVectors.stepsAtPreviousFrame`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L106)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.framesRead`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L110)

The report window's audit: frames read back, with and without a physics step and how many of each were
off, pixels read and those off, and frames left out for an origin shift or a reset.

### field `ReDefinition.Upscaler.VesselMotionVectors.framesWithStep`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L111)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.framesWithoutStep`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.badFramesWithStep`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L113)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.badFramesWithoutStep`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L114)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.pixelsRead`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L115)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.badRead`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L116)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.skipped`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L117)

(with the comment of the run above)

### method `ReDefinition.Upscaler.VesselMotionVectors.CountPhysicsStep`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L120)

From the rig's FixedUpdate.

### method `ReDefinition.Upscaler.VesselMotionVectors.Disable`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L126)

Frees the readback buffer, the audit's target and the material; Prepare makes them again.

### method `ReDefinition.Upscaler.VesselMotionVectors.Begin(Camera,Vector2Int)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L139)

In the scene camera's OnPreCull, after LateUpdate, where KSP has placed the
vessel for this frame: the frame's matrices, and whether the previous frame's
describe the motion to it. Frames with an origin shift or a history reset since the frame before are
left out, since there the previous matrices do not describe the motion.

### method `ReDefinition.Upscaler.VesselMotionVectors.RecordDepth(CommandBuffer,RenderTexture)`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L168)

Into the capture, before the repair, which tests against it. Unity's depth sources in the deferred path
(ResolvedDepth, which the rig captures, Depth and \_CameraDepthTexture) hold what the deferred pass drew
and nothing of what the forward pass draws after it. Measured in MotionVectorCheck with a forward-only
cube in front of a deferred sphere, 0 at the cube in all three. Pass 2 writes each of the vessel's
renderers' depth into the captured depth where it is nearer, skinned ones included.

### method `ReDefinition.Upscaler.VesselMotionVectors.RecordRepair(CommandBuffer,RenderTexture,RenderTexture)`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L182)

Into the capture, before the other mods' motion vector hooks. Pass 1 writes the shader's motion vector
into the captured motion vectors.

### constant `ReDefinition.Upscaler.VesselMotionVectors.AuditShare`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L204)

One frame in AuditShare, picked at random, gets the audit. That way the frames with a physics
step and those without are both sampled however the two rates line up. The
audit draws the vessel again and reads back, a diagnostic not worth every frame.

### field `ReDefinition.Upscaler.VesselMotionVectors.auditPick`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L205)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.readWithStep`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L208)

The read-back's callbacks, with and without a physics step, made once: a
lambda capturing the frame's flag would be allocated in every call.

### field `ReDefinition.Upscaler.VesselMotionVectors.readWithoutStep`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L209)

(with the comment of the run above)

### method `ReDefinition.Upscaler.VesselMotionVectors.RecordAudit(CommandBuffer,RenderTexture,RenderTexture)`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L216)

Into the capture, after the hooks: what the upscalers read. Pass 0 compares the shader's motion vector
with what the upscalers read and counts, per part, the pixels, those off by more than a pixel and the
largest error. They are read back and logged about every ten seconds with the diagnostic measurements on
(ReDefinitionAddon.DebugMode). MotionVectorCheck in the Unity project checks the shader against Unity's
own motion vectors.

### field `ReDefinition.Upscaler.VesselMotionVectors.standing`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L239)

Frames in the report window the repair was left out because nothing of the vessels moved.

### method `ReDefinition.Upscaler.VesselMotionVectors.AnyMoved`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L242)

Whether any drawn renderer's matrix differs from the frame before's, or has none from it.

### method `ReDefinition.Upscaler.VesselMotionVectors.End`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L254)

After both: this frame's matrices become the previous ones.

### method `ReDefinition.Upscaler.VesselMotionVectors.SetCommon(CommandBuffer,RenderTexture,RenderTexture)`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L265)

The matrices, texel size and textures the repair and the audit pass both read.

### method `ReDefinition.Upscaler.VesselMotionVectors.Draw(CommandBuffer,int,bool)`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L280)

Every visible renderer of drawn with its previous matrix in that pass, and its part's index for the audit;
a renderer without a matrix from the frame before is left out. Where a renderer's depth is the captured
depth (the surface the camera saw) the shader computes the motion vector Unity writes for an object.
That is this frame's position against the previous frame's through the renderer's previous matrix and the
previous view-projection.

### method `ReDefinition.Upscaler.VesselMotionVectors.Prepare(Vector2Int)`

[line 296](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L296)

The material, the readback buffer and the audit's target at render size; false where the shader is
missing (said once, and left out for good) or the target could not be made.

### constant `ReDefinition.Upscaler.VesselMotionVectors.NearbyMetres`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L322)

How far from the active vessel another loaded vessel's parts are drawn too. These are what it dropped:
boosters, fairings, a stage, which KSP makes vessels of their own the moment they part. Frame generation
and the upscalers otherwise read them with the ground's motion and without their forward-drawn depth.
RenderInterpolation draws the same vessels between the physics steps.

### field `ReDefinition.Upscaler.VesselMotionVectors.ActiveOnly`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L325)

-redefinitionProbeActiveVesselOnly: the active vessel alone, as before, to compare.

### field `ReDefinition.Upscaler.VesselMotionVectors.near`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L329)

The active vessel and the loaded vessels near it, the active one first.

### method `ReDefinition.Upscaler.VesselMotionVectors.Near(Vessel)`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L333)

Fills the near list, which LoadedSignature and Choose read, with vessel and the loaded vessels around it
(NearVessels).

### method `ReDefinition.Upscaler.VesselMotionVectors.NearVessels(Vessel,List<Vessel>)`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L339)

Into `into`: vessel and the loaded vessels within NearbyMetres of it, vessel first.

### method `ReDefinition.Upscaler.VesselMotionVectors.LoadedSignature(Vessel)`

[line 353](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L353)

Changes when a vessel near the active one comes or goes or its parts change: the renderers chosen again.

### method `ReDefinition.Upscaler.VesselMotionVectors.Choose(Vessel,int)`

[line 365](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L365)

The renderers of vessel and the vessels near it chosen anew, up to MaxParts parts: skinned ones for the
depth only, opaque mesh renderers for depth, repair and audit; the tallies cleared. Skinned renderers
are left out of the repair, since their previous pose is not at hand; so are materials above queue 2500,
which write no motion vectors.

### method `ReDefinition.Upscaler.VesselMotionVectors.Opaque(Material[])`

[line 421](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L421)

Materials that write depth and motion vectors: none above queue 2500.

### method `ReDefinition.Upscaler.VesselMotionVectors.Read(AsyncGPUReadbackRequest,bool)`

[line 431](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L431)

An audit's readback: four counters per part -- pixels, those off, the summed error and the largest, in
sixteenths of a pixel; all but the sum added to the tallies and the window's frame counts.

### method `ReDefinition.Upscaler.VesselMotionVectors.Report`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L466)

The window's log lines -- frames the repair was left out, and the audit with the parts most off -- and the
window started afresh.

### method `ReDefinition.Upscaler.VesselMotionVectors.AppendParts(StringBuilder)`

[line 498](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L498)

The PartsListed parts with the largest share of pixels off, with that share and their largest error.

### method `ReDefinition.Upscaler.VesselMotionVectors.Percent(long,long)`

[line 521](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L521)

part of whole as a percentage with up to three decimals; 0% for nothing.

## struct `ReDefinition.Upscaler.VesselMotionVectors.Drawn`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L58)

A renderer drawn with the shader, the index of its part in parts, and how many of its submeshes are drawn.

## class `ReDefinition.Upscaler.VesselMotionVectors.PartTally`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/VesselMotionVectors.cs#L67)

One part's audit over the report window.

