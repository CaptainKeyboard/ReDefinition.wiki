# src/Probe/FlipProbe.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/FlipProbe.cs)

## class `ReDefinition.Probe.FlipProbe`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/FlipProbe.cs#L11)

A recording of the scene probe's camera sweep for FLIP (tools/flip\_probe.ps1):
-redefinitionProbeFlip records what the monitor shows while the camera sweeps,
and quits. With -redefinitionProbeHalfStep the sweep takes twice the frames at
half the angle each. It is the same path. So without frame generation its odd
frames show the camera where a generated frame of the full-step sweep stands
between two of the game's frames. They are the reference to measure that one against.

### constant `ReDefinition.Probe.FlipProbe.Argument`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/FlipProbe.cs#L14)

The switches for the recording and for the sweep at half step.

### constant `ReDefinition.Probe.FlipProbe.HalfStepArgument`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/FlipProbe.cs#L15)

(with the comment of the run above)

### constant `ReDefinition.Probe.FlipProbe.DumpsArgument`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/FlipProbe.cs#L18)

Frame generation's input dump beside the recording, for
tools/analyze\_fg\_inputs.py: fewer frames, a dump is large.

### constant `ReDefinition.Probe.FlipProbe.RecordedFrames`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/FlipProbe.cs#L23)

Desktop frames, the most the recording takes (ScreenRecorder.cpp): without
frame generation one a game frame, so the whole sweep at half step; with
it, two a game frame, the first 58 of its 60 steps.

### property `ReDefinition.Probe.FlipProbe.Requested`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/FlipProbe.cs#L26)

Whether KSP was started to record the sweep.

### property `ReDefinition.Probe.FlipProbe.Dumps`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/FlipProbe.cs#L32)

Whether frame generation's input dumps are taken beside the recording.

### property `ReDefinition.Probe.FlipProbe.Frames`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/FlipProbe.cs#L38)

The desktop frames to record: 40 with the dumps, else the most the recording takes.

### property `ReDefinition.Probe.FlipProbe.Subdivide`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/FlipProbe.cs#L44)

How many sweep steps each step is cut into: 2 at half step, else 1.

### method `ReDefinition.Probe.FlipProbe.Has(string)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/FlipProbe.cs#L50)

Whether KSP's command line holds a switch, in any case.

