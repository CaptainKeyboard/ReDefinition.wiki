# src/Upscaler/FrameGeneration/StepInterpolator.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/StepInterpolator.cs)

## class `ReDefinition.Upscaler.StepInterpolator`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/StepInterpolator.cs#L12)

The arithmetic of RenderInterpolation, apart from KSP so the tests can run it.
From where the physics steps left a body, it gives the offset that draws it where it was
between its last two steps at this frame's time. That is Unity's own interpolation:
lerp(previous, current, alpha), alpha the part of a step since the latest
one began. A step moves the state from fixedTime to fixedTime + fixedDelta, so a
body in steady motion is drawn exactly where it is at the frame's time less one
step. Every frame moves it on, a frame without a step of its own included.

### field `ReDefinition.Upscaler.StepInterpolator.current`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/StepInterpolator.cs#L16)

Where the latest step left the body and where the one before it did, Unity's fixedTime at the last
call (-1 before the first), and whether a history is held.

### field `ReDefinition.Upscaler.StepInterpolator.previousStep`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/StepInterpolator.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Upscaler.StepInterpolator.lastFixedTime`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/StepInterpolator.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Upscaler.StepInterpolator.known`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/StepInterpolator.cs#L19)

(with the comment of the run above)

### property `ReDefinition.Upscaler.StepInterpolator.Steps`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/StepInterpolator.cs#L22)

Physics steps since the last call; 0 on a frame without one.

### method `ReDefinition.Upscaler.StepInterpolator.Reset`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/StepInterpolator.cs#L25)

Forgets the history: the next frame is drawn where its step left it.

### method `ReDefinition.Upscaler.StepInterpolator.Advance(Vector3,float,float,float)`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/StepInterpolator.cs#L32)

Once a frame, after physics: the body's position as the steps left it, and
Unity's clocks. The offset to add for this frame's drawing.

### method `ReDefinition.Upscaler.StepInterpolator.Rebase(Vector3)`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/StepInterpolator.cs#L54)

The positions it keeps moved by `delta`, as when the frame of reference it is
given positions in moves by it: the offsets go on as they were.

### method `ReDefinition.Upscaler.StepInterpolator.CopyFrom(StepInterpolator)`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/StepInterpolator.cs#L62)

Takes over another's history: a body that moved with that one until now -- a stage
the vessel has just dropped -- goes on from the same steps.

### property `ReDefinition.Upscaler.StepInterpolator.Current`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/StepInterpolator.cs#L72)

Where the last step left it, for a jump test.

### property `ReDefinition.Upscaler.StepInterpolator.Known`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/FrameGeneration/StepInterpolator.cs#L78)

Whether it holds a history: false before the first Advance and after Reset.

