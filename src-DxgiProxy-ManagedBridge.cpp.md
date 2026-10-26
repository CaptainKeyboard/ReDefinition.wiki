# src/DxgiProxy/ManagedBridge.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp)

### macro `UNITY_INTERFACE_API`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L41)

Unity spells its render event callback with this macro. On x64 Windows there
is only one calling convention, so it expands to nothing; keeping the name
makes the signature recognisable as the one Unity expects.

### function `__declspec(dllexport)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L52)

Texture pointers come from RenderTexture.GetNativeTexturePtr, which returns
ID3D11Resource on D3D11. Measured stable for the life of the rig, so this
is called once per rig rather than per frame.

Renamed whenever its arguments change, so that a managed build out of step
with the native one fails to find the entry point and turns frame
generation off -- instead of handing one texture over as another.

### function `__declspec(dllexport#2)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L60)

(undocumented)

### function `__declspec(dllexport#3)`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L68)

The multiplier asked for in the mod's settings, live: the frames shown per rendered
frame (2 and up, 0 none asked), and whether DLSS-G's Dynamic Multi Frame Generation is
asked for (FrameGeneration::SetMultiplier).

### function `__declspec(dllexport#4)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L77)

What the technique that runs allows, for the settings row: the most frames shown per
rendered frame (0 where it does not say yet), and for DLSS-G whether Dynamic Multi Frame
Generation is supported (-1 not known yet, 0 no, 1 yes). Returns the technique as
KspFgTechnique does: 3 XeSS, 2 DLSS, 1 FSR, 0 none.

### function `__declspec(dllexport#5)`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L100)

Whether DLSS-G generates in its dynamic mode now, for the status line.

### function `__declspec(dllexport#6)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L108)

Whether frame generation is switched on in this proxy's ini. With
frameGeneration=0 every export is still here and generates nothing, so
the managed side asks before it offers the switch.

### function `__declspec(dllexport#7)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L119)

Whether frames can be generated at all: a swapchain made through
Streamline, XeSS-FG or FidelityFX exists. Not so without NVIDIA's, Intel's or AMD's runtime,
with measureOnly=1 or after a failed setup, whatever the ini allows. A frame generation context
that fails to be made is not counted here but in KspFgContextFailing: the
proxy tries again once a second while packets arrive, and not at all once
the failure stands.

### function `__declspec(dllexport#8)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L127)

Which frame generation the swapchain presents with -- 3 XeSS, 2 DLSS, 1 FSR,
0 none -- and, for DLSS and XeSS, frames shown per rendered frame while it
generates, 0 while it does not. For the mod's settings, which show what runs.

### function `__declspec(dllexport#9)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L139)

For the harness: how often XeSS frame generation was switched off and on, and
how often its inputs were refused, since its swapchain was made. Returns 1
while XeSS runs.

### function `__declspec(dllexport#10)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L156)

Whether DLSS frame generation presents with V-Sync where KSP asks for it: 0
where its build said it does not support it (DLSSGState::
bIsVsyncSupportAvailable), 1 otherwise, before it has said too. For the
mod's V-Sync row.

### function `__declspec(dllexport#11)`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L166)

Whether the proxy presents every refresh at most because Intel's XeLL lowers the
latency -- with XeSS frame generation always, alone on an Intel GPU with
lowLatency=1: "when VSync is enabled, sync interval for IDXGISwapChain::Present
must always be 1 when Low Latency is active" (xell\_developer\_guide\_english.md,
Integration Checklist). 1 then, 0 otherwise. For the mod's V-Sync row.

### function `__declspec(dllexport#12)`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L175)

The NVIDIA GPU of the adapter KSP renders on (NvidiaGpu.h): its NVAPI
architecture and implementation, what the mod offers NVIDIA's DLLs for
download by. Returns 0 where it is not NVIDIA's, where NVAPI does not answer,
or before the swapchain exists.

### function `__declspec(dllexport#13)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L187)

Where the ini says NVIDIA's DLLs lie, if not next to KSP\_x64.exe -- dlssDirectory
and streamlineDirectory, empty where unset -- so the mod looks for them and
places them where the proxy loads them from. UTF-16, cut to size characters.

### function `__declspec(dllexport#14)`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L206)

Reflex and PC latency for the game's frames (Streamline.h), from its main
thread while Streamline has its device: KspReflexFrameStart where the frame
begins -- Reflex's sleep, eSimulationStart under a new frame index, which it
returns, 0 where Streamline has no device and nothing was called --
KspReflexSimulationEnd once the frame's simulation is done. The index goes
on to Unity's render thread as render event 40, for the frame's Present.

Where Streamline's Reflex does not run, NVIDIA Reflex through NVAPI takes the
same calls (LowLatency.h), under Streamline's index where it gives one.

### function `__declspec(dllexport#15)`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L214)

(undocumented)

### function `__declspec(dllexport#16)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L223)

What lowers the latency (LowLatency::Describe): 1 NVIDIA Reflex through NVAPI,
2 Streamline's Reflex with DLSS frame generation, 3 AMD Anti-Lag 2, 4 Intel
XeLL, 0 none; the text says which or why not.

