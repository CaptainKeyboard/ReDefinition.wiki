# src/Proxy/ReflexFrames.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs)

## class `ReDefinition.Proxy.ReflexFrames`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L30)

NVIDIA Reflex and PC latency for the game's frames, which DLSS frame
generation requires ("It is required for sl.reflex to be integrated",
ProgrammingGuideDLSS\_G.md 8.0). The proxy marks Present; the frame's
simulation is the main thread's, and only it can mark it.

Two systems in Unity's player loop. The last of PostLateUpdate begins the next frame
before Windows' messages are taken for it. By then the frame is handed to the render thread,
its Present included. It starts Reflex's sleep and
eSimulationStart under a new frame index (KspReflexFrameStart), and sends the index
to the render thread as render event 40, ahead of every Direct3D call of the
frame, for its Present. The one after PreLateUpdate's LateUpdate ends the
simulation (KspReflexSimulationEnd). What follows is rendering.

The proxy answers with an index while Streamline has its device (a swapchain made through it, the one DLSS
frame generation presents with). Where it does not, it answers with an index while it follows the game's
frames for its own low latency: NVIDIA Reflex through NVAPI, AMD Anti-Lag 2 or Intel XeLL (KspLowLatency).
Otherwise it answers with 0, and nothing more is sent. Without the proxy, or with one older than
the mod, both systems go quiet for the session.

### constant `ReDefinition.Proxy.ReflexFrames.Proxy`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L33)

The proxy's file name, and the render event that carries a frame's index to its Present.

### constant `ReDefinition.Proxy.ReflexFrames.FrameEvent`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L34)

(with the comment of the run above)

### method `ReDefinition.Proxy.ReflexFrames.KspReflexFrameStart`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L37)

Reflex's sleep and the frame's simulation start; the frame's index, or 0 where nothing marks frames.

### method `ReDefinition.Proxy.ReflexFrames.KspReflexSimulationEnd(uint)`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L41)

The end of the frame's simulation, under the index KspReflexFrameStart gave.

### method `ReDefinition.Proxy.ReflexFrames.KspFgGetRenderEventFunc`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L45)

The proxy's render event callback, shared with frame generation and the upscalers.

### method `ReDefinition.Proxy.ReflexFrames.KspLowLatency(StringBuilder,int)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L51)

What lowers the latency, as text, and which: 1 Reflex through NVAPI, 2 Streamline's Reflex, 3 AMD
Anti-Lag 2, 4 Intel XeLL (whose frame ids XeSS frame generation presents under, the proxy's LowLatency.h),
0 none.

### field `ReDefinition.Proxy.ReflexFrames.latencyBuffer`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L56)

LowLatencyText's answer: the text it is read into, the kind and text last read and the text shown;
and whether the proxy lacks the export.

### field `ReDefinition.Proxy.ReflexFrames.shownLatencyKind`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Proxy.ReflexFrames.shownLatencySource`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Proxy.ReflexFrames.shownLatency`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Proxy.ReflexFrames.latencyMissing`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L60)

(with the comment of the run above)

### method `ReDefinition.Proxy.ReflexFrames.LowLatencyText`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L65)

What lowers the latency, for the settings row, made anew only when the
proxy's answer changes: the row asks every frame. Null without the proxy or
its export.

### method `ReDefinition.Proxy.ReflexFrames.LowLatencyName`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L92)

What lowers the latency in a word for the diagnostics window's strip: "Reflex",
"Anti-Lag 2" or "XeLL" (KspLowLatency's kind); null where nothing does or without the
proxy.

### method `ReDefinition.Proxy.ReflexFrames.KspLatencyMeasure(double,double)`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L106)

The latency measure's median and 90th percentile in milliseconds; how many frames they rest on.

### field `ReDefinition.Proxy.ReflexFrames.measureMissing`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L110)

Set once the proxy lacks KspLatencyMeasure, so it is not asked again.

### method `ReDefinition.Proxy.ReflexFrames.LatencyMeasure(double,double)`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L115)

The proxy's last latency report (LowLatency::Measure), from the frame's start to the
GPU's end of its Present, in milliseconds. The result is how many frames it rests on, 0 before the
first report, or without the proxy or its export.

### method `ReDefinition.Proxy.ReflexFrames.Same(StringBuilder,string)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L132)

Whether the builder holds the same text, compared without making a string of it.

### field `ReDefinition.Proxy.ReflexFrames.missing`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L149)

Set once the proxy lacks the exports or a call failed: both systems go quiet. The render event, the
buffer that sends the index, the frame's index from BeginFrame (0 for none), and whether it was logged.

### field `ReDefinition.Proxy.ReflexFrames.renderEvent`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L150)

(with the comment of the run above)

### field `ReDefinition.Proxy.ReflexFrames.buffer`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L151)

(with the comment of the run above)

### field `ReDefinition.Proxy.ReflexFrames.frame`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L152)

(with the comment of the run above)

### field `ReDefinition.Proxy.ReflexFrames.logged`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L153)

(with the comment of the run above)

### method `ReDefinition.Proxy.ReflexFrames.Install`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L156)

From the addon's Awake.

### method `ReDefinition.Proxy.ReflexFrames.Contains(PlayerLoopSystem,Type)`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L182)

Whether the system or one beneath it is of the type.

### method `ReDefinition.Proxy.ReflexFrames.InsertAfter(PlayerLoopSystem,Type,Type,PlayerLoopSystem.UpdateFunction)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L194)

The new system right after the anchor's, wherever in the loop that stands; false where there is none.

### method `ReDefinition.Proxy.ReflexFrames.Append(PlayerLoopSystem,Type,Type,PlayerLoopSystem.UpdateFunction)`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L216)

As the last of the parent's systems.

### method `ReDefinition.Proxy.ReflexFrames.BeginFrame`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L240)

Both run inside Unity's player loop: nothing may escape.

### method `ReDefinition.Proxy.ReflexFrames.EndSimulation`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L283)

The frame's simulation is done: rendering follows.

## struct `ReDefinition.Proxy.ReflexFrames.ReDefinitionReflexFrameStart`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L143)

The loop tells systems apart by type; Unity's profiler shows the names.

## struct `ReDefinition.Proxy.ReflexFrames.ReDefinitionReflexSimulationEnd`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ReflexFrames.cs#L145)

The system that ends the frame's simulation, after LateUpdate.

