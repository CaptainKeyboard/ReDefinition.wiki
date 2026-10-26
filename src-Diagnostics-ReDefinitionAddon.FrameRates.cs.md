# src/Diagnostics/ReDefinitionAddon.FrameRates.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs)

## class `ReDefinition.ReDefinitionAddon`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L10)

The add-on's part for the frame rates the window compares: with and without
the upscaler, rendered and presented, and the load behind them.

### field `ReDefinition.ReDefinitionAddon.meterOn`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L13)

The frame times with the upscaler running, and with it switched off, for FrameRateComparison.

### field `ReDefinition.ReDefinitionAddon.meterOff`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L14)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.renderedFps`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L20)

The frame rates the window's strip shows, measured once a second
(UpdateFrameRates): the frames the game renders, and the frames the swapchain
presents, which are more while frame generation generates; negative until the
first second is out.

### field `ReDefinition.ReDefinitionAddon.shownFps`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L21)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.presentedPerRendered`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L23)

Presented per rendered frame over the last second, 0 while the proxy counts none.

### field `ReDefinition.ReDefinitionAddon.fpsFrames`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L24)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.fpsWindowStart`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L25)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.countedRendered`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L26)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.countedPresented`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L27)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.counted`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L28)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.loadText`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L29)

(with the comment of the run above)

### method `ReDefinition.ReDefinitionAddon.UpdateFrameRates`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L37)

The window's frame rates: the frames the game renders, counted
here, and the frames the swapchain presented while frame generation generates. The
presented frames include generated ones and come from the proxy's running
totals (KspFgCounters), read at the start and the end of the same second.
Taken once a second, so the number can be read; and every frame's time
for the strip's graph.

### method `ReDefinition.ReDefinitionAddon.DescribeLoad`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L87)

The load line: the main thread's, the render thread's and the GPU's share of the frame, or why there is none.

### method `ReDefinition.ReDefinitionAddon.Percent(float)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L108)

A share as a whole percentage; "n/a" where the proxy could not read it.

### method `ReDefinition.ReDefinitionAddon.FrameRateComparison`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.FrameRates.cs#L115)

The frame rate with the upscaler on against off (FrameRateMeter). A rig
for frame generation alone counts as neither.

