# src/Upscaler/MotionVectors/MotionVectorAudit.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs)

## class `ReDefinition.Upscaler.MotionVectorAudit`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L30)

An instrument: whether the motion vectors every upscaler reads are right on the
active vessel and on the ground around it, logged about every ten seconds in
flight while the rig runs with the diagnostic measurements on
(ReDefinitionAddon.DebugMode).

Every fifth frame, as the scene camera culls, the capture gets readbacks of the
finished motion vectors and depth at a few pixels (Record). Each pixel's expected
motion is worked out from its depth and compared with what was read (Finish).
Frames with a floating origin shift or a history
reset since the frame before are left out.

Alongside, every frame, it measures how far apart two placements of the vessel and of a point 1 km ahead
are. One is from Unity's own record of the previous frame's
camera (Camera.previousViewProjectionMatrix), from which it works out the
camera's motion. The other is from where the
previous frame's camera placed them. When the ground is off by more than
SourcesFromError on average, the camera's state and everything that writes into
its frame goes to the log once a minute (CameraSurvey.WriteMotionSources).

### constant `ReDefinition.Upscaler.MotionVectorAudit.FrameSpacing`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L33)

Sampled in every fifth frame.

### constant `ReDefinition.Upscaler.MotionVectorAudit.ReportSeconds`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L35)

Seconds between two log lines.

### constant `ReDefinition.Upscaler.MotionVectorAudit.VesselPoints`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L37)

How many of the vessel's parts are sampled: the root and the farthest from the centre of mass.

### constant `ReDefinition.Upscaler.MotionVectorAudit.BoundsMargin`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L39)

Metres a part's renderer bounds are grown by on every side before a pixel's position is tested against them.

### field `ReDefinition.Upscaler.MotionVectorAudit.GroundViewport`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L42)

The four ground points, in viewport coordinates low in the picture.

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Vessel`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L59)

Whether it is a part's pixel or a ground pixel, and its name for the log. Then the pixel's viewport
position, and this frame's and the previous frame's view-projection. Motion takes a world position now
to where it was a frame before. Then the part's bounds, or the vessel's centre and radius a ground
pixel must lie outside, and the texture size. Last the depth and motion vector read back (NaN until
they came) and whether a read failed.

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Name`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Viewport`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L61)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.InverseViewProjection`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.ViewProjection`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.PreviousViewProjection`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Motion`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Bounds`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.VesselCenter`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.VesselRadius`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Size`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Depth`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Read`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Failed`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Pending`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L77)

Kept and used again, with its read-backs' callbacks: back once both came,
and taken again only some frames later. A camera that renders twice in a
frame (a supersized screenshot) runs the capture buffer twice; the
callbacks past the two awaited find Pending at 0 and change nothing.

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.ReleasedFrame`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.DepthRead`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L79)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.MotionRead`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L80)

(with the comment of the run above)

### method `ReDefinition.Upscaler.MotionVectorAudit.Sample.Clear`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L83)

As a new one.

### field `ReDefinition.Upscaler.MotionVectorAudit.idleSamples`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L103)

Samples whose read-backs are both back, oldest first, to be taken again.

### constant `ReDefinition.Upscaler.MotionVectorAudit.ReuseAfterFrames`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L105)

Frames a released sample waits before it is used again, so a late second callback finds it unchanged.

### field `ReDefinition.Upscaler.MotionVectorAudit.partRenderers`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L107)

A part's renderers, read into this list rather than a new array each time.

### field `ReDefinition.Upscaler.MotionVectorAudit.Tally.Count`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L114)

Samples counted and those not on the vessel or ground; the error's sum and maximum and the expected
motion's sum, in pixels; the worst sample as text for the log.

### field `ReDefinition.Upscaler.MotionVectorAudit.Tally.Rejected`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L115)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Tally.ErrorSum`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L116)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Tally.ErrorMax`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L117)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Tally.MotionSum`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L118)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Tally.Worst`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L119)

(with the comment of the run above)

### method `ReDefinition.Upscaler.MotionVectorAudit.Tally.Clear`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L122)

Empties the tally for the next window.

### constant `ReDefinition.Upscaler.MotionVectorAudit.SourcesFromError`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L134)

The ground's mean error, in pixels, above which the motion sources are logged.

### constant `ReDefinition.Upscaler.MotionVectorAudit.SourcesInterval`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L136)

Seconds between two logs of the motion sources.

### field `ReDefinition.Upscaler.MotionVectorAudit.vessel`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L139)

The vessel's results in this window.

### field `ReDefinition.Upscaler.MotionVectorAudit.unityPreviousOff`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L141)

The most Unity's previous camera was off in this window, in pixels, and over how many frames.

