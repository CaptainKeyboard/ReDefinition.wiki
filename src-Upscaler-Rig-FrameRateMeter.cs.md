# src/Upscaler/Rig/FrameRateMeter.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/FrameRateMeter.cs)

## class `ReDefinition.Upscaler.FrameRateMeter`

[line 5](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/FrameRateMeter.cs#L5)

Running mean of the frame time. The first frames after a switch -- shader
compilation, resources -- are left out by a warmup.

### constant `ReDefinition.Upscaler.FrameRateMeter.WarmupFrames`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/FrameRateMeter.cs#L8)

Frames left out after a reset before measuring starts.

### constant `ReDefinition.Upscaler.FrameRateMeter.MinimumSamples`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/FrameRateMeter.cs#L10)

Frames measured before the mean counts.

### field `ReDefinition.Upscaler.FrameRateMeter.accumulated`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/FrameRateMeter.cs#L13)

The summed frame times in seconds, the frames in that sum, and the warmup frames skipped so far.

### field `ReDefinition.Upscaler.FrameRateMeter.samples`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/FrameRateMeter.cs#L14)

(with the comment of the run above)

### field `ReDefinition.Upscaler.FrameRateMeter.warmup`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/FrameRateMeter.cs#L15)

(with the comment of the run above)

### property `ReDefinition.Upscaler.FrameRateMeter.HasData`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/FrameRateMeter.cs#L18)

Whether enough frames are measured for the mean to be shown.

### property `ReDefinition.Upscaler.FrameRateMeter.AverageFps`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/FrameRateMeter.cs#L20)

Frames per second over the measured frames; 0 before the first.

### method `ReDefinition.Upscaler.FrameRateMeter.Sample(float)`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/FrameRateMeter.cs#L23)

Adds one frame's time in seconds, once the warmup is past; non-positive times are ignored.

### method `ReDefinition.Upscaler.FrameRateMeter.Reset`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/FrameRateMeter.cs#L41)

Forgets all frames and starts the warmup again, as after a switch.

### method `ReDefinition.Upscaler.FrameRateMeter.Describe`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/FrameRateMeter.cs#L49)

The mean as text with one decimal, "--" while it has too few frames.

