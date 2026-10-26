# src/Bridges/ReflexFrames.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs)

### class `ReDefinition.Bridges.ReflexFrames`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L32)

NVIDIA Reflex and PC latency for the game's frames, which DLSS frame
generation requires ("It is required for sl.reflex to be integrated",
ProgrammingGuideDLSS\_G.md 8.0). The proxy marks Present; the frame's
simulation is the main thread's, and only it can mark it.

Two systems in Unity's player loop. The last of PostLateUpdate -- the frame
handed to the render thread, its Present included -- begins the next frame
before Windows' messages are taken for it: Reflex's sleep and
eSimulationStart under a new frame index (KspReflexFrameStart), and the index
to the render thread as render event 40, ahead of every Direct3D call of the
frame, for its Present. The one after PreLateUpdate's LateUpdate ends the
simulation (KspReflexSimulationEnd); what follows is rendering.

While Streamline has its device -- a swapchain made through it, the one DLSS
frame generation presents with -- or the proxy follows the game's frames for its
own low latency where it does not -- NVIDIA Reflex through NVAPI, AMD Anti-Lag 2,
Intel XeLL, whose frame ids XeSS frame generation presents under (the proxy's
LowLatency.h) -- the proxy answers with an index; otherwise with 0, and nothing
more is sent. Without the proxy, or with one older than
the mod, both systems go quiet for the session.

### constant `ReDefinition.Bridges.ReflexFrames.Proxy`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L35)

The proxy's file name, and the render event that carries a frame's index to its Present.

### constant `ReDefinition.Bridges.ReflexFrames.FrameEvent`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L36)

(with the comment of the run above)

### method `ReDefinition.Bridges.ReflexFrames.KspReflexFrameStart`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L39)

Reflex's sleep and the frame's simulation start; the frame's index, or 0 where nothing marks frames.

### method `ReDefinition.Bridges.ReflexFrames.KspReflexSimulationEnd(uint)`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L43)

The end of the frame's simulation, under the index KspReflexFrameStart gave.

### method `ReDefinition.Bridges.ReflexFrames.KspFgGetRenderEventFunc`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L47)

The proxy's render event callback, shared with frame generation and the upscalers.

### method `ReDefinition.Bridges.ReflexFrames.KspLowLatency(StringBuilder,int)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L52)

What lowers the latency, as text, and which: 1 Reflex through NVAPI, 2 Streamline's Reflex, 3 AMD
Anti-Lag 2, 4 Intel XeLL, 0 none.

### field `ReDefinition.Bridges.ReflexFrames.latencyBuffer`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L57)

LowLatencyText's answer: the text it is read into, the kind and text last read and the text shown;
and whether the proxy lacks the export.

### field `ReDefinition.Bridges.ReflexFrames.shownLatencyKind`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Bridges.ReflexFrames.shownLatencySource`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Bridges.ReflexFrames.shownLatency`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Bridges.ReflexFrames.latencyMissing`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L61)

(with the comment of the run above)

### method `ReDefinition.Bridges.ReflexFrames.LowLatencyText`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L66)

What lowers the latency, for the settings row, made anew only when the
proxy's answer changes: the row asks every frame. Null without the proxy or
its export.

### method `ReDefinition.Bridges.ReflexFrames.LowLatencyName`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L93)

What lowers the latency in a word for the diagnostics window's strip: "Reflex",
"Anti-Lag 2" or "XeLL" (KspLowLatency's kind); null where nothing does or without the
proxy.

### method `ReDefinition.Bridges.ReflexFrames.KspLatencyMeasure(double,double)`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L107)

The latency measure's median and 90th percentile in milliseconds; how many frames they rest on.

### field `ReDefinition.Bridges.ReflexFrames.measureMissing`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L111)

Set once the proxy lacks KspLatencyMeasure, so it is not asked again.

### method `ReDefinition.Bridges.ReflexFrames.LatencyMeasure(double,double)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L116)

The proxy's last latency report (LowLatency::Measure), from the frame's start to the
GPU's end of its Present, in milliseconds; how many frames it rests on, 0 before the
first report, or without the proxy or its export.

### method `ReDefinition.Bridges.ReflexFrames.Same(StringBuilder,string)`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L133)

Whether the builder holds the same text, compared without making a string of it.

### struct `ReDefinition.Bridges.ReflexFrames.ReDefinitionReflexFrameStart`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L144)

The loop tells systems apart by type; Unity's profiler shows the names.

### struct `ReDefinition.Bridges.ReflexFrames.ReDefinitionReflexSimulationEnd`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L146)

The system that ends the frame's simulation, after LateUpdate.

### field `ReDefinition.Bridges.ReflexFrames.missing`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L150)

Set once the proxy lacks the exports or a call failed: both systems go quiet. The render event, the
buffer that sends the index, the frame's index from BeginFrame (0 for none), and whether it was logged.

### field `ReDefinition.Bridges.ReflexFrames.renderEvent`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L151)

(with the comment of the run above)

### field `ReDefinition.Bridges.ReflexFrames.buffer`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L152)

(with the comment of the run above)

### field `ReDefinition.Bridges.ReflexFrames.frame`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L153)

(with the comment of the run above)

### field `ReDefinition.Bridges.ReflexFrames.logged`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L154)

(with the comment of the run above)

### method `ReDefinition.Bridges.ReflexFrames.Install`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L157)

From the addon's Awake.

### method `ReDefinition.Bridges.ReflexFrames.Contains(PlayerLoopSystem,Type)`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L183)

Whether the system or one beneath it is of the type.

### method `ReDefinition.Bridges.ReflexFrames.InsertAfter(PlayerLoopSystem,Type,Type,PlayerLoopSystem.UpdateFunction)`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L195)

The new system right after the anchor's, wherever in the loop that stands; false where there is none.

### method `ReDefinition.Bridges.ReflexFrames.Append(PlayerLoopSystem,Type,Type,PlayerLoopSystem.UpdateFunction)`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L217)

As the last of the parent's systems.

### method `ReDefinition.Bridges.ReflexFrames.BeginFrame`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L241)

Both run inside Unity's player loop: nothing may escape.

### method `ReDefinition.Bridges.ReflexFrames.EndSimulation`

[line 284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/ReflexFrames.cs#L284)

The frame's simulation is done: rendering follows.

