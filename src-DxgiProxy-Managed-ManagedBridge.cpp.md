# src/DxgiProxy/Managed/ManagedBridge.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp)

### macro `UNITY_INTERFACE_API`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L42)

Unity spells its render event callback with this macro. On x64 Windows there
is only one calling convention, so it expands to nothing; keeping the name
makes the signature recognisable as the one Unity expects.

### function `__declspec(dllexport)`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L53)

Texture pointers come from RenderTexture.GetNativeTexturePtr, which returns
ID3D11Resource on D3D11. Measured stable for the life of the rig, so this
is called once per rig rather than per frame.

Renamed whenever its arguments change, so that a managed build out of step
with the native one fails to find the entry point and turns frame
generation off -- instead of handing one texture over as another.

### function `__declspec(dllexport#2)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L61)

(documented at its other declaration)

### function `__declspec(dllexport#3)`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L69)

The multiplier asked for in the mod's settings, live: the frames shown per rendered
frame (2 and up, 0 none asked), and whether DLSS-G's Dynamic Multi Frame Generation is
asked for (FrameGeneration::SetMultiplier).

### function `__declspec(dllexport#4)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L78)

What the technique that runs allows, for the settings row. It writes the most frames shown per
rendered frame (0 where it does not say yet). For DLSS-G it also writes whether Dynamic Multi
Frame Generation is supported (-1 not known yet, 0 no, 1 yes). Returns the technique as
KspFgTechnique does: 3 XeSS, 2 DLSS, 1 FSR, 0 none.

### function `__declspec(dllexport#5)`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L101)

Whether DLSS-G generates in its dynamic mode now, for the status line.

### function `__declspec(dllexport#6)`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L109)

Whether frame generation is switched on in this proxy's ini. With
frameGeneration=0 every export is still here and generates nothing, so
the managed side asks before it offers the switch.

### function `__declspec(dllexport#7)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L120)

Whether frames can be generated at all: a swapchain made through
Streamline, XeSS-FG or FidelityFX exists. Not so without NVIDIA's, Intel's or AMD's runtime,
with measureOnly=1 or after a failed setup, whatever the ini allows. A frame generation context
that fails to be made is not counted here but in KspFgContextFailing: the
proxy tries again once a second while packets arrive, and not at all once
the failure stands.

### function `__declspec(dllexport#8)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L128)

Which frame generation the swapchain presents with -- 3 XeSS, 2 DLSS, 1 FSR,
0 none -- and, for DLSS and XeSS, frames shown per rendered frame while it
generates, 0 while it does not. For the mod's settings, which show what runs.

### function `__declspec(dllexport#9)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L140)

For the harness: how often XeSS frame generation was switched off and on, and
how often its inputs were refused, since its swapchain was made. Returns 1
while XeSS runs.

### function `__declspec(dllexport#10)`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L157)

Whether DLSS frame generation presents with V-Sync where KSP asks for it: 0
where its build said it does not support it (DLSSGState::
bIsVsyncSupportAvailable), 1 otherwise, before it has said too. For the
mod's V-Sync row.

### function `__declspec(dllexport#11)`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L167)

Whether the proxy presents every refresh at most because Intel's XeLL lowers the latency.
That holds with XeSS frame generation always, and alone on an Intel GPU with lowLatency=1.
The guide says "when VSync is enabled, sync interval for IDXGISwapChain::Present must always
be 1 when Low Latency is active" (xell\_developer\_guide\_english.md, Integration Checklist).
Returns 1 then, 0 otherwise. For the mod's V-Sync row.

### function `__declspec(dllexport#12)`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L176)

The NVIDIA GPU of the adapter KSP renders on (NvidiaGpu.h): its NVAPI
architecture and implementation, what the mod offers NVIDIA's DLLs for
download by. Returns 0 where it is not NVIDIA's, where NVAPI does not answer,
or before the swapchain exists.

### function `__declspec(dllexport#13)`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L188)

