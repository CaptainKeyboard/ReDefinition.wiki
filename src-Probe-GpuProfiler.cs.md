# src/Probe/GpuProfiler.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs)

## class `ReDefinition.Probe.GpuProfiler`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L30)

With -redefinitionGpuProfile: where the GPU's time goes inside Unity's frame, named
by camera, pass and the mod whose work it is. KSP's player is a release build: no
GPU markers of Unity's own reach a profiler, so a capture shows thousands of
unnamed draws. Here markers go into Unity's render stream, and the proxy ends a D3D11
timestamp query at each (src/DxgiProxy/Diagnostics/GpuProfiler.h).
Every camera's events (CameraEvent) get a marker, and the command buffers other mods and KSP hang
there each lie between two markers of its own.
The lights' shadow and screen-space mask events get markers the same way.
The drawing scripts of every assembly get a marker before and after, through
GL.IssuePluginEvent where they run: OnPreRender, OnPostRender, OnRenderImage,
OnRenderObject, and the handlers on Camera.onPreRender and onPostRender.
A segment is the GPU time from one marker to the next, named for the work that
lies between them; "Unity until X" is Unity's own rendering of that camera before
event X. Every 10 s the frame's GPU time, each camera's share and the costliest
segments go into the log. The same names are annotation markers, which RenderDoc
shows in a capture.

### constant `ReDefinition.Probe.GpuProfiler.Argument`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L35)

The switch; the proxy the markers go to; the name of the profiler's marker buffers; seconds between two
reports; the most markers read back of one frame.

### constant `ReDefinition.Probe.GpuProfiler.Proxy`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Probe.GpuProfiler.OwnBufferName`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L37)

(with the comment of the run above)

### constant `ReDefinition.Probe.GpuProfiler.Period`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L38)

(with the comment of the run above)

### constant `ReDefinition.Probe.GpuProfiler.Capacity`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L39)

(with the comment of the run above)

### method `ReDefinition.Probe.GpuProfiler.KspProfGetMarkerFunc`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L42)

The proxy's render-thread callback that ends a timestamp query at the marker id it is issued with.

### method `ReDefinition.Probe.GpuProfiler.KspProfSetEnabled(int)`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L46)

Turns the proxy's timestamp queries on (1) or off (0).

### method `ReDefinition.Probe.GpuProfiler.KspProfSetLabel(int,string)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L50)

Names a marker id for the proxy's annotation markers, which RenderDoc shows.

### method `ReDefinition.Probe.GpuProfiler.KspProfRead(int[],float[],int,int)`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L55)

The last complete frame: its marker ids in the GPU's order, each with the milliseconds from the Present
before to it, and the frame's number; returns how many markers it holds.

### field `ReDefinition.Probe.GpuProfiler.CameraEvents`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L59)

The camera events, the light events and the drawing messages that get markers.

### field `ReDefinition.Probe.GpuProfiler.LightEvents`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Probe.GpuProfiler.DrawingMessages`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Probe.GpuProfiler.UpdateMessages`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L70)

The graphics mods' frame scripts too, which dispatch compute shaders and blit
outside any camera: by assembly name.
Not their physics steps, nor ReDefinition's own (its GPU work goes through
command buffers marked where they are built): each marker costs the main thread
a little, and those run many times a frame.

### field `ReDefinition.Probe.GpuProfiler.GraphicsAssemblies`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Probe.GpuProfiler.markerFunc`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L79)

The proxy's marker callback (zero while the profiler is off). The fields after it hold the ids of the
labels and the labels by id, the one-marker command buffer for each id, the before and after ids of
each patched script method, and the Harmony instance that patches them.

### field `ReDefinition.Probe.GpuProfiler.ids`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L80)

(with the comment of the run above)

### field `ReDefinition.Probe.GpuProfiler.labels`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Probe.GpuProfiler.markerBuffers`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L82)

(with the comment of the run above)

### field `ReDefinition.Probe.GpuProfiler.scriptMarkers`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L83)

(with the comment of the run above)

### field `ReDefinition.Probe.GpuProfiler.harmony`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L84)

(with the comment of the run above)

### field `ReDefinition.Probe.GpuProfiler.Segment.Sum, Most`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L90)

Its milliseconds summed over the period and in its costliest frame; the frames it appeared in.

### field `ReDefinition.Probe.GpuProfiler.Segment.Frames`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L91)

(with the comment of the run above)

### field `ReDefinition.Probe.GpuProfiler.segments`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L98)

The period's segments by marker id. Next are the buffers a frame is read into. Then come the last frame
read, the frames of the period and the spikes logged in it, and the frame's usual time. Then come the
segments of a spike frame, the period's frame time summed and at most, and when the next scan for
cameras is due and the period started.

### field `ReDefinition.Probe.GpuProfiler.readIds`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L99)

(with the comment of the run above)

### field `ReDefinition.Probe.GpuProfiler.readMs`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L100)

(with the comment of the run above)

### field `ReDefinition.Probe.GpuProfiler.lastFrame, frames, spikesLogged`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L101)

(with the comment of the run above)

### field `ReDefinition.Probe.GpuProfiler.typical`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Probe.GpuProfiler.spikeParts`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Probe.GpuProfiler.frameSum, frameMost`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L104)

(with the comment of the run above)

### field `ReDefinition.Probe.GpuProfiler.nextScan, started`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L105)

(with the comment of the run above)

### method `ReDefinition.Probe.GpuProfiler.Awake`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L108)

Only with the switch and the proxy: the markers on, the culling hook, the scripts patched.

