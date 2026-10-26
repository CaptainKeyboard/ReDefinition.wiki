# src/Probe/StagingProbe.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/StagingProbe.cs)

## class `ReDefinition.Probe.StagingProbe`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/StagingProbe.cs#L16)

-redefinitionProbeLaunch &lt;craft&gt; makes the probe save's flight a new launch of that craft from the VAB's ships
(Ships/VAB/&lt;craft&gt;.craft), its first seat crewed, in place of the vessel on the pad.
The switch -redefinitionProbeStaging &lt;seconds&gt; then flies the launch: full throttle, the first stage, and after that
many seconds the next, which drops what it decouples. The desktop is recorded from just before the
drop (ScreenRecordingBridge, frame generation's frames included, and with -redefinitionProbeDumps its inputs
too), and shots are taken before and after. The probe shows what frame generation makes of parts the vessel drops.

### constant `ReDefinition.Probe.StagingProbe.LaunchArgument`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/StagingProbe.cs#L19)

The switches for the craft to launch and for the staging flight after it.

### constant `ReDefinition.Probe.StagingProbe.StagingArgument`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/StagingProbe.cs#L20)

(with the comment of the run above)

### method `ReDefinition.Probe.StagingProbe.CraftPath`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/StagingProbe.cs#L23)

The craft's file, or null where none is asked for or found.

### method `ReDefinition.Probe.StagingProbe.Launch(Game)`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/StagingProbe.cs#L32)

A new launch of the craft from the pad, as the VAB's launch button starts one; false where it cannot.

### property `ReDefinition.Probe.StagingProbe.Launched`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/StagingProbe.cs#L62)

Whether the probe started a new launch this session.

### field `ReDefinition.Probe.StagingProbe.Pending`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/StagingProbe.cs#L64)

Whether a new launch waits for the space centre to stand, set by the scene probe on its way there.

### property `ReDefinition.Probe.StagingProbe.Requested`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/StagingProbe.cs#L67)

Whether KSP was started to fly the staging.

### method `ReDefinition.Probe.StagingProbe.Run(string,string)`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Probe/StagingProbe.cs#L74)

The flight: full throttle, the first stage, and after the delay (10 s where the switch's value is no number)
the next, recorded from just before, with shots before and after the drop.

