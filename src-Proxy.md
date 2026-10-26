# Proxy

The managed half of the proxy: the packets, render events and imports that reach `dxgi.dll`,
for the upscalers, frame generation, low latency, Direct3D 12 for mods and raytracing.

## Start here

| File | Read it for |
|---|---|
| [`src/Proxy/ProxyEvents.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs) | The ids of the render events the mod raises for the proxy |
| [`src/Proxy/PacketRing.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/PacketRing.cs) | How a packet reaches the render thread: slots, copied in place |
| [`src/Proxy/FrameGenerationBridge.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/FrameGenerationBridge.cs) | The frame packet and the calls of frame generation |
| [`src/Proxy/NativeUpscalerLink.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/NativeUpscalerLink.cs) | `UpscalerBackend` and the link the AMD, DLSS and XeSS bridges share |
| [`src/Proxy/RtNative.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/RtNative.cs) | The raytracing service: exports, packets, flags and signals |
| [`src/Proxy/ProxyLoad.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyLoad.cs) | Finding out that Windows refused the proxy and loaded its own `dxgi.dll` |

## What it does

- `ProxyDll.Name` is the one place that spells the library every import resolves to.
- `FrameGenerationBridge`, `DlssBridge`, `AmdUpscalerBridge`, `XessUpscalerBridge` and
  `D3d12Bridge` declare a packet each and send it as a render event through `PacketRing`.
- `FrameGenerationChoice` holds the frame generation row's choices and which technique allows
  which. `StreamlineCamera` turns Unity's matrices into the ones Streamline wants.
- `ReflexFrames` adds two systems to Unity's player loop that mark the simulation for Reflex
  and send the frame's index to the proxy.
- `ProxyIni` reads and writes `ReDefinitionProxy.ini`, and `ScreenRecordingBridge` starts the
  proxy's screen recording.
- `RtNative` is the raytracing service's side, with the other render events of its own.

## What it uses and what uses it

It uses Core only. The root, Api, Diagnostics, Modules, Probe, Raytracing, Settings, Upscaler,
Vendor and Window use it. The proxy itself is native code in [`src/DxgiProxy`](https://github.com/CaptainKeyboard/ReDefinition/tree/main/src/DxgiProxy).

## Rules of the area

- A packet's field order, types and size match the native struct. The frame packet's size and
  magic are checked on both sides, and [`tests/ReDefinition.Tests/FramePacketLayoutTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FramePacketLayoutTests.cs) and
  [`tests/ReDefinition.Tests/DlssPacketLayoutTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssPacketLayoutTests.cs) hold the layouts.
- Every constant of `ProxyEvents` has its `PX_EVENT_<NAME>` in
  [`src/DxgiProxy/Managed/ProxyContract.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h) with the same value
  ([`tests/ReDefinition.Tests/ProxyContractTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProxyContractTests.cs)). Raytracing's constants and layouts are held
  to [`src/DxgiProxy/Raytracing/Shaders/RtContract.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h)
  ([`tests/ReDefinition.Tests/RtContractTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtContractTests.cs)).
- A packet lives in its own slot, because the render thread reads it some frames after the main
  thread wrote it. `PacketRing` never frees a slot.
