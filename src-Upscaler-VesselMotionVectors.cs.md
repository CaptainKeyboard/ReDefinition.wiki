# src/Upscaler/VesselMotionVectors.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs)

### class `ReDefinition.Upscaler.VesselMotionVectors`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L50)

The active vessel's depth and motion vectors -- and those of the vessels it dropped, near it -- written by the rig and checked on
every pixel.

The depth first. Unity's depth sources in the deferred path -- ResolvedDepth, which
the rig captures, Depth and \_CameraDepthTexture -- hold what the deferred pass drew
and nothing of what the forward pass draws after it: measured in MotionVectorCheck
with a forward-only cube in front of a deferred sphere, 0 at the cube in all three.
Parts KSP draws in the forward pass were missing from the depth every upscaler and
frame generation read; in NVIDIA's alignment test the parts under the vessel showed
through it, and frame generation placed the whole vessel wrong from some angles.
Pass 2 writes each of the vessel's renderers' depth into the captured depth where
it is nearer, skinned ones included.

Measured on the runway with DLSS presets L and M: while the aircraft rolled fast,
0.5 to 1.2% of its pixels, in up to a quarter of the frames, carried Unity's
camera motion -- the motion of standing ground at that depth -- instead of the
part's own, off by up to a hundred pixels, most on the canards, the elevons, the
nose and the landing gear. At a standstill both agree and it does not show. The
upscalers then blend in the wrong history at those edges, which flickers.

At the end of the capture each of the vessel's mesh renderers is drawn once more
with Hidden/ReDefinition/MotionAudit, rasterised with the scene camera's jittered
projection so it covers the pixels it covered in the image. Where its depth is
the captured depth -- the surface the camera saw -- the shader computes the motion
vector Unity writes for an object, this frame's position against the previous
frame's through the renderer's previous matrix and the previous view-projection.
Pass 1 writes it into the captured motion vectors, before the other mods' hooks;
pass 0, after them, compares it with what the upscalers read and counts, per part,
the pixels, those off by more than a pixel and the largest error, read back and
logged about every ten seconds -- with the diagnostic measurements on
(ReDefinitionAddon.DebugMode). MotionVectorCheck in the Unity project
checks the shader against Unity's own motion vectors.

Skinned renderers are left out, since their previous pose is not at hand; so are
materials above queue 2500, which write no motion vectors. Frames with an origin
shift or a history reset since the frame before are left out, since there the
previous matrices do not describe the motion. The repair has a Debug switch, not
saved, for a look with and without.

### constant `ReDefinition.Upscaler.VesselMotionVectors.AuditPass`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L55)

The shader's passes (audit, repair, depth); the most parts tallied; the error in pixels that counts a pixel
as off, and the share of them that counts a frame as off; how often the audit reports; and how many of
the parts most off the report names.

### constant `ReDefinition.Upscaler.VesselMotionVectors.RepairPass`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L56)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselMotionVectors.DepthPass`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L57)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselMotionVectors.MaxParts`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L58)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselMotionVectors.BadPixels`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L59)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselMotionVectors.BadFrameShare`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L60)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselMotionVectors.ReportSeconds`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L61)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.VesselMotionVectors.PartsListed`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.RasterId`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L65)

The MotionAudit shader's properties, set on the capture before each pass.

### field `ReDefinition.Upscaler.VesselMotionVectors.ViewProjectionId`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.PreviousViewProjectionId`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.PreviousModelId`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.PartId`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.BadPixelsId`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.TexelId`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.MotionId`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.DepthId`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.RepairEnabled`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L76)

The Debug switch; on at every start.

### struct `ReDefinition.Upscaler.VesselMotionVectors.Drawn`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L79)

A renderer drawn with the shader, the index of its part in parts, and how many of its submeshes are drawn.

### field `ReDefinition.Upscaler.VesselMotionVectors.Drawn.Renderer`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L82)

The renderer, its part's index (the audit's tally slot), and the submeshes that have a material.

### field `ReDefinition.Upscaler.VesselMotionVectors.Drawn.Part`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L83)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.Drawn.Submeshes`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L84)

