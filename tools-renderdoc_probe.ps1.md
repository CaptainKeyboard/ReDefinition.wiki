# tools/renderdoc_probe.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/renderdoc_probe.ps1)

## script `tools/renderdoc_probe.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/renderdoc_probe.ps1#L1)

Starts KSP under RenderDoc with the scene probe (src/Probe/RenderDocCapture.cs).
KSP loads the save ReDefinitionProbe. The probe captures a frame with the camera
still and one at a step of its sweep (-redefinitionProbeCaptureStep, default 21,
where the turn reverses). Then it captures the same without the vessel's renderers:
the still frame, and the four frames around that step, one of which shows the same
pose. Then KSP quits. The captures (.rdc) land in the session's folder,
&lt;KSP&gt;\\ReDefinitionCaptures\\&lt;time&gt;-run, as renderdoc\_frame&lt;n&gt;.rdc, to open in qrenderdoc
or read with its Python API.

The dxgi.dll proxy is renamed for the run and put back afterwards: under RenderDoc
its D3D12 swapchain is refused and it falls back to the real one, so a capture
holds the game without it either way. Unity's own passes do not depend on it.

With -Stay the flight is instead left to run with its clouds and one frame captured
25 s on (-redefinitionProbeRenderDoc), for where the GPU's time goes inside Unity's
passes (tools/renderdoc\_gpu\_times.py).

Usage:

tools\\renderdoc\_probe.ps1 [-Ksp &lt;KSP folder&gt;] [-RenderDoc &lt;renderdoccmd.exe&gt;]
[-KeepProxy] [-Stay] [-TimeoutSeconds 420]

