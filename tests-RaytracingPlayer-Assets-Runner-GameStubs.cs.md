# tests/RaytracingPlayer/Assets/Runner/GameStubs.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/GameStubs.cs)

### class `ReDefinition.Probe.GpuProfiler`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/GameStubs.cs#L8)

The GPU profiler's markers that RtCamera puts in its command buffers, as
src/Probe/GpuProfiler.cs has them: the test player has no profiler, so none are
put in.

### property `ReDefinition.Probe.GpuProfiler.On`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/GameStubs.cs#L11)

Never on, so RtCamera adds no markers.

### method `ReDefinition.Probe.GpuProfiler.Mark(CommandBuffer,string)`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/GameStubs.cs#L17)

Puts no marker in: there is no profiler to read it.

### class `ReDefinition.Bridges.ProxyLoad`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/GameStubs.cs#L27)

Whether Windows refused the game's dxgi.dll proxy (src/Bridges/ProxyLoad.cs), which
NativeUpscalerLink names first: the test player loads the proxy by its own path.

### property `ReDefinition.Bridges.ProxyLoad.Refused`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/GameStubs.cs#L30)

No refusal to name: the test player loads the proxy itself.