Where the ini says NVIDIA's DLLs lie, if not next to KSP\_x64.exe -- dlssDirectory
and streamlineDirectory, empty where unset -- so the mod looks for them and
places them where the proxy loads them from. UTF-16, cut to size characters.

### function `__declspec(dllexport#14)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L205)

Reflex and PC latency for the game's frames (Streamline.h), from its main thread while
Streamline has its device. KspReflexFrameStart is called where the frame begins. It runs
Reflex's sleep and eSimulationStart under a new frame index, which it returns, 0 where
Streamline has no device and nothing was called. The index goes on to Unity's render thread
as render event 40, as the pointer's value, before the frame's first Direct3D call
(Streamline::OnGameFrameRendered). Where Streamline's Reflex does not run, NVIDIA Reflex
through NVAPI takes the same calls (LowLatency.h), under Streamline's index where it gives one.

### function `__declspec(dllexport#15)`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L214)

Called once the frame's simulation is done, for the index KspReflexFrameStart returned.

### function `__declspec(dllexport#16)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L223)

What lowers the latency (LowLatency::Describe): 1 NVIDIA Reflex through NVAPI,
2 Streamline's Reflex with DLSS frame generation, 3 AMD Anti-Lag 2, 4 Intel
XeLL, 0 none; the text says which or why not.

### function `__declspec(dllexport#17)`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L229)

The latency measure's last report (LowLatency::Measure), for the harness.

### function `__declspec(dllexport#18)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L236)

How the proxy's last attempt to make the frame generation context went:
FrameGeneration::kContextFine, kContextRetrying or kContextStands.

### function `__declspec(dllexport#19)`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L244)

The player switched frame generation on, or a new scene began: a context
that could not be made gets another try at once, a standing failure
included.

### function `__declspec(dllexport#20)`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L253)

The diagnostics window's screen recording (ScreenRecorder.h). It records the frames the monitor shows,
generated ones included, into ReDefinitionCaptures\\&lt;time&gt; beside KSP\_x64.exe. With dumps not
0 it also writes frame generation's input dump into &lt;time&gt;-inputs. Returns 0 where a
recording already runs.

### function `__declspec(dllexport#21)`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L268)

(documented at its other declaration)

### function `__declspec(dllexport#22)`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L277)

A HUD-less and motion vector check at once, rather than after reportSeconds:
the mod's Debug switch, on a fast camera turn.

### function `__declspec(dllexport#23)`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L287)

Running totals for the mod's window: frames the game presented through
the proxy, and frames the swapchain presented, generated ones included.
Both wrap at 2^32; the caller differences two readings a second apart.
One snapshot, so the two always belong to the same frame. Returns 0
while no frame has been counted.

### function `__declspec(dllexport#24)`

[line 299](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L299)

The game's main thread, so the proxy can measure its load (LoadMonitor).
Called once by the mod, from that thread.

### function `__declspec(dllexport#25)`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L308)

The last completed second of load, each in percent, -1 where unknown. The figures are the main
thread's and the render thread's CPU time as a share of one core, the busiest 3D engine of
this process's adapter, and this process's share of it. Returns 1 with figures, 0 before a
second has completed, -1 when the proxy is switched off in its ini.

### function `__declspec(dllexport#26)`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L325)

What the managed side must write per frame, so it can check its own sizeof before sending
anything. Render event 1 carries this frame's packet. The textures themselves are copied at
Present, when everything Unity drew this frame is submitted.

### function `DispatchRenderEvent(int eventId ,void * data)`

[line 334](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L334)

Unity calls this on its render thread when the managed side raises the event from a
CommandBuffer (UnityRenderingEventAndData). It gets the event id and the pointer given to
IssuePluginEventAndData. The ids are in ProxyContract.h, and the packet size exports above
and below say what each group of events carries.

### function `OnRenderEvent(int eventId ,void * data)`

[line 378](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L378)

No exception leaves for Unity's render thread, which would end the process:
the event is dropped and said, a few times.

