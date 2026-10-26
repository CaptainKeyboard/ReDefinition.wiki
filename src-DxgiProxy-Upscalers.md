# Upscalers

The upscalers the proxy runs for the mod: DLSS, AMD's upscaler DLL and XeSS. DLSS Ray
Reconstruction serves raytraced frames.

## Start here

| File | Read it for |
|---|---|
| [`src/DxgiProxy/Upscalers/Dlss.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.h) | `DlssPacket`, the render events and `Dlss`, which runs on Unity's device |
| [`src/DxgiProxy/Upscalers/AmdUpscaler.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h) | `AmdUpscalerPacket` and the way a frame crosses to Direct3D 12 and back |
| [`src/DxgiProxy/Upscalers/XessUpscaler.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h) | XeSS on the same path, with AMD's packet layout |
| [`src/DxgiProxy/Upscalers/DlssRayReconstruction.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.h) | Ray Reconstruction through NGX on Direct3D 12 |
| [`src/DxgiProxy/Upscalers/NgxCore.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h) | NGX's parameter map, loading, and the lock every NGX call holds |
| [`src/DxgiProxy/Upscalers/NvidiaGpu.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h) | Which NVIDIA architecture the adapter is, through NVAPI |

## What it does

- `Dlss` evaluates DLSS Super Resolution through NGX on Unity's own Direct3D 11 device. It
  answers render event 2 for a frame, 3 for the release and 6 for the render sizes of each mode.
- `AmdUpscaler` and `XessUpscaler` run on the proxy's Direct3D 12 device. They copy Unity's
  colour, depth and motion vectors into shared textures, upscale on the queue, and copy the result
  back. A shared fence orders the two devices. Render events are 4 and 5, and 7 and 8.
- AMD's DLL decides which FSR runs for the GPU, FSR 4 or the FSR 3.1 it carries.
  `AmdUpscaler::Provider` reports it.
- `DlssRayReconstruction` is NGX's Ray Reconstruction on Direct3D 12, in place of Super
  Resolution for a raytraced frame. `Raytracing` calls it.
- `NgxCore` loads the driver's NGX and declares its parameter map.
- `NvidiaGpu` asks NVAPI for the adapter's architecture and hands out NVAPI functions by id.
  `Latency`, `Raytracing` and `FrameGeneration` use both.

The runtimes load from next to `KSP_x64.exe` or from the folders in the ini (`dlssDirectory`,
`amdUpscalerDirectory`, `xessDirectory`). See [The upscaler](https://github.com/CaptainKeyboard/ReDefinition/blob/main/ent/flow-frame.md)
and [A frame in the mod](https://github.com/CaptainKeyboard/ReDefinition/blob/main/ent/flow-frame.md) for the C# side of a frame.

## What it uses and what uses it

It uses `Common` and `FrameGeneration` (`FidelityFx.h`, `FrameGeneration.h`). `SwapChain` attaches
the devices, `Managed` dispatches the render events, and `Raytracing`, `FrameGeneration` and
`Latency` use `NvidiaGpu.h`.

## Rules of the area

- Every upscaler runs on Unity's render thread, from a render event of the upscaler's dispatch
  buffer. The main thread reads only `Dlss::Status` and `Dlss::RenderSizes`.
- NGX is not thread-safe. Every call into it holds `NgxMutex`, and Ray Reconstruction's calls on
  Direct3D 12 take the same lock as Super Resolution's ([`src/DxgiProxy/Upscalers/NgxCore.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h)).
- A packet carries its size and magic. `DlssPacket` is 88 bytes and `AmdUpscalerPacket` 112, both
  held by `static_assert`. The mod also compares the sizes the exports `KspDlssPacketSize` and
  `KspAmdUpscalerPacketSize` return. [`tests/ReDefinition.Tests/DlssPacketLayoutTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssPacketLayoutTests.cs) holds the
  mod's copy of the DLSS packet.
- The Direct3D 12 upscalers need the swapchain proxy to have attached its devices
  (`AmdUpscaler::Attached`). Without that, nothing runs.
- Singletons here are never destroyed, because at process exit the devices they hold may be gone.

538 elements in 12 files, 100.0 % documented.

| File | What it is |
|---|---|
| [AmdUpscaler.cpp](src-DxgiProxy-Upscalers-AmdUpscaler.cpp) | The DLL's file name, looked for in RuntimeFolder(). |
| [AmdUpscaler.h](src-DxgiProxy-Upscalers-AmdUpscaler.h) | AMD's upscaler through its FidelityFX API, on the proxy's D3D12 device. |
| [Dlss.cpp](src-DxgiProxy-Upscalers-Dlss.cpp) | The driver's D3D11 exports the proxy calls. |
| [Dlss.h](src-DxgiProxy-Upscalers-Dlss.h) | DLSS Super Resolution through NVIDIA's NGX, on Unity's D3D11 device. |
| [DlssRayReconstruction.cpp](src-DxgiProxy-Upscalers-DlssRayReconstruction.cpp) | The driver's D3D12 exports the proxy calls. |
| [DlssRayReconstruction.h](src-DxgiProxy-Upscalers-DlssRayReconstruction.h) | DLSS Ray Reconstruction through NVIDIA's NGX on the proxy's Direct3D 12 device. |
| [NgxCore.cpp](src-DxgiProxy-Upscalers-NgxCore.cpp) | The driver's NGX core once loaded, and the lock its loading takes. |
| [NgxCore.h](src-DxgiProxy-Upscalers-NgxCore.h) | NGX's parameter map. |
| [NvidiaGpu.cpp](src-DxgiProxy-Upscalers-NvidiaGpu.cpp) | A logical GPU's data (NvAPI\_GPU\_GetLogicalGpuInfo): its adapter and physical GPUs. |
| [NvidiaGpu.h](src-DxgiProxy-Upscalers-NvidiaGpu.h) | An NVIDIA GPU as NVAPI names it. |
| [XessUpscaler.cpp](src-DxgiProxy-Upscalers-XessUpscaler.cpp) | The DLL's file name, looked for in RuntimeFolder(). |
| [XessUpscaler.h](src-DxgiProxy-Upscalers-XessUpscaler.h) | Intel's XeSS Super Resolution on the proxy's D3D12 device, from the player's libxess.dll (next to KSP\_x64.exe or in xessDirectory, Config.h). |
