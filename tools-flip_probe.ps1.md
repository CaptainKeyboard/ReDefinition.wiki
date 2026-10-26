# tools/flip_probe.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/flip_probe.ps1)

## script `tools/flip_probe.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/flip_probe.ps1#L1)

Measures frame generation's frames against rendered ones with FLIP, in the game,
without anyone at the keyboard (src/Probe/FlipProbe.cs). Two runs of KSP on the save
ReDefinitionProbe, each recording what the monitor shows during the same camera
sweep. The first is without frame generation at half the step (the reference: a rendered
frame at every pose a generated frame stands at), the second with frame generation at the
full step. The proxy's ini is set for each run and put back after. The two
recordings then go to tools\\analyze\_flip.py. The game's own settings (upscaler,
raytracing) stay as they are in both runs.

Usage:

tools\\flip\_probe.ps1 [-Ksp &lt;KSP folder&gt;] [-Fsr] [-TimeoutSeconds 420]

### function `Set-Ini`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/flip_probe.ps1#L31)

Writes the proxy's ini as the backup with the given keys set: replaced where they stand, appended where not.

### function `Invoke-Run`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/flip_probe.ps1#L48)

Runs KSP with the flip probe and the arguments, ends it after the timeout, prints its flip sweep lines and returns
the recording's folder the log names, or null where the sweep did not finish.