### function `__declspec(dllexport#27)`

[line 405](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L405)

(documented at its other declaration)

### function `OnProfilerMarker(int id)`

[line 413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L413)

The GPU profiler (GpuProfiler.h): its marker callback, a UnityRenderingEvent for
CommandBuffer.IssuePluginEvent and GL.IssuePluginEvent, the event id the marker's
id; on or off; a marker's label for its annotation; the last complete frame.

### function `__declspec(dllexport#28)`

[line 418](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L418)

(documented at its other declaration)

### function `__declspec(dllexport#29)`

[line 423](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L423)

(documented at its other declaration)

### function `__declspec(dllexport#30)`

[line 428](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L428)

(documented at its other declaration)

### function `__declspec(dllexport#31)`

[line 433](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L433)

(documented at its other declaration)

### function `__declspec(dllexport#32)`

[line 440](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L440)

The CPU sampler (CpuSampler.h), from the main thread: samples it for seconds into
path. 1 started, 0 not.

### function `__declspec(dllexport#33)`

[line 457](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L457)

DLSS (Dlss.h): the packet size the managed side must write. Render event 2 is a DLSS frame
(Dlss::OnPacket), evaluated from the upscaler's dispatch buffer, which Unity runs after the
frame's drawing. Event 3 says the rig is gone, and the DLSS feature with it.

### function `__declspec(dllexport#34)`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L466)

AMD's upscaler (AmdUpscaler.h): the packet size, and what the native side sees, 1 running, -1
stopped, -2 stopped for a reason that stands (no usable DLL, while its folder and file are
unchanged), 0 not yet. Render event 4 is a frame for AMD's upscaler (AmdUpscaler::OnPacket),
evaluated the same way as DLSS's. Event 5 says the rig is gone, and AMD's context with it.

### function `__declspec(dllexport#35)`

[line 471](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L471)

(documented at its other declaration)

### function `__declspec(dllexport#36)`

[line 477](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L477)

Which FSR AMD's upscaler runs (AmdUpscaler::Provider).

### function `__declspec(dllexport#37)`

[line 484](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L484)

1 while a swapchain proxy presents through D3D12 and AMD's upscaler has its
devices, which it cannot run without.

### function `__declspec(dllexport#38)`

[line 493](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L493)

XeSS (XessUpscaler.h): the packet size, the status as AMD's upscaler reports it, whether it
has its devices, and the version libxess.dll reports. Render event 7 is a frame for XeSS
(XessUpscaler::OnPacket), evaluated the same way as DLSS's. Event 8 says the rig is gone, and
XeSS's context with it.

### function `__declspec(dllexport#39)`

[line 498](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L498)

(documented at its other declaration)

### function `__declspec(dllexport#40)`

[line 503](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L503)

(documented at its other declaration)

### function `__declspec(dllexport#41)`

[line 508](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L508)

(documented at its other declaration)

### function `__declspec(dllexport#42)`

[line 515](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L515)

What the native side sees of DLSS: 1 running, -1 stopped, -2 stopped for a reason that stands
until the GPU, driver or DLL changes, 0 not yet.

### function `__declspec(dllexport#43)`

[line 527](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L527)

"2" in the name: the export takes an output size, and a managed side of
another layout finds no entry point. The managed side probes this name
before it sends anything (DlssBridge).
Render event 6 is a question for DLSS's render sizes (Dlss::OnSizeQuery), asked before a rig.
The export returns the render sizes DLSS asked for at an output size and quality value once a
feature or a query was made for them, the optimal one and the range, each width and height,
0 before.

### function `__declspec(dllexport#44)`

[line 547](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L547)

Direct3D 12 for mods (D3d12Compute.h). Whether the proxy presents through
Direct3D 12, with what the device supports, each in Direct3D's own encoding:
D3D\_FEATURE\_LEVEL, D3D\_SHADER\_MODEL, D3D12\_RAYTRACING\_TIER, D3D12\_MESH\_SHADER\_TIER,
D3D12\_VARIABLE\_SHADING\_RATE\_TIER. Returns 0 while there is no device.

