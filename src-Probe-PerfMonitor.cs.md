# src/Probe/PerfMonitor.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs)

### class `ReDefinition.Probe.PerfMonitor`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L22)

With -redefinitionPerfMonitor: what ReDefinition costs the main thread, without
switching anything off. KSP's player is a release build, which Unity's profiler
does not attach to, so each method of ReDefinition that Unity calls every frame --
its MonoBehaviours' Update, LateUpdate, FixedUpdate, OnGUI, OnPreCull, OnPreRender,
OnPostRender, OnRenderImage, OnWillRenderObject, and what it hangs on
Camera.onPreCull, onPreRender and onPostRender -- is timed by a Harmony prefix and
postfix; every 10 s the most costly, per frame on average and at most, and their
sum against the frame time into the log.

### constant `ReDefinition.Probe.PerfMonitor.Argument`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L26)

The switch that turns the monitor on, how often it writes to the log (s), and the Unity messages it times.

### constant `ReDefinition.Probe.PerfMonitor.Period`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Probe.PerfMonitor.Messages`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L28)

(with the comment of the run above)

### class `ReDefinition.Probe.PerfMonitor.Cost`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L35)

One timed method's sums: over the period, in the current frame and in the period's most costly frame.

### field `ReDefinition.Probe.PerfMonitor.Cost.Name`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L38)

Its name as logged, its ticks (period, this frame, most in a frame) and its calls in the period.

### field `ReDefinition.Probe.PerfMonitor.Cost.Ticks, FrameTicks, MostFrameTicks`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Probe.PerfMonitor.Cost.Calls`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Probe.PerfMonitor.costs`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L44)

Every timed method's sums, by the method.

### field `ReDefinition.Probe.PerfMonitor.unitySamplers`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L46)

Unity's samplers: each one's recorder and its sum and largest over the period, in ns.

### field `ReDefinition.Probe.PerfMonitor.unitySums`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Probe.PerfMonitor.patched`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Probe.PerfMonitor.harmony`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Probe.PerfMonitor.withAssembly`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Probe.PerfMonitor.frames`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Probe.PerfMonitor.frameSum, started`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Probe.PerfMonitor.phasesHooked`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L58)

KSP's own phases, by its TimingManager's first and last stages: from the earliest
FixedUpdate to the end of the physics step after it (WaitForFixedUpdate), summed
over the frame's steps; and from the earliest Update to the latest LateUpdate.

### field `ReDefinition.Probe.PerfMonitor.fixedStart, physicsTicks, updateStart, updateTicks`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Probe.PerfMonitor.physicsSteps`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Probe.PerfMonitor.nextCameraLook`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L61)

(with the comment of the run above)

### method `ReDefinition.Probe.PerfMonitor.Awake`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L65)

Off without the switch; with it, every per-frame method of ReDefinition (and, by the further switches, of
the other mods, of chosen classes and of Unity's samplers) patched to be timed.

### method `ReDefinition.Probe.PerfMonitor.Patch(MethodBase)`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L180)

Times one method with Before and After, once; false where it cannot be patched or already is.

### method `ReDefinition.Probe.PerfMonitor.PatchCameraEvents`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L198)

ReDefinition's handlers on the cameras' events, as they come: looked for again now
and then, as they are added with the scenes.

### method `ReDefinition.Probe.PerfMonitor.Before(long)`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L211)

Harmony prefix of every timed method: the start time, handed to the postfix.

### method `ReDefinition.Probe.PerfMonitor.After(long,MethodBase)`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L217)

Harmony postfix: the call's ticks added to its method's sums, and to the portrait's while one renders.

### field `ReDefinition.Probe.PerfMonitor.portraitDepth`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L243)

KSP's crew portraits (Kerbal.kerbalAvatarUpdate, kerbalSeatCamUpdate), timed with
what runs inside them: each renders a camera, and every camera's hooks of every
mod run with it. With -redefinitionPerfMonitorAll.

### field `ReDefinition.Probe.PerfMonitor.portraitTicks`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L244)

(with the comment of the run above)

### field `ReDefinition.Probe.PerfMonitor.portraitRenders`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L245)

(with the comment of the run above)

### field `ReDefinition.Probe.PerfMonitor.portraitCosts`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L246)

(with the comment of the run above)

### method `ReDefinition.Probe.PerfMonitor.IsPortraitMethod(MethodBase)`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L249)

Whether a method is one of the two portrait updates themselves, kept out of their own breakdown.

### field `ReDefinition.Probe.PerfMonitor.portraitLogged`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L255)

Whether the first portrait camera's settings are in the log already.

### method `ReDefinition.Probe.PerfMonitor.PortraitBefore(Kerbal,MethodBase,long)`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L258)

Harmony prefix of the portrait updates: logs the first portrait camera's settings once, then starts the timing.

### method `ReDefinition.Probe.PerfMonitor.PortraitAfter(long)`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L279)

Harmony postfix of the portrait updates: the render's ticks into the portraits' sum.

### method `ReDefinition.Probe.PerfMonitor.PatchPortraits`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L287)

Hangs PortraitBefore and PortraitAfter on both portrait updates of Kerbal.

### method `ReDefinition.Probe.PerfMonitor.AfterPhysics`

[line 299](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L299)

After each physics step (WaitForFixedUpdate): the step's time since the earliest FixedUpdate added to the frame's.

### method `ReDefinition.Probe.PerfMonitor.HookPhases`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L315)

Hangs the phase timers on KSP's TimingManager, once it exists, and starts AfterPhysics.

### method `ReDefinition.Probe.PerfMonitor.LateUpdate`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/PerfMonitor.cs#L338)

Last in the frame's scripts as far as it goes: the frame's sums closed, camera handlers looked for every 5 s,
and every period the most costly methods, KSP's phases, Unity's samplers and the portraits into the log.

