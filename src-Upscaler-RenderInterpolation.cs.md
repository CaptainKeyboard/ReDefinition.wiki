# src/Upscaler/RenderInterpolation.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs)

### class `ReDefinition.Upscaler.RenderInterpolation`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L51)

The active vessel drawn where it is between the last two physics steps rather
than where the last step left it.

KSP steps physics at 50 Hz and sets no Rigidbody.interpolation on the parts
(decompiled), so the vessel, and the camera riding on it, move only on a physics
step. At about 59 rendered frames a second, one in six has no step: the picture
stands still for it and moves on with the next. Measured with the screen recording
on the runway: the ground's shift between shown frames 4 to 7 px, then twice 0,
about nine times a second; frame generation's worst frames were the ones right
after such a standstill. Engines draw a rigidbody between its last two steps for
this reason (Unity's own interpolation). That one KSP cannot have: its physics reads
part positions from the transforms, which would then lag by up to a step.

So only for the length of the frame's drawing: after every other LateUpdate (or,
where that did not run, as the first camera culls), the vessel's topmost part
transforms are moved by the offset from the last step's
position to the one interpolated for this frame, (previous - current) \*
(1 - alpha), alpha being the part of a step since the last one, as Unity
interpolates; as the next frame begins, before its first physics step and its
first Update, their local positions go back exactly as they were. Translation
only.

The camera is never moved by itself. Following the vessel, KSP hangs its pivot
on the vessel (FlightCamera: pivot.SetParent(target)), so it moves along with the
parts; a camera that does not hang on the vessel -- one standing free, CameraTools'
-- does not follow it and stays where it is.

The loaded vessels near the active one -- what it dropped: boosters, fairings, a
stage, which KSP makes vessels of their own as they part -- are drawn between their
steps as well, each on its own way (VesselMotionVectors.NearVessels). Left on their
steps while the active vessel and the camera were not, they jumped against both by
up to a step's travel, back and forth from frame to frame: a dropped booster at
350 m/s by up to 7 m, in the rendered frames already and doubled by frame
generation (the staging probe, Kerbal X with DLSS frame generation, 2026-10-25). A
vessel that has just parted goes on from the steps of the one it was part of, so
the frame of the split moves it as the frame before did.

The vessel's way is taken against its main body, so that it holds where Krakensbane
moves the world instead of the vessel (in flight above a few metres a second, where
it was left alone before: in the log never at work in flight, 2026-10-05) and over a
floating origin shift. Left alone: a jump of more than four steps' worth of its
speed or 50 m, a packed vessel, IVA and map view. Only
while the rig hands frames to an upscaler or to frame generation (UpscalerRig.Feeding).

### constant `ReDefinition.Upscaler.RenderInterpolation.JumpMetres`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L56)

The least jump between two frames, in metres, that resets a vessel's track instead of drawing between steps.

### constant `ReDefinition.Upscaler.RenderInterpolation.ReportSeconds`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L58)

Seconds between two log lines.

### field `ReDefinition.Upscaler.RenderInterpolation.Enabled`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L61)

The Debug switch; on at every start, off with -redefinitionProbeNoInterpolation.

### struct `ReDefinition.Upscaler.RenderInterpolation.Moved`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L64)

A part transform moved for this frame: its local position before, to restore exactly, and the world offset.

### field `ReDefinition.Upscaler.RenderInterpolation.Moved.Transform`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L67)

The transform, its local position before the move, the world offset it was moved by.

### field `ReDefinition.Upscaler.RenderInterpolation.Moved.LocalPosition`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.Moved.Offset`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L69)

(with the comment of the run above)

### class `ReDefinition.Upscaler.RenderInterpolation.Track`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L73)

One vessel's way between its steps, against a reference that follows it.

### field `ReDefinition.Upscaler.RenderInterpolation.Track.Vessel`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L77)

The vessel; its steps' positions relative to Reference; Reference, the root's position against the
main body that positions are taken from; this frame's offset; the frame the track was last followed in.

### field `ReDefinition.Upscaler.RenderInterpolation.Track.Interpolator`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.Track.Reference`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L79)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.Track.Offset`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L80)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.Track.Frame`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.moved`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L85)

The transforms moved this frame, in the order they were moved.

### field `ReDefinition.Upscaler.RenderInterpolation.partTransforms`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L87)