### method `ReDefinition.Probe.GpuProfiler.MarkCulling(Camera)`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L143)

Each camera's start, in the stream where it begins: what came before it apart.

### field `ReDefinition.Probe.GpuProfiler.heldShadows`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L149)

The shadow quality while a reflection probe camera draws without shadows; null between.

### method `ReDefinition.Probe.GpuProfiler.ProbeShadowsOff(Camera)`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L152)

Before a reflection probe camera culls: shadows off, the quality kept.

### method `ReDefinition.Probe.GpuProfiler.ProbeShadowsBack(Camera)`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L160)

After the reflection probe camera drew: the kept shadow quality back.

### method `ReDefinition.Probe.GpuProfiler.OnDestroy`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L168)

The culling hook off and the proxy's queries stopped.

### property `ReDefinition.Probe.GpuProfiler.On`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L184)

Whether the profiler runs: a label put together for Mark is asked for only then,
not built every frame for nothing.

### method `ReDefinition.Probe.GpuProfiler.Mark(CommandBuffer,string)`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L191)

A marker in a command buffer of ReDefinition's own, or here in the render stream,
that ends the segment named label; nothing without the profiler.

### method `ReDefinition.Probe.GpuProfiler.MarkNow(string)`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L197)

The same marker issued straight into the render stream, from code that draws without a command buffer.

### field `ReDefinition.Probe.GpuProfiler.LastFrameMs`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L204)

The last frame read, for ModCost: its GPU time from Present to Present, and how
many frames were read so far.

### field `ReDefinition.Probe.GpuProfiler.FramesRead`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L205)

(with the comment of the run above)

### method `ReDefinition.Probe.GpuProfiler.Id(string)`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L208)

The marker id of a label: a new one, handed to the proxy with its label, the first time it is asked for.

### method `ReDefinition.Probe.GpuProfiler.Marker(int)`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L220)

A command buffer that only issues the marker id, built once per id.

### method `ReDefinition.Probe.GpuProfiler.Has(CommandBuffer[],CommandBuffer)`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L234)

Whether the marker is on the event already. GetCommandBuffers hands out new wrapper
objects every call, so the buffers are told apart by their names (one a marker),
not by reference. A reference check would never find the marker, and every scan, once
a second, would add another marker to every event of every camera until the frame held thousands.

### method `ReDefinition.Probe.GpuProfiler.LayOutCamera(Camera)`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L247)

Each event of each camera: a marker at its end, appended once, which ends the
segment of Unity's work up to the event and the command buffers hung there. The
other buffers are not touched. Taking them off and adding them back between
markers of their own darkens the whole frame (the raytraced sun is lost, at the
launch pad, whichever half of the events is laid out). The reason is not found.
What each mod's work costs, the mod cost probe measures (ModCost).

### method `ReDefinition.Probe.GpuProfiler.LayOutLight(Light)`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L259)

The same for the lights' shadow and mask events.

### method `ReDefinition.Probe.GpuProfiler.PatchScripts`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L271)

Every assembly's drawing scripts, and the camera event handlers found now.

### method `ReDefinition.Probe.GpuProfiler.PatchCameraHandlers`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L308)

The handlers on Camera.onPreRender and onPostRender not marked yet; how many were patched.

### method `ReDefinition.Probe.GpuProfiler.Patch(MethodBase)`

[line 321](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L321)

A method patched with a marker before it ("until" its name) and after it (its name); false where it is
abstract, generic, marked already or Harmony refuses it.

### method `ReDefinition.Probe.GpuProfiler.Before(MethodBase)`

[line 340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L340)

Harmony prefix of a patched method: its "until" marker.

### method `ReDefinition.Probe.GpuProfiler.After(MethodBase)`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L347)

Harmony postfix of a patched method: the marker that ends its own segment.

### field `ReDefinition.Probe.GpuProfiler.CameraMarkers`

[line 357](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L357)

Whether the profiler puts markers on the cameras and lights; -redefinitionGpuProfileNoCameras
puts none at all. They stay off Unity's camera of a reflection probe. A command buffer of the
profiler's on it leaves the probe out (the raytracing's self-check: "missing the sky's probe"),
and the raytraced scene is dark with it.

### method `ReDefinition.Probe.GpuProfiler.Scan`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L361)

Once a second: markers on the cameras and lights that came since (unless switched off), and the camera
event handlers added since patched.

### method `ReDefinition.Probe.GpuProfiler.LateUpdate`

[line 382](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L382)

Each frame: the scan when due, the proxy's last complete frame read into the segments (a spike logged
with its costliest segments), and the report every Period seconds.

### constant `ReDefinition.Probe.GpuProfiler.NativeBase`

[line 449](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L449)

The proxy's markers (src/DxgiProxy/Diagnostics/GpuProfiler.h, kProfNativeBase).

### field `ReDefinition.Probe.GpuProfiler.NativeLabels`

[line 450](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L450)

(with the comment of the run above)

### method `ReDefinition.Probe.GpuProfiler.LabelOf(int)`

[line 467](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L467)

The label of a marker id, the proxy's own included; "marker n" for an id not known.

### method `ReDefinition.Probe.GpuProfiler.Ms(double)`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L474)

Milliseconds for the log, three decimals.

### method `ReDefinition.Probe.GpuProfiler.Report`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L480)

The period into the log: the mean frame time, each camera's or light's share and the costliest segments.

## class `ReDefinition.Probe.GpuProfiler.Segment`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/GpuProfiler.cs#L87)

One segment's GPU time over a report period.

