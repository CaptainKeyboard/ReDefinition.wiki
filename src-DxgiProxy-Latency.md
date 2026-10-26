# Latency

What shortens the time from an input to the screen: NVIDIA Reflex, AMD Anti-Lag 2, Intel XeLL and
the latency brake. It also holds the measures that say where a frame's time goes.

## Start here

| File | Read it for |
|---|---|
| [`src/DxgiProxy/Latency/LowLatency.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h) | `LowLatency`: the modes, where each call comes from, what `Describe` reports |
| [`src/DxgiProxy/Latency/LowLatency.cpp`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp) | Reflex through NVAPI, Anti-Lag 2, XeLL, the brake and the latency measure |
| [`src/DxgiProxy/Latency/BrakeController.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/BrakeController.h) | The brake's controller, free of the GPU and the clock |
| [`src/DxgiProxy/Latency/WaitStats.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/WaitStats.h) | `WaitTimer`: the proxy's CPU waits, counted by kind |
| [`src/DxgiProxy/Latency/LoadMonitor.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h) | The CPU and GPU load, sampled once a second |

## What it does

- `LowLatency::BeginGameFrame` runs on the main thread where a frame begins. It runs the brake or
  Anti-Lag 2's delay, Reflex's or XeLL's sleep, and then the simulation marker.
- `LowLatency::BeforePresent` and `LowLatency::AfterPresent` run on the presenting thread around
  the swapchain's `Present`. They send the present markers and signal the measure's fence.
- The measure runs from the frame's start to the GPU's end of its `Present`. It is the same on
  every GPU, and it logs its median and 90th percentile.
- `BrakeController` turns the frame's wall time and the waits the proxy met into the sleep before
  the next frame. `WaitStats.h` counts those waits.
- `LoadMonitor` reads the CPU time of the main thread and the render thread, and the GPU engine's
  load. It does so once a second on a thread of its own and hands them to the mod.
- `CpuSampler` samples where the main thread spends its time in native code and writes a file.

See [Low latency](https://github.com/CaptainKeyboard/ReDefinition/blob/main//Latency/README.md),
[The proxy's present path](https://github.com/CaptainKeyboard/ReDefinition/blob/main/ent/flow-proxy-present.md) and
[Measure where the frame's time goes](https://github.com/CaptainKeyboard/ReDefinition/blob/main/DME.md).

## What it uses and what uses it

It uses `Common`, `FrameGeneration` (`XessFg.h`) and `Upscalers` (`NvidiaGpu.h`). `SwapChain` calls
the present hooks and includes `WaitStats.h` and `LoadMonitor.h`. `Managed` exports the rest, and
`Raytracing` counts its slot waits with `WaitStats.h`.

## Rules of the area

- `LowLatency::Describe` reports one mode: 1 Reflex through NVAPI, 2 Streamline's Reflex with
  DLSS frame generation, 3 Anti-Lag 2, 4 XeLL, 0 none. The brake runs where none of the others
  lowers the latency.
- Under DLSS frame generation, Streamline brings its own Reflex and `LowLatency` stays out of its
  way. Reflex and Anti-Lag 2 stay off under XeSS-FG's swapchain.
- The sleep and the markers go on every frame, whether low latency is on or not
  (`LowLatency::BeginGameFrame`).
- The brake sleeps before Streamline's Reflex sleep, so that Reflex sleeps and marks after it
  (`LowLatency::BrakeBeforeFrame`).
- `BrakeController` has no Direct3D and no clock in it, so [`tests/DxgiProxy/ProxyHarness.cpp`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp) runs
  it on any machine.
- `LoadMonitor` does nothing while `enabled=0`, and the render thread never waits for it
  (`LoadMonitor::SetAllowed`).
- `CpuSampler` calls nothing that takes a lock while the main thread is stopped. That thread may
  hold the loader's or the heap's lock ([`src/DxgiProxy/Latency/CpuSampler.h`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.h)).

312 elements in 8 files, 100.0 % documented.

| File | What it is |
|---|---|
| [BrakeController.h](src-DxgiProxy-Latency-BrakeController.h) | The latency brake's controller (LowLatency::Brake), free of the GPU and of the clock so that the harness can run it (ProxyHarness.cpp, "brake controller"). |
| [CpuSampler.cpp](src-DxgiProxy-Latency-CpuSampler.cpp) | A loaded module's address range, for telling return addresses from other values. |
| [CpuSampler.h](src-DxgiProxy-Latency-CpuSampler.h) | The main thread's sampler described above, one run at a time. |
| [LoadMonitor.cpp](src-DxgiProxy-Latency-LoadMonitor.cpp) | One thread's share of a core since its last sample; -1 on the first sample of a handle, or when it could not be read. |
| [LoadMonitor.h](src-DxgiProxy-Latency-LoadMonitor.h) | The sampler of the main and render threads' CPU time and the GPU's load, described above. |
| [LowLatency.cpp](src-DxgiProxy-Latency-LowLatency.cpp) | Reflex's mode, for NvAPI\_D3D\_SetSleepMode. |
| [LowLatency.h](src-DxgiProxy-Latency-LowLatency.h) | Lower latency for the game's frames where Streamline's Reflex does not run (frame generation off, FSR's, DLSS Ray Reconstruction alone), and a measure of it on every GPU. |
| [WaitStats.h](src-DxgiProxy-Latency-WaitStats.h) | The waits told apart, each with its own sum; Count is their number. |
