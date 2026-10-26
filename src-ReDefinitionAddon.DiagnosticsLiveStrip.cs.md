# src/ReDefinitionAddon.DiagnosticsLiveStrip.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs)

### class `ReDefinition.ReDefinitionAddon`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L12)

The diagnostics window's live strip: what runs, the frame rates, the frame time graph,
latency and load, and the search, the "Changed" filter and the reset. The texts are
made four times a second while the window is open (RefreshLiveStrip); OnGUI only reads
them.

### constant `ReDefinition.ReDefinitionAddon.SparklineWidth`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L15)

The frame time graph's size, and how many bars it draws.

### constant `ReDefinition.ReDefinitionAddon.SparklineHeight`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L16)

(with the comment of the run above)

### constant `ReDefinition.ReDefinitionAddon.SparklineBars`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L17)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.frameTimes`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L20)

The last 240 frame times (ms), when the strip is next due, and the graph's top and median, set at its refresh.

### field `ReDefinition.ReDefinitionAddon.nextStripRefresh`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L21)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.sparklineTop`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L22)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.sparklineMedian`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L23)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.runningText`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L27)

The texts the refresh makes for the strip and the pages: what runs, the frame rates, the frame times, the
latency, frame generation's technique, the low-latency mode, the presented-per-rendered ratio, the recording.

### field `ReDefinition.ReDefinitionAddon.fpsText`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L28)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.frameTimeText`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L29)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.latencyText`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L30)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.fgTechniqueText`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L31)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.lowLatencyDescription`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L32)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.rateRatioText`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L33)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.recordingState`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L34)

(with the comment of the run above)

### method `ReDefinition.ReDefinitionAddon.RunningText`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L38)

"FSR 3 + XeSS-FG 2x + XeLL": the upscaler that runs, the frame generation that
generates, what lowers the latency.

### method `ReDefinition.ReDefinitionAddon.FrameGenerationShort(string)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L61)

KspFgTechnique's label as the strip names it: "DLSS 2x" is DLSS-G 2x, "XeSS 2x" XeSS-FG 2x.

### method `ReDefinition.ReDefinitionAddon.RefreshLiveStrip`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L69)

Makes the strip's texts afresh, at most four times a second.

### method `ReDefinition.ReDefinitionAddon.DrawLiveStrip`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L103)

The strip: what runs and the frame rate, then the graph, the frame time, latency and load lines, and the filter
controls.

### method `ReDefinition.ReDefinitionAddon.DrawFilterControls`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L130)

The search field, the "Changed" chip and the reset.

### method `ReDefinition.ReDefinitionAddon.DrawSparkline(Rect)`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.DiagnosticsLiveStrip.cs#L161)

The last frame times as bars, newest at the right; a frame well over the usual one is
drawn in the warning colour. Two frames to a bar (the longer of them).

