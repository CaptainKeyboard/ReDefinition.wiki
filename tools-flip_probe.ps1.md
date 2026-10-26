# tools/flip_probe.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/flip_probe.ps1)

### script `tools/flip_probe.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/flip_probe.ps1#L1)

Measures frame generation's frames against rendered ones with FLIP, in the game,
without anyone at the keyboard (src/Probe/FlipProbe.cs). Two runs of KSP on the save
ReDefinitionProbe, each recording what the monitor shows during the same camera
sweep: first without frame generation at half the step (the reference: a rendered
frame at every pose a generated frame stands at), then with frame generation at the
full step. The proxy's ini is set for each run and put back after. The two
recordings then go to tools\\analyze\_flip.py.

tools\\flip\_probe.ps1 [-Ksp &lt;KSP folder&gt;] [-Fsr] [-TimeoutSeconds 420]

The game's own settings (upscaler, raytracing) stay as they are in both runs.

### function `Set-Ini`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/flip_probe.ps1#L30)

Writes the proxy's ini as the backup with the given keys set: replaced where they stand, appended where not.

### function `Invoke-Run`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/flip_probe.ps1#L47)

Runs KSP with the flip probe and the arguments, ends it after the timeout, prints its flip sweep lines and returns
the recording's folder the log names, or null where the sweep did not finish.

