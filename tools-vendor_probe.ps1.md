# tools/vendor_probe.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/vendor_probe.ps1)

## script `tools/vendor_probe.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/vendor_probe.ps1#L1)

Runs the vendors' own checks of what ReDefinition hands their upscalers and frame
generation, in the game, without anyone at the keyboard (src/Probe/VendorProbe.cs).
KSP starts with -redefinitionProbe -redefinitionProbeVendor, loads the save
ReDefinitionProbe, cycles the debug visualizations of NVIDIA's development DLLs
and records each, then quits. The proxy's ini is set for it and put back after.
The run sets NVIDIA's development DLLs from the Streamline SDK's bin\\x64\\development,
vendorDiagnostics=1 (AMD's debug checker), streamlineImgui as asked, and NGX's
ngxdlssg.json with the detailed on-screen text.

The recordings land in &lt;KSP&gt;\\ReDefinitionCaptures, one folder per state, named in
KSP.log ("Probe: vendor ..."). The window must stay in front: the hotkeys go
through Windows' input queue.

Usage:

tools\\vendor\_probe.ps1 [-Ksp &lt;KSP folder&gt;] [-Development &lt;folder with the dev DLLs&gt;]
[-ShowOnlyGenerated]