One vessel's part transforms at a time, for finding the topmost (Apply).

### field `ReDefinition.Upscaler.RenderInterpolation.tracks`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L89)

The tracks of the active vessel and the vessels near it, by vessel.

### field `ReDefinition.Upscaler.RenderInterpolation.trackOfPart`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L91)

Which track each part was drawn with the frame before, for a vessel that has just parted.

### field `ReDefinition.Upscaler.RenderInterpolation.near`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L92)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.gone`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L93)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.active`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L95)

The active vessel's track, this frame's; null while nothing is drawn between the steps.

### constant `ReDefinition.Upscaler.RenderInterpolation.RebaseMetres`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L97)

The reference follows the vessel once it is this far from it.

### field `ReDefinition.Upscaler.RenderInterpolation.appliedFrame`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L98)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.othersMax`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L102)

The log window's counts: the most vessels near the active one, frames drawn between steps, frames without
a step of their own of all seen, the active vessel's offset summed and largest, and when the window began.

### field `ReDefinition.Upscaler.RenderInterpolation.framesShifted`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.framesWithoutStep`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L104)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.framesSeen`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L105)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.offsetSum`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L106)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.offsetMax`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L107)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.windowStart`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L108)

(with the comment of the run above)

### field `ReDefinition.Upscaler.RenderInterpolation.instance`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L111)

The running addon, for CameraShift.

### field `ReDefinition.Upscaler.RenderInterpolation.shiftCamera`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L113)

The camera CameraShift last answered for this frame, and its answer.

### field `ReDefinition.Upscaler.RenderInterpolation.cameraShift`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L114)

(with the comment of the run above)

### method `ReDefinition.Upscaler.RenderInterpolation.Start`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L117)

Hooks the first camera's cull and the restore before the next frame's physics and Update.

### method `ReDefinition.Upscaler.RenderInterpolation.OnDestroy`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L129)

Unhooks and puts any moved parts back.

### method `ReDefinition.Upscaler.RenderInterpolation.Update`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L140)

After physics, before LateUpdate: where the last step left each vessel, and
where the one before it did.

### method `ReDefinition.Upscaler.RenderInterpolation.Follow(Vessel)`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L181)

The vessel's offset for this frame. Relative to the body: Krakensbane, above a
few metres a second, keeps the vessel near the origin and moves the world
instead, the body with it, and a floating origin shift moves both; the vessel's
way against the world is the same either way. In doubles, against a reference
that follows the vessel, so that what the interpolator holds stays small.

### method `ReDefinition.Upscaler.RenderInterpolation.LateUpdate`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L227)

After every other LateUpdate (the execution order above). With the parts put
back at the end of the frame, Unity's previous matrices for the motion vectors
were the physics step's while the frame was drawn between steps: in orbit,
offsets of up to 43 m, the vessel's motion vectors hundreds of pixels off in
five of seven frames, and frame generation's frames smeared
(tools/analyze\_fg\_inputs.py). Put back as the next frame begins, the vectors
fit in every frame.

### method `ReDefinition.Upscaler.RenderInterpolation.OnAnyPreCull(Camera)`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L233)

As the frame's first camera culls, where the LateUpdate above did not run.

### method `ReDefinition.Upscaler.RenderInterpolation.Apply`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L252)

Moves the topmost part transforms of every vessel followed this frame by its track's offset, and counts the
active vessel's offset for the log.

### method `ReDefinition.Upscaler.RenderInterpolation.UnderAnother(Transform)`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L275)

Whether one of the vessel's part transforms is above it: moving that one moves
this one along.

### method `ReDefinition.Upscaler.RenderInterpolation.Move(Transform,Vector3)`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L283)

Moves a transform by a world offset, noting its local position for Restore.

### method `ReDefinition.Upscaler.RenderInterpolation.CameraShift(Camera)`

[line 291](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L291)

How far the interpolation moved a camera this frame: the offset of the moved part
the camera hangs below, as KSP's flight camera does, nothing otherwise.

### method `ReDefinition.Upscaler.RenderInterpolation.Restore`

[line 311](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L311)

The exact local positions back, in reverse order, before the next physics step.

### method `ReDefinition.Upscaler.RenderInterpolation.Report`

[line 320](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/RenderInterpolation.cs#L320)

Logs the window's counts, if any frame was drawn between steps, and starts a new window.