(with the comment of the run above)

### class `ReDefinition.Upscaler.VesselMotionVectors.PartTally`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L88)

One part's audit over the report window.

### field `ReDefinition.Upscaler.VesselMotionVectors.PartTally.Pixels`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L91)

Pixels checked, those off by more than BadPixels, and the largest error in sixteenths of a pixel.

### field `ReDefinition.Upscaler.VesselMotionVectors.PartTally.Bad`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L92)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.PartTally.LargestSixteenths`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L93)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.drawn`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L97)

The mesh renderers whose motion is repaired and audited: opaque, not skinned.

### field `ReDefinition.Upscaler.VesselMotionVectors.depthDrawn`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L100)

Every opaque renderer of the vessel, skinned ones too: their depth needs no
previous pose.

### field `ReDefinition.Upscaler.VesselMotionVectors.parts`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L101)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.previousModel`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.tallies`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.zeros`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L104)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.drawnFor`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L105)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.partCount`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L107)

The signature of the vessels the renderers were chosen from (LoadedSignature).

### field `ReDefinition.Upscaler.VesselMotionVectors.stats`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L108)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.material`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L109)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.target`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L110)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.state`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L111)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.previousViewProjection`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.previousFrame`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L113)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.windowStart`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L114)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.active`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L117)

This frame's, from Begin.

### field `ReDefinition.Upscaler.VesselMotionVectors.continuous`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L118)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.stepped`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L119)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.viewProjection`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L120)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.raster`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.size`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L122)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.repairedThisWindow`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L123)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.physicsSteps`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L126)

KSP's physics steps counted so far, and the count at the frame before: whether a step fell in between.

### field `ReDefinition.Upscaler.VesselMotionVectors.stepsAtPreviousFrame`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L127)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.framesRead`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L131)

The report window's audit: frames read back, with and without a physics step and how many of each were
off, pixels read and those off, and frames left out for an origin shift or a reset.

### field `ReDefinition.Upscaler.VesselMotionVectors.framesWithStep`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L132)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.framesWithoutStep`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L133)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.badFramesWithStep`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L134)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.badFramesWithoutStep`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L135)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.pixelsRead`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L136)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.badRead`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L137)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.skipped`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L138)

(with the comment of the run above)

### method `ReDefinition.Upscaler.VesselMotionVectors.CountPhysicsStep`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L141)

From the rig's FixedUpdate.

### method `ReDefinition.Upscaler.VesselMotionVectors.Disable`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L147)

Frees the readback buffer, the audit's target and the material; Prepare makes them again.

### method `ReDefinition.Upscaler.VesselMotionVectors.Begin(Camera,Vector2Int)`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L159)

In the scene camera's OnPreCull, after LateUpdate, where KSP has placed the
vessel for this frame: the frame's matrices, and whether the previous frame's
describe the motion to it.

### method `ReDefinition.Upscaler.VesselMotionVectors.RecordDepth(CommandBuffer,RenderTexture)`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L184)

Into the capture, before the repair, which tests against it.

### method `ReDefinition.Upscaler.VesselMotionVectors.RecordRepair(CommandBuffer,RenderTexture,RenderTexture)`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L197)

Into the capture, before the other mods' motion vector hooks.

### constant `ReDefinition.Upscaler.VesselMotionVectors.AuditShare`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L219)

One frame in AuditShare, picked at random so that the frames with a physics
step and those without are both sampled however the two rates line up: the
audit draws the vessel again and reads back, a diagnostic not worth every frame.

### field `ReDefinition.Upscaler.VesselMotionVectors.auditPick`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L220)

(with the comment of the run above)

### field `ReDefinition.Upscaler.VesselMotionVectors.readWithStep`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L223)

The read-back's callbacks, with and without a physics step, made once: a
lambda capturing the frame's flag would be allocated in every call.

### field `ReDefinition.Upscaler.VesselMotionVectors.readWithoutStep`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L224)

(with the comment of the run above)

