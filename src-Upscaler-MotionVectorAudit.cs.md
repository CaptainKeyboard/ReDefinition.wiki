# src/Upscaler/MotionVectorAudit.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs)

### class `ReDefinition.Upscaler.MotionVectorAudit`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L41)

An instrument: whether the motion vectors every upscaler reads are right on the
active vessel and on the ground around it, logged about every ten seconds in
flight while the rig runs with the diagnostic measurements on
(ReDefinitionAddon.DebugMode).

Every fifth frame, as the scene camera culls, the capture gets readbacks of the
finished motion vectors and depth at a few pixels: the centres of three of the
vessel's parts (the root and the two farthest from its centre of mass, the
extremities) and four points low in the picture, mostly ground. From the depth
the pixel's world position is taken back through this frame's view-projection;
where it lies is where it was a frame before: for a part moved by the part's change
of transform, for the ground not at all. Both positions go through this frame's
and the previous frame's view-projection, as Unity's motion vectors do, and the
difference is compared with what was read. A vessel pixel counts only where the
position lies within that part's bounds, a ground pixel only away from the vessel
and short of the far plane. Frames with a floating origin shift or a history
reset since the frame before are left out.

The pixel's row is its viewport y times the height, as the capture's render
texture is laid out; MotionVectorCheck in the Unity project checks that
addressing against a rendered sphere. The motion vectors are the rig's
encoding, y up (ReDefinitionMotionVector).

Alongside, every frame: how far Unity's own record of the previous frame's
camera (Camera.previousViewProjectionMatrix), from which it works out the
camera's motion, places the vessel and a point 1 km ahead from where the
previous frame's camera placed them. When the ground is off by more than
SourcesFromError on average, the camera's state and everything that writes into
its frame goes to the log once a minute (CameraSurvey.WriteMotionSources).

### constant `ReDefinition.Upscaler.MotionVectorAudit.FrameSpacing`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L44)

Sampled in every fifth frame.

### constant `ReDefinition.Upscaler.MotionVectorAudit.ReportSeconds`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L46)

Seconds between two log lines.

### constant `ReDefinition.Upscaler.MotionVectorAudit.VesselPoints`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L48)

How many of the vessel's parts are sampled: the root and the farthest from the centre of mass.

### constant `ReDefinition.Upscaler.MotionVectorAudit.BoundsMargin`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L50)

Metres a part's renderer bounds are grown by on every side before a pixel's position is tested against them.

### field `ReDefinition.Upscaler.MotionVectorAudit.GroundViewport`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L53)

The four ground points, in viewport coordinates low in the picture.

### class `ReDefinition.Upscaler.MotionVectorAudit.Sample`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L59)

One pixel read back: where and when it was taken, what it should show, and what came back.

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Vessel`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L65)

A part's pixel or a ground pixel and its name for the log; the pixel's viewport position; this frame's
and the previous frame's view-projection; Motion, which takes a world position now to where it was a
frame before; the part's bounds, or the vessel's centre and radius a ground pixel must lie outside; the
texture size; then the depth and motion vector read back (NaN until they came) and whether a read failed.

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Name`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Viewport`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.InverseViewProjection`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.ViewProjection`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.PreviousViewProjection`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Motion`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Bounds`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.VesselCenter`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.VesselRadius`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L74)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Size`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L75)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Depth`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L76)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Read`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L77)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Failed`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.Pending`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L83)

Kept and used again, with its read-backs' callbacks: back once both came,
and taken again only some frames later. A camera that renders twice in a
frame (a supersized screenshot) runs the capture buffer twice; the
callbacks past the two awaited find Pending at 0 and change nothing.

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.ReleasedFrame`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L84)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.DepthRead`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L85)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Sample.MotionRead`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L86)

(with the comment of the run above)

### method `ReDefinition.Upscaler.MotionVectorAudit.Sample.Clear`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L89)

As a new one.

### field `ReDefinition.Upscaler.MotionVectorAudit.idleSamples`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L109)

Samples whose read-backs are both back, oldest first, to be taken again.

### constant `ReDefinition.Upscaler.MotionVectorAudit.ReuseAfterFrames`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L111)

Frames a released sample waits before it is used again, so a late second callback finds it unchanged.

### field `ReDefinition.Upscaler.MotionVectorAudit.partRenderers`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L113)

A part's renderers, read into this list rather than a new array each time.

### class `ReDefinition.Upscaler.MotionVectorAudit.Tally`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L116)

The vessel's or the ground's results over one report window.

### field `ReDefinition.Upscaler.MotionVectorAudit.Tally.Count`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L120)

Samples counted and those not on the vessel or ground; the error's sum and maximum and the expected
motion's sum, in pixels; the worst sample as text for the log.

