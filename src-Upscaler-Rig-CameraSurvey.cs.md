# src/Upscaler/Rig/CameraSurvey.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraSurvey.cs)

## class `ReDefinition.Upscaler.CameraSurvey`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraSurvey.cs#L11)

Which cameras exist, in what order, drawing into what -- into KSP.log on
its hotkey (the Keys tab), for a camera stack that behaves unexpectedly.

### method `ReDefinition.Upscaler.CameraSurvey.Write`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraSurvey.cs#L16)

Which cameras exist, in what order, drawing into what -- for a camera
stack that behaves unexpectedly. FXCamera, for one, draws at depth 3,
after the upscaler's presenter.

### method `ReDefinition.Upscaler.CameraSurvey.WriteMotionSources(Camera)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/CameraSurvey.cs#L45)

What decides the scene camera's motion vectors, for motion vectors that do not
follow the camera (MotionVectorAudit). It logs the camera's state, the command buffers on each
of its events, the motion vector shader, and the globals Scatterer's
replacement for it reads.