### field `ReDefinition.Upscaler.MotionVectorAudit.unityPreviousFrames`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L142)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.nextSources`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L144)

When the motion sources may be logged again.

### field `ReDefinition.Upscaler.MotionVectorAudit.reportCamera`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L146)

The scene camera of the last frame, whose motion sources are logged.

### field `ReDefinition.Upscaler.MotionVectorAudit.ground`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L148)

The ground's results in this window.

### field `ReDefinition.Upscaler.MotionVectorAudit.parts`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L150)

The sampled parts, their transforms in the frame before, and the vessel they were chosen on.

### field `ReDefinition.Upscaler.MotionVectorAudit.previousPart`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L151)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.partsOf`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L152)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.previousViewProjection`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L154)

The frame before's view-projection and frame number, to tell a continuous frame.

### field `ReDefinition.Upscaler.MotionVectorAudit.previousFrame`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L155)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.skippedFrames`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L157)

Frames left out in this window for an origin shift, a reset or a gap.

### field `ReDefinition.Upscaler.MotionVectorAudit.windowStart`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L159)

When this report window began (-1: not yet).

### method `ReDefinition.Upscaler.MotionVectorAudit.Record(CommandBuffer,Camera,RenderTexture,RenderTexture,Vector2Int)`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L165)

In the scene camera's OnPreCull, after the motion vector hooks: the readbacks
go at the end of the capture, which has written the motion vectors by then. The pixels are the centres
of three of the vessel's parts (the root and the two farthest from its centre of mass, the extremities)
and four points low in the picture, mostly ground.

### method `ReDefinition.Upscaler.MotionVectorAudit.ChooseParts(Vessel)`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L250)

The parts to sample on a newly active vessel: its root, then the farthest from its centre of mass.

### method `ReDefinition.Upscaler.MotionVectorAudit.PartBounds(Part,Bounds)`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L265)

The world bounds of a part's enabled renderers, particles aside, grown by BoundsMargin; false if it has none.

### method `ReDefinition.Upscaler.MotionVectorAudit.Issue(CommandBuffer,RenderTexture,RenderTexture,Sample)`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L286)

Snaps the sample to its pixel and asks the capture for that pixel's depth and motion vector.
The pixel's row is its viewport y times the height, as the capture's render
texture is laid out; MotionVectorCheck in the Unity project checks that
addressing against a rendered sphere. The motion vectors are the rig's
encoding, y up (ReDefinitionMotionVector).

### method `ReDefinition.Upscaler.MotionVectorAudit.TakeSample`

[line 298](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L298)

The oldest idle sample once it has waited ReuseAfterFrames, cleared; otherwise a new one.

### method `ReDefinition.Upscaler.MotionVectorAudit.NewSample`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L308)

A sample with its two read-back callbacks, made once: each stores its value, then Finish and Release.

### method `ReDefinition.Upscaler.MotionVectorAudit.Release(Sample)`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L338)

Counts one read-back as back; after the second the sample goes to the idle queue.

### method `ReDefinition.Upscaler.MotionVectorAudit.Finish(Sample)`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L348)

Once both values are in, the pixel goes into the vessel's or the ground's tally, or is rejected. A vessel
pixel counts only where its world position lies within that part's bounds, a ground pixel only away from
the vessel and short of the far plane.

### method `ReDefinition.Upscaler.MotionVectorAudit.Viewport(Matrix4x4,Vector3)`

[line 393](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L393)

Where a world position lies on the screen through a view-projection, in viewport coordinates (0 to 1).

### method `ReDefinition.Upscaler.MotionVectorAudit.Report`

[line 400](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L400)

Logs the window's results, the motion sources too when the ground is far off, and starts a new window.

### method `ReDefinition.Upscaler.MotionVectorAudit.Append(StringBuilder,Tally)`

[line 435](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L435)

One tally's part of the log line: count, mean and largest error, mean motion, worst sample, rejections.

### method `ReDefinition.Upscaler.MotionVectorAudit.Show(Vector2)`

[line 449](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L449)

A vector as "(x, y)" with two decimals, for the log.

## class `ReDefinition.Upscaler.MotionVectorAudit.Sample`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L52)

One pixel read back: where and when it was taken, what it should show, and what came back.
The pixel's world position is taken from its depth back through this frame's view-projection. Where it
lies is where it was a frame before: for a part moved by the part's change of transform, for the ground
not at all. Both positions go through this frame's and the previous frame's view-projection, as Unity's
motion vectors do, and the difference is compared with what was read.

## class `ReDefinition.Upscaler.MotionVectorAudit.Tally`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectors/MotionVectorAudit.cs#L110)

The vessel's or the ground's results over one report window.