### function `__declspec(dllexport#17)`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L229)

The latency measure's last report (LowLatency::Measure), for the harness.

### function `__declspec(dllexport#18)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L236)

How the proxy's last attempt to make the frame generation context went:
FrameGeneration::kContextFine, kContextRetrying or kContextStands.

### function `__declspec(dllexport#19)`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L244)

The player switched frame generation on, or a new scene began: a context
that could not be made gets another try at once, a standing failure
included.

### function `__declspec(dllexport#20)`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L253)

The Debug tab's screen recording (ScreenRecorder.h): frames the monitor shows,
generated ones included, into ReDefinitionCaptures\\&lt;time&gt; beside KSP\_x64.exe, and
with dumps not 0 frame generation's input dump into &lt;time&gt;-inputs. 0 where a
recording already runs.

### function `__declspec(dllexport#21)`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L268)

(undocumented)

### function `__declspec(dllexport#22)`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L277)

A HUD-less and motion vector check at once, rather than after reportSeconds:
the mod's Debug switch, on a fast camera turn.

### function `__declspec(dllexport#23)`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L287)

Running totals for the mod's window: frames the game presented through
the proxy, and frames the swapchain presented, generated ones included.
Both wrap at 2^32; the caller differences two readings a second apart.
One snapshot, so the two always belong to the same frame. Returns 0
while no frame has been counted.

### function `__declspec(dllexport#24)`

[line 299](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L299)

The game's main thread, so the proxy can measure its load (LoadMonitor).
Called once by the mod, from that thread.

### function `__declspec(dllexport#25)`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L309)

The last completed second of load, each in percent, -1 where unknown:
the main thread's and the render thread's CPU time as a share of one
core, the busiest 3D engine of this process's adapter, and this
process's share of it. Returns 1 with figures, 0 before a second has
completed, -1 when the proxy is switched off in its ini.

### function `__declspec(dllexport#26)`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L325)

What the managed side must write per frame, so it can check its own
sizeof before sending anything.

### function `DispatchRenderEvent(int eventId ,void * data)`

[line 352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L352)

Unity calls this on its render thread when the managed side raises the
event from a CommandBuffer -- UnityRenderingEventAndData: the event id
and the pointer given to IssuePluginEventAndData.

1: this frame's packet. The textures themselves are copied at Present,
when everything Unity drew this frame is submitted.
2: a DLSS frame (Dlss::OnPacket), evaluated here -- from the upscaler's
dispatch buffer, which Unity runs after the frame's drawing is
submitted.
3: the rig is gone, and the DLSS feature with it.
4: a frame for AMD's upscaler (AmdUpscaler::OnPacket), the same way.
5: the rig is gone, and AMD's context with it.
6: a question for DLSS's render sizes (Dlss::OnSizeQuery), before a rig.
7: a frame for XeSS (XessUpscaler::OnPacket), the same way.
8: the rig is gone, and XeSS's context with it.
20-23: Direct3D 12 for mods (D3d12Compute.h): a compute pass made, destroyed,
dispatched, a texture's shared copy released.
30: a raytracing frame (Raytracing.h); 31: a frame for DLSS Ray Reconstruction;
32: Ray Reconstruction no longer used, its resources freed; 33: raytracing no
longer used, what its frames made freed.
40: the game's frame index from KspReflexFrameStart, as the pointer's value,
before the frame's first Direct3D call (Streamline::OnGameFrameRendered).

### function `OnRenderEvent(int eventId ,void * data)`

[line 396](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L396)

No exception leaves for Unity's render thread, which would end the process:
the event is dropped and said, a few times.

### function `__declspec(dllexport#27)`

[line 423](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L423)

(undocumented)

### function `OnProfilerMarker(int id)`

[line 431](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L431)

The GPU profiler (GpuProfiler.h): its marker callback, a UnityRenderingEvent for
CommandBuffer.IssuePluginEvent and GL.IssuePluginEvent, the event id the marker's
id; on or off; a marker's label for its annotation; the last complete frame.

### function `__declspec(dllexport#28)`

[line 436](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L436)

(undocumented)

### function `__declspec(dllexport#29)`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L441)

(undocumented)

### function `__declspec(dllexport#30)`

[line 446](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L446)

(undocumented)

### function `__declspec(dllexport#31)`

[line 451](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L451)

(undocumented)

### function `__declspec(dllexport#32)`

[line 458](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L458)

The CPU sampler (CpuSampler.h), from the main thread: samples it for seconds into
path. 1 started, 0 not.

### function `__declspec(dllexport#33)`

[line 478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L478)

DLSS (Dlss.h): the packet size the managed side must write, what the
native side sees (1 running, -1 stopped, -2 stopped for a reason that
stands until the GPU, driver or DLL changes, 0 not yet), and the render sizes
DLSS asked for at an output size and quality value once a feature or a
query was made for them -- the optimal one and the range, each width and
height; 0 before.

### function `__declspec(dllexport#34)`

[line 486](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L486)