### function `__declspec(dllexport#45)`

[line 562](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L562)

Raytracing (Raytracing.h). Whether it runs here: 1 ready, 0 no device yet, -1 not
possible, with the reason in buffer.

### function `__declspec(dllexport#46)`

[line 568](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L568)

Whether DLSS Ray Reconstruction runs: 1 yes, 0 no, with the reason in buffer.

### function `__declspec(dllexport#47)`

[line 574](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L574)

How many frames DLSS Ray Reconstruction has reconstructed since the proxy started.

### function `__declspec(dllexport#48)`

[line 583](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L583)

The packet size of render event 31. Events 30 to 33 serve raytracing (Raytracing.h). Event 30
is a raytracing frame and event 31 a frame for DLSS Ray Reconstruction. Event 32 says Ray
Reconstruction is no longer used and its resources are freed. Event 33 says raytracing is no
longer used and what its frames made is freed.

### function `__declspec(dllexport#49)`

[line 589](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L589)

The sizes of the structures the managed side writes, checked before the first.

### function `__declspec(dllexport#50)`

[line 600](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L600)

Meshes, materials and the frame's instances, from the main thread: copied before
the call returns. 1 taken, 0 rejected (the status says why).

### function `__declspec(dllexport#51)`

[line 605](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L605)

(documented at its other declaration)

### function `__declspec(dllexport#52)`

[line 610](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L610)

(documented at its other declaration)

### function `__declspec(dllexport#53)`

[line 615](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L615)

(documented at its other declaration)

### function `__declspec(dllexport#54)`

[line 620](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L620)

(documented at its other declaration)

### function `__declspec(dllexport#55)`

[line 625](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L625)

(documented at its other declaration)

### function `__declspec(dllexport#56)`

[line 633](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L633)

The service's line; returns its generation, which changes when the device does and
the meshes are to be handed over again.

### function `__declspec(dllexport#57)`

[line 640](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L640)

The service's generation, cheaply, and the one the managed side hands over for
(Raytracing::HandOverFor).

### function `__declspec(dllexport#58)`

[line 645](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L645)

(documented at its other declaration)

### function `__declspec(dllexport#59)`

[line 651](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L651)

A layer of the material textures: size by size RGBA8 pixels, sRGB, rows from the top.

### function `__declspec(dllexport#60)`

[line 657](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L657)

Each pass's GPU time in milliseconds, by signal bit, up to count of them.

### function `__declspec(dllexport#61)`

[line 663](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L663)

(documented at its other declaration)

### function `__declspec(dllexport#62)`

[line 674](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L674)

The packet size of render event 20. Events 20 to 23 serve Direct3D 12 for mods
(D3d12Compute.h): a compute pass made, destroyed and dispatched, and a texture's shared copy
released.

### function `__declspec(dllexport#63)`

[line 679](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L679)

(documented at its other declaration)

### function `__declspec(dllexport#64)`

[line 687](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L687)

HLSL to a compute shader's DXBC (D3d12Compute.h, CompileComputeShader). It compiles from
source of sourceLength bytes, or from the file at path when source is null. Returns 1
compiled, 0 the compiler's errors in messages, -1 capacity too small, -2 no d3dcompiler\_47.dll.

### function `__declspec(dllexport#65)`

[line 700](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L700)

A pass: 1 built, 0 not yet, -1 failed or unknown, with the text.

### function `__declspec(dllexport#66)`

[line 705](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L705)

(documented at its other declaration)

### function `__declspec(dllexport#67)`

[line 711](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L711)

What the native side sees, for the mod's own diagnostics.

### function `__declspec(dllexport#68)`

[line 794](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ManagedBridge.cpp#L794)

The share of the frame that differed from its HUD-less copy at the last
completed check, direct and mirrored. Returns 0 until a check has
completed. For the harness, which has no game log to read.

