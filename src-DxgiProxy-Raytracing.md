# Raytracing

The raytracing service. It builds the scene's structures on the proxy's Direct3D 12 device and
traces the signals the frame's lighting reads. It denoises them and hands them back to Unity.

## Start here

| File | Read it for |
|---|---|
| [`src/DxgiProxy/Raytracing/Raytracing.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Raytracing.h) | The `Raytracing` class: hand-over, frame, slots, and every member's comment |
| [`src/DxgiProxy/Raytracing/Raytracing.cpp`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Raytracing.cpp) | `Raytracing::OnFrame`, a frame step by step |
| [`src/DxgiProxy/Raytracing/Shaders/RtContract.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h) | The values and layouts the mod, the proxy and the shaders share |
| [`src/DxgiProxy/Raytracing/Shaders/RtCommon.hlsli`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtCommon.hlsli) | The root signature's bindings and the frame's constants |
| [`src/DxgiProxy/Raytracing/RaytracingScene.cpp`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp) | Meshes, materials and each frame's instances in the scene structure |
| [`src/DxgiProxy/Raytracing/RaytracingInternal.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingInternal.h) | The passes, their order and the timestamps the sources share |

## What it does

- `RaytracingDevice.cpp` makes the pipelines, fences, command lists and heaps of the three frame
  slots, and the shared copies of Unity's textures.
- `RaytracingScene.cpp` builds the meshes' structures and each frame's scene. `RaytracingBuild.cpp`
  pools the memory, and `RaytracingBuildFrame.h` batches a frame's builds.
- `RaytracingMegaGeometry.cpp` and `RaytracingOmm.cpp` use NVIDIA's cluster structures and opacity
  micromaps through NVAPI. `RaytracingOmmBake.cpp` is the micromaps' CPU baker.
- `RaytracingCache.cpp` runs the radiance cache, and `RaytracingDenoise.cpp` ReDefinition's own
  denoiser.
- `RaytracingReconstruct.cpp` sends the frame to DLSS Ray Reconstruction, and
  `RaytracingRegenerate.cpp` to AMD's FSR Ray Regeneration where its DLL runs.
- `Shaders` holds the passes in HLSL. CMake compiles each entry point to DXIL and embeds it in
  `dxgi.dll` as `RT_<entry>`.

More:

- [Raytracing from scene to screen](https://github.com/CaptainKeyboard/ReDefinition/blob/main/ent/flow-raytracing.md)
- [How shaders reach the game](https://github.com/CaptainKeyboard/ReDefinition/blob/main/ent/flow-shaders.md)
- [Raytracing](https://github.com/CaptainKeyboard/ReDefinition/blob/main/ent/flow-raytracing.md), "Testing without the game"

## What it uses and what uses it

It uses `Common`, `FrameGeneration`, `Upscalers`, `Diagnostics` and `Latency` (`WaitStats.h`).
`Managed` and `SwapChain` include `Raytracing.h`.

## Rules of the area

- `Shaders/RtContract.h` is plain `#define`s, so C++ and HLSL include it alike. The `static_assert`s
  in `Raytracing.h` hold the proxy's structures to it, and `cbuffer Frame` places its fields by it.
  [`tests/ReDefinition.Tests/RtContractTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtContractTests.cs) holds the mod's `RtNative` to it.
- Positions are camera-relative: the world's axes with the camera at the origin. An instance's
  transform brings its mesh into that space ([`src/DxgiProxy/Raytracing/Raytracing.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Raytracing.h)).
- The main thread hands over meshes, materials and instances under `handOverLock`. It never waits
  for the service's `mutex`, which the render thread holds through a frame. `Raytracing::Status`
  does not take that mutex either.
- A frame uses one of `Raytracing::kSlots` (3) slots. A slot is reused only after the GPU is past
  its last list (`Raytracing::WaitForSlotLocked`).
- A signal pass needs its entry in `REDEFINITION_RT_ENTRIES` in [`src/DxgiProxy/CMakeLists.txt`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/CMakeLists.txt) and
  its row in `kRtPasses`. Without `dxc` the DLL builds without raytracing.
- Mega Geometry, opacity micromaps and the radiance cache are each a setting. If the driver lacks
  the NVAPI operations, the meshes are built the usual way
  ([`src/DxgiProxy/Raytracing/RaytracingMegaGeometry.cpp`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.cpp)).
- `Raytracing` is never destroyed, because at process exit its devices may be gone.

1798 elements in 28 files, 100.0 % documented.

