# src/Probe/ModCost.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs)

## class `ReDefinition.Probe.ModCost`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L27)

With -redefinitionProbeModCost, in a probe flight left to run
(-redefinitionProbeStay, with -redefinitionGpuProfile): what each graphics mod
costs the frame, by switching it off for a while. Much of a mod's work lies inside
Unity's own passes, such as its terrain, scatters, ocean and shaders in the G-buffer and
the shadows. No marker can split that work from the rest, but the difference with the
mod off can. One after the other, each mod's behaviours, the renderers drawing
with its shaders and its command buffers on the cameras and lights are switched
off and on in turn, on, off, on, off, on. The frame is measured over the last 5 s of
each and the off windows are set against the on windows around them.
The measures are the GPU's frame from Present to Present (GpuProfiler), the frame's time, and the
main thread's and the GPU's load (the proxy's LoadMonitor). Then KSP quits. A
probe: switching a mod off and on mid-flight is nothing a game does, and what a
mod leaves broken afterwards shows in the "back on" rows.

### constant `ReDefinition.Probe.ModCost.Argument`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L31)

The switch; seconds a state settles before it is measured; seconds each state is measured.

### constant `ReDefinition.Probe.ModCost.Settle`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L32)

(with the comment of the run above)

### constant `ReDefinition.Probe.ModCost.Measure`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L33)

(with the comment of the run above)

### method `ReDefinition.Probe.ModCost.KspPerfLoad(float,float,float,float)`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L36)

The proxy's load monitor: the main thread's, the render thread's and the GPU's load in per cent, overall and this process's.

### field `ReDefinition.Probe.ModCost.Target.Name`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L44)

Its name in the log; which behaviours are its own; the shader name prefixes of the renderers that draw with
its shaders; words in the names of its command buffers.

### field `ReDefinition.Probe.ModCost.Target.Behaviour`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Probe.ModCost.Target.ShaderPrefixes`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Probe.ModCost.Target.BufferKeywords`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Probe.ModCost.Target.CustomOff`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L49)

Something else to switch: off returns how many it switched.

### field `ReDefinition.Probe.ModCost.Target.CustomOn`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Probe.ModCost.stoppedKerbals`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L56)

KSP's crew portraits: each IVA kerbal's kerbalAvatarUpdateCycle coroutine renders
its portrait camera now and then. Off: all the kerbals' coroutines stopped;
on: that one started again.

### field `ReDefinition.Probe.ModCost.heldDistance`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L60)

The sun's shadows: their distance halved, or two cascades in place of four, for
the off windows; set back for the on ones.

### field `ReDefinition.Probe.ModCost.heldCascades`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L61)

(with the comment of the run above)

### method `ReDefinition.Probe.ModCost.ShadowDistanceHalved`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L64)

Off window of "shadow distance halved": the distance kept and halved.

### method `ReDefinition.Probe.ModCost.ShadowDistanceBack`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L72)

On again: the kept shadow distance back.

### method `ReDefinition.Probe.ModCost.TwoCascades`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L78)

Off window of "two shadow cascades": the count kept and set to two; nothing switched where it is two or less.

### method `ReDefinition.Probe.ModCost.CascadesBack`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L87)

On again: the kept cascade count back.

### method `ReDefinition.Probe.ModCost.PortraitsOff`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L93)

Off window of the crew portraits: every kerbal's coroutines stopped; how many kerbals.

### method `ReDefinition.Probe.ModCost.PortraitsOn`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L105)

On again: each stopped kerbal's kerbalAvatarUpdateCycle started anew, found by reflection.

### method `ReDefinition.Probe.ModCost.InAssembly(MonoBehaviour,string[])`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L116)

Whether the behaviour's assembly name holds one of the names, ignoring case.

### field `ReDefinition.Probe.ModCost.Targets`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L123)

What is measured, in this order.

### field `ReDefinition.Probe.ModCost.Off.Behaviours`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L160)

The behaviours disabled; the target's own switch back on and how many it switched; the renderers disabled;
the command buffers taken off the cameras and the lights, with their events.

### field `ReDefinition.Probe.ModCost.Off.Custom`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L161)

(with the comment of the run above)

### field `ReDefinition.Probe.ModCost.Off.CustomCount`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L162)

(with the comment of the run above)

### field `ReDefinition.Probe.ModCost.Off.Renderers`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L163)

(with the comment of the run above)

### field `ReDefinition.Probe.ModCost.Off.CameraBuffers`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L164)

(with the comment of the run above)

### field `ReDefinition.Probe.ModCost.Off.LightBuffers`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L166)

(with the comment of the run above)

### method `ReDefinition.Probe.ModCost.Start`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L171)

Only with the switch: the exception counter on and the run started.

### method `ReDefinition.Probe.ModCost.SwitchOff(Target)`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L179)

The target switched off: its custom switch, its behaviours, its renderers and its command buffers.

### method `ReDefinition.Probe.ModCost.SwitchOn(Off)`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L232)

All that SwitchOff took away given back, those destroyed meanwhile left out.

### field `ReDefinition.Probe.ModCost.Window.Gpu, FrameMs`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L250)

The GPU's frame and the frame's time in ms on average; the main thread's and the GPU's load in per cent at
its end (-1 without the proxy); the frames in it.

### field `ReDefinition.Probe.ModCost.Window.MainThread, GpuLoad`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L251)

(with the comment of the run above)

### field `ReDefinition.Probe.ModCost.Window.Frames`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L252)

(with the comment of the run above)

### method `ReDefinition.Probe.ModCost.MeasureInto(Window)`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L256)

A window measured: Settle seconds waited, then Measure seconds of frames, and the proxy's load at the end.

### method `ReDefinition.Probe.ModCost.Mean(List<Window>)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L290)

The windows averaged; their frames summed.

### field `ReDefinition.Probe.ModCost.ExceptionCount`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L305)

Exceptions logged meanwhile, of anyone's, as what a switch may break.

### method `ReDefinition.Probe.ModCost.CountExceptions(string,string,LogType)`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L308)

Log listener that adds one to ExceptionCount for each message Unity's log reports as an exception.

### method `ReDefinition.Probe.ModCost.OnDestroy`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L314)

The log listener off.

### method `ReDefinition.Probe.ModCost.Row(string,Window,Window)`

[line 320](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L320)

One log row of a window; with a baseline also its GPU and frame differences to it.

### method `ReDefinition.Probe.ModCost.Run`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L329)

The whole probe: everything on measured, then each target on, off, on, off, on, the result logged, KSP quit.

## class `ReDefinition.Probe.ModCost.Target`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L40)

One thing switched off and on: a mod, or a setting of KSP's.

## class `ReDefinition.Probe.ModCost.Off`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L156)

What one off window switched off, to switch it on again.

## class `ReDefinition.Probe.ModCost.Window`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/ModCost.cs#L246)

What one window of Measure seconds came to.