- `RtNative` is free of KSP's types, because the raytracing test player compiles it
  ([`tests/RaytracingPlayer/Assets/Linked`](https://github.com/CaptainKeyboard/ReDefinition/tree/main/tests/RaytracingPlayer/Assets/Linked)).
- Without the proxy, or with an older one, the entry points do not exist and the bridges go
  quiet for the session. The upscaler works without the proxy.
- `FrameGenerationChoice` and `StreamlineCamera` run without the game, for their tests
  ([`tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs),
  [`tests/ReDefinition.Tests/StreamlineCameraTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/StreamlineCameraTests.cs)).

[The four channels to native code](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-native-channels.md) and
[A frame in the mod](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-frame.md) show where these files sit.

For what the native side does, see:

- [Frame generation](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-proxy-present.md)
- [Low latency](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/README.md)
- [Raytracing](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-raytracing.md)

660 elements in 16 files, 100.0 % documented.

**Uses:** [Api](src-Api), [Core](src-Core)

**Used by:** [add-on](src), [Api](src-Api), [Diagnostics](src-Diagnostics), [Modules](src-Modules), [Probe](src-Probe), [Raytracing](src-Raytracing), [Settings](src-Settings), [Upscaler](src-Upscaler), [Vendor](src-Vendor), [Window](src-Window)

| File | What it is |
|---|---|
| [AmdUpscalerBridge.cs](src-Proxy-AmdUpscalerBridge.cs) | The managed half of AMD's upscaler; the native half is AmdUpscaler.h in the dxgi.dll proxy, which runs AMD's DLL on its D3D12 device and copies the result back into Unity's texture (NativeUpscalerLink). |
| [D3d12Bridge.cs](src-Proxy-D3d12Bridge.cs) | Direct3D 12 for other mods (ReDefinition.Api.D3D12): the dxgi.dll proxy's D3d12Compute, reached like the upscalers there (NativeUpscalerLink) -- packets for render events on Unity's render thread, the status read from the main thread. |
| [DlssBridge.cs](src-Proxy-DlssBridge.cs) | The managed half of DLSS; the native half is Dlss.h in the dxgi.dll proxy, which evaluates DLSS on Unity's own D3D11 device (NativeUpscalerLink). |
| [FrameGenerationBridge.cs](src-Proxy-FrameGenerationBridge.cs) | The managed half of frame generation. |
| [FrameGenerationChoice.cs](src-Proxy-FrameGenerationChoice.cs) | The frame generation row's choices -- Off, 2x to 6x, Dynamic -- and which of them the technique that runs allows (what the proxy reports through FrameGenerationBridge.Limits). |
| [NativeUpscalerLink.cs](src-Proxy-NativeUpscalerLink.cs) | What DLSS (DlssBridge), AMD's upscaler (AmdUpscalerBridge) and XeSS (XessUpscalerBridge) share in reaching the dxgi.dll proxy. |
| [PacketRing.cs](src-Proxy-PacketRing.cs) | Packets for a render event of the dxgi.dll proxy, each in a slot of its own: the render thread reads a packet some frames after the main thread wrote it. |
| [ProxyDll.cs](src-Proxy-ProxyDll.cs) | The library every call into the proxy is imported from. |
| [ProxyEvents.cs](src-Proxy-ProxyEvents.cs) | The ids of the render events the mod raises on Unity's render thread for the proxy (the proxy's ManagedBridge.cpp, DispatchRenderEvent). |
| [ProxyIni.cs](src-Proxy-ProxyIni.cs) | ReDefinitionProxy.ini beside KSP\_x64.exe, whose [Proxy] section the proxy reads: at the start for some keys, within a second of the file being saved for the others (docs/reference/proxy-settings.md). |
| [ProxyLoad.cs](src-Proxy-ProxyLoad.cs) | Whether the dxgi.dll next to KSP\_x64.exe is the one the game loaded. |
| [ReflexFrames.cs](src-Proxy-ReflexFrames.cs) | NVIDIA Reflex and PC latency for the game's frames, which DLSS frame generation requires ("It is required for sl.reflex to be integrated", ProgrammingGuideDLSS\_G.md 8.0). |
| [RtNative.cs](src-Proxy-RtNative.cs) | The proxy's raytracing service (src/DxgiProxy/Raytracing/Raytracing.h), as the managed side reaches it: exports called from the main thread, and packets for the render events 30 (a frame) and 31 (DLSS Ray Reconstruction). |
| [ScreenRecordingBridge.cs](src-Proxy-ScreenRecordingBridge.cs) | The proxy's screen recording (ScreenRecorder.h): what the monitor shows, frame by frame, the frames frame generation makes included, into ReDefinitionCaptures beside KSP\_x64.exe. |
| [StreamlineCamera.cs](src-Proxy-StreamlineCamera.cs) | The camera matrices DLSS frame generation takes from the frame packet (FrameGeneration.h, FramePacket), in the form Streamline's common constants want them: "All matrices are row major ... |
| [XessUpscalerBridge.cs](src-Proxy-XessUpscalerBridge.cs) | The managed half of XeSS; the native half is XessUpscaler.h in the dxgi.dll proxy, which runs Intel's libxess.dll on its D3D12 device and copies the result back into Unity's texture (NativeUpscalerLink). |
