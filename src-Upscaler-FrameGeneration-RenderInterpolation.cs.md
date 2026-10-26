# src/Upscaler/FrameGeneration/RenderInterpolation.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs)

## class `ReDefinition.Upscaler.RenderInterpolation`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L29)

The active vessel drawn where it is between the last two physics steps rather
than where the last step left it.

KSP steps physics at 50 Hz and sets no Rigidbody.interpolation on the parts
(decompiled), so the vessel, and the camera riding on it, move only on a physics
step. At about 59 rendered frames a second, one in six has no step: the picture
stands still for it and moves on with the next (framesWithoutStep). Engines draw a
rigidbody between its last two steps for
this reason (Unity's own interpolation). That one KSP cannot have: its physics reads
part positions from the transforms, which would then lag by up to a step.

So the parts are moved only for the length of the frame's drawing (Apply, Restore).
Translation only.

The camera is never moved by itself (CameraShift).

The loaded vessels near the active one are drawn between their steps as well, each on its own way
(VesselMotionVectors.NearVessels, tracks). The vessel's way is taken against its main body (Follow).
Left alone: a jump of more than four steps' worth of its
speed or 50 m (JumpMetres), a packed vessel, IVA and map view. Only
while the rig hands frames to an upscaler or to frame generation (UpscalerRig.Feeding).

### constant `ReDefinition.Upscaler.RenderInterpolation.JumpMetres`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L35)

The least jump between two frames, in metres, that resets a vessel's track instead of drawing between steps.
Follow raises it to four steps' worth of the vessel's speed where that is more.

### constant `ReDefinition.Upscaler.RenderInterpolation.ReportSeconds`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L37)

Seconds between two log lines.

### field `ReDefinition.Upscaler.RenderInterpolation.Enabled`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L40)

The Debug switch; on at every start, off with -redefinitionProbeNoInterpolation.

### field `ReDefinition.Upscaler.RenderInterpolation.Moved.Transform`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L46)

The transform, its local position before the move, the world offset it was moved by.

### field `ReDefinition.Upscaler.RenderInterpolation.Moved.LocalPosition`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.Moved.Offset`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.Track.Vessel`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L56)

The vessel; its steps' positions relative to Reference; Reference, the root's position against the
main body that positions are taken from; this frame's offset; the frame the track was last followed in.

### field `ReDefinition.Upscaler.RenderInterpolation.Track.Interpolator`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.Track.Reference`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.Track.Offset`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.Track.Frame`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.moved`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L64)

The transforms moved this frame, in the order they were moved.

### field `ReDefinition.Upscaler.RenderInterpolation.partTransforms`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L66)

One vessel's part transforms at a time, for finding the topmost (Apply).

### field `ReDefinition.Upscaler.RenderInterpolation.tracks`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L73)

The tracks of the active vessel and the vessels near it, by vessel. The near ones are what the active
vessel dropped: boosters, fairings, a stage, which KSP makes vessels of their own as they part. Left on
their steps while the active vessel and the camera were not, they jumped against both by
up to a step's travel, back and forth from frame to frame. A dropped booster at
350 m/s jumped by up to 7 m, in the rendered frames already and doubled by frame
generation (the staging probe, Kerbal X with DLSS frame generation, 2026-10-25).

### field `ReDefinition.Upscaler.RenderInterpolation.trackOfPart`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L77)

Which track each part was drawn with the frame before, for a vessel that has just parted. Such a
vessel goes on from the steps of the one it was part of, so the frame of the split moves it as the
frame before did.

### field `ReDefinition.Upscaler.RenderInterpolation.near`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.gone`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L79)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.active`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L81)

The active vessel's track, this frame's; null while nothing is drawn between the steps.

### constant `ReDefinition.Upscaler.RenderInterpolation.RebaseMetres`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L83)

The reference follows the vessel once it is this far from it.

### field `ReDefinition.Upscaler.RenderInterpolation.appliedFrame`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L84)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.othersMax`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L91)

The log window's counts: the most vessels near the active one, frames drawn between steps, frames without
a step of their own of all seen, the active vessel's offset summed and largest, and when the window began.
Measured with the screen recording on the runway: the ground's shift between shown frames 4 to 7 px,
then twice 0, about nine times a second. Frame generation's worst frames were the ones right after such
a standstill.

### field `ReDefinition.Upscaler.RenderInterpolation.framesShifted`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L92)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.framesWithoutStep`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L93)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.framesSeen`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L94)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.offsetSum`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L95)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.offsetMax`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L96)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.windowStart`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L97)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.instance`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L100)

The running addon, for CameraShift.

### field `ReDefinition.Upscaler.RenderInterpolation.shiftCamera`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L102)

The camera CameraShift last answered for this frame, and its answer.

### field `ReDefinition.Upscaler.RenderInterpolation.cameraShift`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L103)

(with the comment of the run above)

### method `ReDefinition.Upscaler.RenderInterpolation.Start`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L106)

Hooks the first camera's cull and the restore before the next frame's physics and Update.

### method `ReDefinition.Upscaler.RenderInterpolation.OnDestroy`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L118)

Unhooks and puts any moved parts back.

### method `ReDefinition.Upscaler.RenderInterpolation.Update`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L129)

After physics, before LateUpdate: where the last step left each vessel, and
where the one before it did.

### method `ReDefinition.Upscaler.RenderInterpolation.Follow(Vessel)`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L171)

The vessel's offset for this frame. Relative to the body: Krakensbane, above a
few metres a second, keeps the vessel near the origin and moves the world
instead, the body with it, and a floating origin shift moves both. The vessel's
way against the world is the same either way. Without this, the jump rule left the vessel alone in
flight above a few metres a second: in the log it was never at work in flight, 2026-10-05. In doubles,
against a reference that follows the vessel, so that what the interpolator holds stays small.

### method `ReDefinition.Upscaler.RenderInterpolation.LateUpdate`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L217)

After every other LateUpdate (the execution order above). With the parts put
back at the end of the frame, Unity's previous matrices for the motion vectors
were the physics step's while the frame was drawn between steps. In orbit that gave
offsets of up to 43 m, the vessel's motion vectors hundreds of pixels off in
five of seven frames, and frame generation's frames smeared
(tools/analyze\_fg\_inputs.py). Put back as the next frame begins, the vectors
fit in every frame.

### method `ReDefinition.Upscaler.RenderInterpolation.OnAnyPreCull(Camera)`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L224)

As the frame's first camera culls, where the LateUpdate above did not run. Either way the parts are moved
after every other LateUpdate or at the first cull.

### method `ReDefinition.Upscaler.RenderInterpolation.Apply`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L245)

Moves the topmost part transforms of every vessel followed this frame by its track's offset, and counts the
active vessel's offset for the log. The offset is from the last step's position to the one interpolated
for this frame, (previous - current) \* (1 - alpha), alpha being the part of a step since the last one, as
Unity interpolates.

### method `ReDefinition.Upscaler.RenderInterpolation.UnderAnother(Transform)`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L268)

Whether one of the vessel's part transforms is above it: moving that one moves
this one along.

### method `ReDefinition.Upscaler.RenderInterpolation.Move(Transform,Vector3)`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L276)

Moves a transform by a world offset, noting its local position for Restore.

### method `ReDefinition.Upscaler.RenderInterpolation.CameraShift(Camera)`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L287)

How far the interpolation moved a camera this frame: the offset of the moved part
the camera hangs below, as KSP's flight camera does, nothing otherwise. The camera is never moved by
itself. Following the vessel, KSP hangs its pivot on the vessel (FlightCamera: pivot.SetParent(target)),
so it moves along with the parts. A camera that does not hang on the vessel, one standing free like
CameraTools', does not follow it and stays where it is.

### method `ReDefinition.Upscaler.RenderInterpolation.Restore`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L308)

The exact local positions back, in reverse order, as the next frame begins: before its first physics step
and its first Update.

### method `ReDefinition.Upscaler.RenderInterpolation.Report`

[line 317](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L317)

Logs the window's counts, if any frame was drawn between steps, and starts a new window.

## struct `ReDefinition.Upscaler.RenderInterpolation.Moved`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L43)

A part transform moved for this frame: its local position before, to restore exactly, and the world offset.

## class `ReDefinition.Upscaler.RenderInterpolation.Track`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/RenderInterpolation.cs#L52)

One vessel's way between its steps, against a reference that follows it.