| File | What it is |
|---|---|
| [Raytracing.cpp](src-DxgiProxy-Raytracing-Raytracing.cpp) | Never destroyed, like D3d12Compute: at process exit the devices it holds may be gone. |
| [Raytracing.h](src-DxgiProxy-Raytracing-Raytracing.h) | The service, one for the process (Get): what the managed side hands over, the device's objects, the meshes' structures, and each frame's trace, denoising and copies back. |
| [RaytracingBuild.cpp](src-DxgiProxy-Raytracing-RaytracingBuild.cpp) | The value rounded up to a multiple of the granularity. |
| [RaytracingBuild.h](src-DxgiProxy-Raytracing-RaytracingBuild.h) | A range of an RtBufferPool's chunk. |
| [RaytracingBuildFrame.h](src-DxgiProxy-Raytracing-RaytracingBuildFrame.h) | One frame's work on the meshes' structures. |
| [RaytracingCache.cpp](src-DxgiProxy-Raytracing-RaytracingCache.cpp) | The slots of a bucket, searched by linear probing (Capsaicin's tiles per bucket; Binder et al.'s restricted probing). |
| [RaytracingDenoise.cpp](src-DxgiProxy-Raytracing-RaytracingDenoise.cpp) | The à-trous filter's steps a frame, each at twice the spacing of the one before. |
| [RaytracingDevice.cpp](src-DxgiProxy-Raytracing-RaytracingDevice.cpp) | The proxy's own DLL, whose resources hold the shaders. |
| [RaytracingInternal.h](src-DxgiProxy-Raytracing-RaytracingInternal.h) | The passes, by the signal bit that asks for them, and the entry point each is compiled from (CMakeLists.txt embeds them as RT\_&lt;entry&gt;). |
| [RaytracingMegaGeometry.cpp](src-DxgiProxy-Raytracing-RaytracingMegaGeometry.cpp) | The triangles of a cluster, as RtCommon.hlsli's RT\_TRIANGLE counts them. |
| [RaytracingMegaGeometry.h](src-DxgiProxy-Raytracing-RaytracingMegaGeometry.h) | A build of BLAS from CLAS: the most CLAS in all and in one BLAS. |
| [RaytracingOmm.cpp](src-DxgiProxy-Raytracing-RaytracingOmm.cpp) | The 64-bit FNV-1a offset basis and prime. |
| [RaytracingOmm.h](src-DxgiProxy-Raytracing-RaytracingOmm.h) | How many micromaps of one subdivision level and format an array holds, or a geometry's triangles use. |
| [RaytracingOmmBake.cpp](src-DxgiProxy-Raytracing-RaytracingOmmBake.cpp) | One level's micro-triangles along the curve, and the cells of the grid by the micro-triangle that fills them. |
| [RaytracingOmmBake.h](src-DxgiProxy-Raytracing-RaytracingOmmBake.h) | A micro-triangle's state, as the OMM stores it in two bits (4-state) or one (2-state): D3D12\_RAYTRACING\_OPACITY\_MICROMAP\_STATE. |
| [RaytracingReconstruct.cpp](src-DxgiProxy-Raytracing-RaytracingReconstruct.cpp) | How a frame reaches DLSS Ray Reconstruction (ChooseRoute). |
| [RaytracingRegenerate.cpp](src-DxgiProxy-Raytracing-RaytracingRegenerate.cpp) | The file name of AMD's denoiser DLL. |
| [RaytracingScene.cpp](src-DxgiProxy-Raytracing-RaytracingScene.cpp) | A group as the GPU pass reads it (Raytracing/Shaders/GpuInstances.hlsl). |
| [Denoise.hlsl](src-DxgiProxy-Raytracing-Shaders-Denoise.hlsl) | A dispatch's root constants (RaytracingDenoise.cpp); iteration is the à-trous step's number from 0. |
| [GpuInstances.hlsl](src-DxgiProxy-Raytracing-Shaders-GpuInstances.hlsl) | A run of the GPU's instances as AddGpuInstancesLocked writes it (GpuGroup, RaytracingScene.cpp): one mesh and material for all of them. |
| [RadianceCache.hlsl](src-DxgiProxy-Raytracing-Shaders-RadianceCache.hlsl) | Every entry empty, and the counts zeroed: a cache made anew, or a camera whose history broke off (RT\_FLAG\_RESET). |
| [RadianceCache.hlsli](src-DxgiProxy-Raytracing-Shaders-RadianceCache.hlsli) | Where a cell lies in the table: its bucket, and the fingerprint its slot holds (CacheKeyAt). |
| [Raytracing.hlsl](src-DxgiProxy-Raytracing-Shaders-Raytracing.hlsl) | u0: how much of the sun a pixel sees, 0 to 1, in x; the pixel's view depth (clip w) in w, by which the next frame's lighting finds the pixel again. |
| [Reconstruct.hlsl](src-DxgiProxy-Raytracing-Shaders-Reconstruct.hlsl) | ReconstructGuides' reflections, the hit distance in w; the four guides written. |
| [Regenerate.hlsl](src-DxgiProxy-Raytracing-Shaders-Regenerate.hlsl) | The four guides written: linear depth, motion, normals, specular albedo. |
| [RegenerateAlbedo.hlsl](src-DxgiProxy-Raytracing-Shaders-RegenerateAlbedo.hlsl) | The guide written, 0 under the sky. |
| [RtCommon.hlsli](src-DxgiProxy-Raytracing-Shaders-RtCommon.hlsli) | Per instance of the scene, by its InstanceID (Raytracing.h, InstanceData; GpuInstances.hlsl writes the GPU's). |
| [RtContract.h](src-DxgiProxy-Raytracing-Shaders-RtContract.h) | The render events' ids the managed side issues on Unity's render thread (ManagedBridge.cpp, DispatchRenderEvent): a frame, a Ray Reconstruction frame, its release, the release of all. |
