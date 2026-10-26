# src/Upscaler/Rig/UpscalerRig.CameraMotion.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs)

## class `ReDefinition.Upscaler.UpscalerRig`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L13)

The rig's part for the camera: the instrument for camera motion and the
floating origin, and the Debug switch for fast turns. The cuts that reset the
history: CameraCuts and SharedFrame.

### field `ReDefinition.Upscaler.UpscalerRig.RecordFastTurns`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L17)

The Debug switch that asks the proxy for its motion vector check on every
fast camera turn (RecordFastTurn); off at every start.

### constant `ReDefinition.Upscaler.UpscalerRig.FastTurnDegrees`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L18)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.UpscalerRig.TurnRecordSpacing`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L20)

Each check reads the frame back and scans it under the proxy's lock.

### field `ReDefinition.Upscaler.UpscalerRig.nextTurnRecord`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.pendingTurnLine`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L22)

(with the comment of the run above)

### constant `ReDefinition.Upscaler.UpscalerRig.MotionReportSeconds`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L27)

An instrument: numbers for two open questions of
docs/reference/graphics-mod-compatibility.md, logged about every ten seconds
while the rig dispatches with the diagnostic measurements on.

### constant `ReDefinition.Upscaler.UpscalerRig.ShiftFramesListed`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.motionWindowStart`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.motionSampleValid`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.instrumentFailed`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.lastRotation`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.lastPosition`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.lastRelativePosition`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.lastSampleTarget`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.sampledFrames`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.largestTurn`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L46)

The camera: in ordinary frames (no cut, no origin shift) its
largest turn (roll included) and its largest move against the
camera's target. Each comes with the frame time it happened in, so a hitch
cannot pass for a jump. At the cuts that reset the history, the turn and the
jump in world space: across a change of target, a move against the
target compares two different targets and means nothing. This
measures KSP's own camera, which rides on its target. A free camera
such as CameraTools' holds still while the target flies on and would
need a measure of its own.

### field `ReDefinition.Upscaler.UpscalerRig.largestTurnDt`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.largestMove`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.largestMoveDt`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.detectedCuts`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.largestCutTurn`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.largestCutJump`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.shiftedSinceLastSample`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L60)

The floating origin: KSP re-centres it when the vessel strays too
far, and with Krakensbane engaged it shifts on every physics tick
(FloatingOrigin.FixedUpdate and Krakensbane, decompiled). It is counted in
rendered frames that contained a shift, next to the ticks, with the
re-centring offset and the Krakensbane step apart. When the
shifts are rare, the frame numbers are listed too. They are the proxy's own: its
check lines read "HUD-less check (frame N ...)".

### field `ReDefinition.Upscaler.UpscalerRig.shiftTicks`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L61)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.framesWithShift`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.largestOffset`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.largestKrakensbaneStep`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerRig.shiftFrames`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L65)

(with the comment of the run above)

### method `ReDefinition.Upscaler.UpscalerRig.OnFloatingOriginShift(Vector3d,Vector3d)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L70)

offset moves the active vessel, the camera and nearby physics
objects; offset + nonFrame moves the bodies. nonFrame is the
Krakensbane step (FloatingOrigin.setOffset, decompiled).

### method `ReDefinition.Upscaler.UpscalerRig.SampleCameraMotion(bool)`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L81)

Called at the end of Present, once the frame is out.

### method `ReDefinition.Upscaler.UpscalerRig.RecordFastTurn(float,float,bool)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L135)

The Debug switch for the motion vectors in flight: a fast turn asks the proxy
for its motion vector check at once rather than on its ten-second rhythm.
A line says what the camera did, with its frame number. The check starts
in this frame or one of the next, and the proxy's check line names the frame
it was written in, a few frames later. Also in frames the
floating origin shifted, nearly all of them in flight. With frame
generation only: the check reads its inputs. Written from Update, not here in
Present, where a log write would show in the frames being checked.

### method `ReDefinition.Upscaler.UpscalerRig.ReportCameraMotionIfDue(bool)`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerRig.CameraMotion.cs#L152)

From Update, not from the render path: a log write there would show
up in the very frame times the proxy reports on the same rhythm.
Forced at teardown, so a rebuilt rig does not swallow its last window.

