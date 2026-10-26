# src/Upscaler/UpscalerRig.CameraMotion.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs)

### class `ReDefinition.Upscaler.UpscalerRig`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L13)

The rig's part for the camera: the instrument for camera motion and the
floating origin, and the Debug switch for fast turns. The cuts that reset the
history: CameraCuts and SharedFrame.

### field `ReDefinition.Upscaler.UpscalerRig.RecordFastTurns`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L17)

The Debug switch that asks the proxy for its motion vector check on every
fast camera turn (RecordFastTurn); off at every start.

### constant `ReDefinition.Upscaler.UpscalerRig.FastTurnDegrees`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L18)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.UpscalerRig.TurnRecordSpacing`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L20)

Each check reads the frame back and scans it under the proxy's lock.

### field `ReDefinition.Upscaler.UpscalerRig.nextTurnRecord`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.pendingTurnLine`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L22)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.UpscalerRig.MotionReportSeconds`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L45)

An instrument: numbers for two open questions of
docs/reference/graphics-mod-compatibility.md, logged about every ten seconds
while the rig dispatches with the diagnostic measurements on.

The camera: in ordinary frames -- no cut, no origin shift -- its
largest turn (roll included) and its largest move against the
camera's target, each with the frame time it happened in, so a hitch
cannot pass for a jump. At the cuts that reset the history, the turn and the
jump in world space: across a change of target, a move against the
target compares two different targets and means nothing. This
measures KSP's own camera, which rides on its target; a free camera
such as CameraTools' holds still while the target flies on and would
need a measure of its own.

The floating origin: KSP re-centres it when the vessel strays too
far, and with Krakensbane engaged it shifts on every physics tick
(FloatingOrigin.FixedUpdate and Krakensbane, decompiled). Counted in
rendered frames that contained a shift, next to the ticks, with the
re-centring offset and the Krakensbane step apart -- and, when the
shifts are rare, the frame numbers, which are the proxy's own: its
check lines read "HUD-less check (frame N ...)".

### constant `ReDefinition.Upscaler.UpscalerRig.ShiftFramesListed`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.motionWindowStart`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.motionSampleValid`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.instrumentFailed`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.lastRotation`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.lastPosition`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.lastRelativePosition`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.lastSampleTarget`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.sampledFrames`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.largestTurn`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.largestTurnDt`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.largestMove`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.largestMoveDt`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.detectedCuts`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.largestCutTurn`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.largestCutJump`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L61)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.shiftedSinceLastSample`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.shiftTicks`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.framesWithShift`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.largestOffset`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.largestKrakensbaneStep`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.shiftFrames`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L67)

(with the comment of the run above)

### method `ReDefinition.Upscaler.UpscalerRig.OnFloatingOriginShift(Vector3d,Vector3d)`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L72)

offset moves the active vessel, the camera and nearby physics
objects; offset + nonFrame moves the bodies. nonFrame is the
Krakensbane step (FloatingOrigin.setOffset, decompiled).

### method `ReDefinition.Upscaler.UpscalerRig.SampleCameraMotion(bool)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L83)

Called at the end of Present, once the frame is out.

### method `ReDefinition.Upscaler.UpscalerRig.RecordFastTurn(float,float,bool)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L137)

The Debug switch for the motion vectors in flight: a fast turn asks the proxy
for its motion vector check at once rather than on its ten-second rhythm,
and a line says what the camera did, with its frame number: the check starts
in this frame or one of the next, and the proxy's check line names the frame
it was written in, a few frames later. Also in frames the
floating origin shifted, which in flight is nearly all of them. With frame
generation only: the check reads its inputs. Written from Update, not here in
Present, where a log write would show in the frames being checked.

### method `ReDefinition.Upscaler.UpscalerRig.ReportCameraMotionIfDue(bool)`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerRig.CameraMotion.cs#L154)

From Update, not from the render path: a log write there would show
up in the very frame times the proxy reports on the same rhythm.
Forced at teardown, so a rebuilt rig does not swallow its last window.