### field `ReDefinition.Upscaler.MotionVectorAudit.Tally.Rejected`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Tally.ErrorSum`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L122)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Tally.ErrorMax`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L123)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Tally.MotionSum`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L124)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.Tally.Worst`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L125)

(with the comment of the run above)

### method `ReDefinition.Upscaler.MotionVectorAudit.Tally.Clear`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L128)

Empties the tally for the next window.

### constant `ReDefinition.Upscaler.MotionVectorAudit.SourcesFromError`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L140)

The ground's mean error, in pixels, above which the motion sources are logged.

### constant `ReDefinition.Upscaler.MotionVectorAudit.SourcesInterval`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L142)

Seconds between two logs of the motion sources.

### field `ReDefinition.Upscaler.MotionVectorAudit.vessel`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L145)

The vessel's results in this window.

### field `ReDefinition.Upscaler.MotionVectorAudit.unityPreviousOff`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L147)

The most Unity's previous camera was off in this window, in pixels, and over how many frames.

### field `ReDefinition.Upscaler.MotionVectorAudit.unityPreviousFrames`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L148)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.nextSources`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L150)

When the motion sources may be logged again.

### field `ReDefinition.Upscaler.MotionVectorAudit.reportCamera`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L152)

The scene camera of the last frame, whose motion sources are logged.

### field `ReDefinition.Upscaler.MotionVectorAudit.ground`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L154)

The ground's results in this window.

### field `ReDefinition.Upscaler.MotionVectorAudit.parts`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L156)

The sampled parts, their transforms in the frame before, and the vessel they were chosen on.

### field `ReDefinition.Upscaler.MotionVectorAudit.previousPart`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L157)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.partsOf`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L158)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.previousViewProjection`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L160)

The frame before's view-projection and frame number, to tell a continuous frame.

### field `ReDefinition.Upscaler.MotionVectorAudit.previousFrame`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L161)

(with the comment of the run above)

### field `ReDefinition.Upscaler.MotionVectorAudit.skippedFrames`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L163)

Frames left out in this window for an origin shift, a reset or a gap.

### field `ReDefinition.Upscaler.MotionVectorAudit.windowStart`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L165)

When this report window began (-1: not yet).

### method `ReDefinition.Upscaler.MotionVectorAudit.Record(CommandBuffer,Camera,RenderTexture,RenderTexture,Vector2Int)`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L169)

In the scene camera's OnPreCull, after the motion vector hooks: the readbacks
go at the end of the capture, which has written the motion vectors by then.

### method `ReDefinition.Upscaler.MotionVectorAudit.ChooseParts(Vessel)`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L254)

The parts to sample on a newly active vessel: its root, then the farthest from its centre of mass.

### method `ReDefinition.Upscaler.MotionVectorAudit.PartBounds(Part,Bounds)`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L269)

The world bounds of a part's enabled renderers, particles aside, grown by BoundsMargin; false if it has none.

### method `ReDefinition.Upscaler.MotionVectorAudit.Issue(CommandBuffer,RenderTexture,RenderTexture,Sample)`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L286)

Snaps the sample to its pixel and asks the capture for that pixel's depth and motion vector.

### method `ReDefinition.Upscaler.MotionVectorAudit.TakeSample`

[line 298](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L298)

The oldest idle sample once it has waited ReuseAfterFrames, cleared; otherwise a new one.

### method `ReDefinition.Upscaler.MotionVectorAudit.NewSample`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L308)

A sample with its two read-back callbacks, made once: each stores its value, then Finish and Release.

### method `ReDefinition.Upscaler.MotionVectorAudit.Release(Sample)`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L338)

Counts one read-back as back; after the second the sample goes to the idle queue.

### method `ReDefinition.Upscaler.MotionVectorAudit.Finish(Sample)`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L348)

Once both values are in: the pixel's world position from its depth, the motion it should show, and the
difference to what was read into the vessel's or the ground's tally -- or a rejection where the position
lies at the far plane, off the part or on the vessel.

### method `ReDefinition.Upscaler.MotionVectorAudit.Viewport(Matrix4x4,Vector3)`

[line 393](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L393)

Where a world position lies on the screen through a view-projection, in viewport coordinates (0 to 1).

### method `ReDefinition.Upscaler.MotionVectorAudit.Report`

[line 400](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L400)

Logs the window's results, the motion sources too when the ground is far off, and starts a new window.

### method `ReDefinition.Upscaler.MotionVectorAudit.Append(StringBuilder,Tally)`

[line 435](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L435)

One tally's part of the log line: count, mean and largest error, mean motion, worst sample, rejections.

### method `ReDefinition.Upscaler.MotionVectorAudit.Show(Vector2)`

[line 449](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/MotionVectorAudit.cs#L449)

A vector as "(x, y)" with two decimals, for the log.

