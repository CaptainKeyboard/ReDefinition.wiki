# src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs)

## class `ReDefinition.ReDefinitionAddon`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L13)

The diagnostics window's live strip: what runs, the frame rates, the frame time graph,
latency and load, and the search, the "Changed" filter and the reset. The texts are
made four times a second while the window is open (RefreshLiveStrip); OnGUI only reads
them.

### constant `ReDefinition.ReDefinitionAddon.SparklineWidth`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L16)

The frame time graph's size, and how many bars it draws.

### constant `ReDefinition.ReDefinitionAddon.SparklineHeight`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L17)

(with the comment of the run above)

### constant `ReDefinition.ReDefinitionAddon.SparklineBars`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L18)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.frameTimes`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L21)

The last 240 frame times (ms), when the strip is next due, and the graph's top and median, set at its refresh.

### field `ReDefinition.ReDefinitionAddon.nextStripRefresh`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L22)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.sparklineTop`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L23)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.sparklineMedian`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L24)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.runningText`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L28)

The texts the refresh makes for the strip and the pages: what runs, the frame rates, the frame times, the
latency, frame generation's technique, the low-latency mode, the presented-per-rendered ratio, the recording.

### field `ReDefinition.ReDefinitionAddon.fpsText`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L29)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.frameTimeText`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L30)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.latencyText`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L31)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.fgTechniqueText`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L32)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.lowLatencyDescription`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L33)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.rateRatioText`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L34)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.recordingState`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L35)

(with the comment of the run above)

### method `ReDefinition.ReDefinitionAddon.RunningText`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L39)

"FSR 3 + XeSS-FG 2x + XeLL": the upscaler that runs, the frame generation that
generates, what lowers the latency.

### method `ReDefinition.ReDefinitionAddon.FrameGenerationShort(string)`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L62)

KspFgTechnique's label as the strip names it: "DLSS 2x" is DLSS-G 2x, "XeSS 2x" XeSS-FG 2x.

### method `ReDefinition.ReDefinitionAddon.RefreshLiveStrip`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L70)

Makes the strip's texts afresh, at most four times a second.

### method `ReDefinition.ReDefinitionAddon.DrawLiveStrip`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L104)

The strip: what runs and the frame rate, then the graph, the frame time, latency and load lines, and the filter
controls.

### method `ReDefinition.ReDefinitionAddon.DrawFilterControls`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L131)

The search field, the "Changed" chip and the reset.

### method `ReDefinition.ReDefinitionAddon.DrawSparkline(Rect)`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L162)

The last frame times as bars, newest at the right; a frame well over the usual one is
drawn in the warning colour. Two frames to a bar (the longer of them).