### method `ReDefinition.Upscaler.VesselMotionVectors.RecordAudit(CommandBuffer,RenderTexture,RenderTexture)`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L227)

Into the capture, after the hooks: what the upscalers read.

### field `ReDefinition.Upscaler.VesselMotionVectors.standing`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L250)

Frames in the report window the repair was left out because nothing of the vessels moved.

### method `ReDefinition.Upscaler.VesselMotionVectors.AnyMoved`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L253)

Whether any drawn renderer's matrix differs from the frame before's, or has none from it.

### method `ReDefinition.Upscaler.VesselMotionVectors.End`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L265)

After both: this frame's matrices become the previous ones.

### method `ReDefinition.Upscaler.VesselMotionVectors.SetCommon(CommandBuffer,RenderTexture,RenderTexture)`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L276)

The matrices, texel size and textures the repair and the audit pass both read.

### method `ReDefinition.Upscaler.VesselMotionVectors.Draw(CommandBuffer,int,bool)`

[line 288](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L288)

Every visible renderer of drawn with its previous matrix in that pass, and its part's index for the audit;
a renderer without a matrix from the frame before is left out.

### method `ReDefinition.Upscaler.VesselMotionVectors.Prepare(Vector2Int)`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L304)

The material, the readback buffer and the audit's target at render size; false where the shader is
missing (said once, and left out for good) or the target could not be made.

### constant `ReDefinition.Upscaler.VesselMotionVectors.NearbyMetres`

[line 330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L330)

How far from the active vessel another loaded vessel's parts are drawn too: what it dropped -- boosters,
fairings, a stage -- which KSP makes vessels of their own the moment they part, and which frame generation
and the upscalers otherwise read with the ground's motion and without their forward-drawn depth.
RenderInterpolation draws the same vessels between the physics steps.

### field `ReDefinition.Upscaler.VesselMotionVectors.ActiveOnly`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L333)

-redefinitionProbeActiveVesselOnly: the active vessel alone, as before, to compare.

### field `ReDefinition.Upscaler.VesselMotionVectors.near`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L337)

The active vessel and the loaded vessels near it, the active one first.

### method `ReDefinition.Upscaler.VesselMotionVectors.Near(Vessel)`

[line 340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L340)

Fills near for vessel (NearVessels).

### method `ReDefinition.Upscaler.VesselMotionVectors.NearVessels(Vessel,List<Vessel>)`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L346)

Into `into`: vessel and the loaded vessels within NearbyMetres of it, vessel first.

### method `ReDefinition.Upscaler.VesselMotionVectors.LoadedSignature(Vessel)`

[line 360](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L360)

Changes when a vessel near the active one comes or goes or its parts change: the renderers chosen again.

### method `ReDefinition.Upscaler.VesselMotionVectors.Choose(Vessel,int)`

[line 370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L370)

The renderers of vessel and the vessels near it chosen anew, up to MaxParts parts: skinned ones for the
depth only, opaque mesh renderers for depth, repair and audit; the tallies cleared.

### method `ReDefinition.Upscaler.VesselMotionVectors.Opaque(Material[])`

[line 426](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L426)

Materials that write depth and motion vectors: none above queue 2500.

### method `ReDefinition.Upscaler.VesselMotionVectors.Read(AsyncGPUReadbackRequest,bool)`

[line 436](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L436)

An audit's readback: four counters per part -- pixels, those off, the summed error and the largest, in
sixteenths of a pixel; all but the sum added to the tallies and the window's frame counts.

### method `ReDefinition.Upscaler.VesselMotionVectors.Report`

[line 471](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L471)

The window's log lines -- frames the repair was left out, and the audit with the parts most off -- and the
window started afresh.

### method `ReDefinition.Upscaler.VesselMotionVectors.AppendParts(StringBuilder)`

[line 503](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L503)

The PartsListed parts with the largest share of pixels off, with that share and their largest error.

### method `ReDefinition.Upscaler.VesselMotionVectors.Percent(long,long)`

[line 526](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/VesselMotionVectors.cs#L526)

part of whole as a percentage with up to three decimals; 0% for nothing.