AMD's upscaler (AmdUpscaler.h): the packet size, and what the native side
sees, 1 running, -1 stopped, -2 stopped for a reason that stands (no usable
DLL, while its folder and file are unchanged), 0 not yet.

### function `__declspec(dllexport#35)`

[line 491](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L491)

(undocumented)

### function `__declspec(dllexport#36)`

[line 497](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L497)

Which FSR AMD's upscaler runs (AmdUpscaler::Provider).

### function `__declspec(dllexport#37)`

[line 504](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L504)

1 while a swapchain proxy presents through D3D12 and AMD's upscaler has its
devices, which it cannot run without.

### function `__declspec(dllexport#38)`

[line 511](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L511)

XeSS (XessUpscaler.h): the packet size, the status as AMD's upscaler reports
it, whether it has its devices, and the version libxess.dll reports.

### function `__declspec(dllexport#39)`

[line 516](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L516)

(undocumented)

### function `__declspec(dllexport#40)`

[line 521](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L521)

(undocumented)

### function `__declspec(dllexport#41)`

[line 526](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L526)

(undocumented)

### function `__declspec(dllexport#42)`

[line 531](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L531)

(undocumented)

### function `__declspec(dllexport#43)`

[line 539](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L539)

"2" in the name: the export takes an output size, and a managed side of
another layout finds no entry point. The managed side probes this name
before it sends anything (DlssBridge).

### function `__declspec(dllexport#44)`

[line 559](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L559)

Direct3D 12 for mods (D3d12Compute.h). Whether the proxy presents through
Direct3D 12, with what the device supports, each in Direct3D's own encoding:
D3D\_FEATURE\_LEVEL, D3D\_SHADER\_MODEL, D3D12\_RAYTRACING\_TIER, D3D12\_MESH\_SHADER\_TIER,
D3D12\_VARIABLE\_SHADING\_RATE\_TIER. Returns 0 while there is no device.

### function `__declspec(dllexport#45)`

[line 574](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L574)

Raytracing (Raytracing.h). Whether it runs here: 1 ready, 0 no device yet, -1 not
possible, with the reason in buffer.

### function `__declspec(dllexport#46)`

[line 580](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L580)

Whether DLSS Ray Reconstruction runs: 1 yes, 0 no, with the reason in buffer.

### function `__declspec(dllexport#47)`

[line 586](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L586)

How many frames DLSS Ray Reconstruction has reconstructed since the proxy started.

### function `__declspec(dllexport#48)`

[line 591](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L591)

(undocumented)

### function `__declspec(dllexport#49)`

[line 597](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L597)

The sizes of the structures the managed side writes, checked before the first.

### function `__declspec(dllexport#50)`

[line 608](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L608)

Meshes, materials and the frame's instances, from the main thread: copied before
the call returns. 1 taken, 0 rejected (the status says why).

### function `__declspec(dllexport#51)`

[line 613](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L613)

(undocumented)

### function `__declspec(dllexport#52)`

[line 618](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L618)

(undocumented)

### function `__declspec(dllexport#53)`

[line 623](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L623)

(undocumented)

### function `__declspec(dllexport#54)`

[line 628](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L628)

(undocumented)

### function `__declspec(dllexport#55)`

[line 633](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L633)

(undocumented)

### function `__declspec(dllexport#56)`

[line 641](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L641)

The service's line; returns its generation, which changes when the device does and
the meshes are to be handed over again.

### function `__declspec(dllexport#57)`

[line 648](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L648)

The service's generation, cheaply, and the one the managed side hands over for
(Raytracing::HandOverFor).

### function `__declspec(dllexport#58)`

[line 653](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L653)

(undocumented)

### function `__declspec(dllexport#59)`

[line 659](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L659)

A layer of the material textures: size by size RGBA8 pixels, sRGB, rows from the top.

### function `__declspec(dllexport#60)`

[line 665](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L665)

Each pass's GPU time in milliseconds, by signal bit, up to count of them.

### function `__declspec(dllexport#61)`

[line 671](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L671)

(undocumented)

### function `__declspec(dllexport#62)`

[line 679](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L679)

(undocumented)

### function `__declspec(dllexport#63)`

[line 684](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L684)

(undocumented)

### function `__declspec(dllexport#64)`

[line 692](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L692)

HLSL to a compute shader's DXBC (D3d12Compute.h, CompileComputeShader): from source
of sourceLength bytes, or from the file at path when source is null. 1 compiled, 0 the
compiler's errors in messages, -1 capacity too small, -2 no d3dcompiler\_47.dll.

### function `__declspec(dllexport#65)`

[line 705](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L705)

A pass: 1 built, 0 not yet, -1 failed or unknown, with the text.

### function `__declspec(dllexport#66)`

[line 710](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L710)

(undocumented)

### function `__declspec(dllexport#67)`

[line 716](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L716)

What the native side sees, for the mod's own diagnostics.

### function `__declspec(dllexport#68)`

[line 799](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ManagedBridge.cpp#L799)

The share of the frame that differed from its HUD-less copy at the last
completed check, direct and mirrored. Returns 0 until a check has
completed. For the harness, which has no game log to read.

