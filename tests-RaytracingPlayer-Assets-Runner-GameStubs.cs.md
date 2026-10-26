# tests/RaytracingPlayer/Assets/Runner/GameStubs.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/GameStubs.cs)

## class `ReDefinition.Probe.GpuProfiler`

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

## class `ReDefinition.Proxy.ProxyLoad`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/GameStubs.cs#L27)

Whether Windows refused the game's dxgi.dll proxy (src/Proxy/ProxyLoad.cs), which
NativeUpscalerLink names first: the test player loads the proxy by its own path.

### property `ReDefinition.Proxy.ProxyLoad.Refused`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/GameStubs.cs#L30)

No refusal to name: the test player loads the proxy itself.

## class `ReDefinition.Scenery.KscGround`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/GameStubs.cs#L42)

The space centre's lawn material, which RtMaterialIntent and RtStockTerrain ask whether a material is
(src/Scenery/KscGround.cs): the test player has no space centre, so no material is.

### field `ReDefinition.Scenery.KscGround.LawnColour`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/GameStubs.cs#L45)

The lawn's colour as the shader draws it; unused where no material is the lawn's.

### method `ReDefinition.Scenery.KscGround.Draws(UnityEngine.Material)`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/GameStubs.cs#L48)

Never: the test player's materials are not the space centre's lawn.

## class `ReDefinition.Raytracing.RtKspMods`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/GameStubs.cs#L59)

Parallax's grass ranges, which RtCamera reads for the meadow's shade (src/Raytracing/Ksp/RtKspMods.cs): the
test player has no Parallax, so there is no grass.

### method `ReDefinition.Raytracing.RtKspMods.ParallaxGrassRange(float)`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/GameStubs.cs#L62)

No grass range about the camera or the vessel.

### method `ReDefinition.Raytracing.RtKspMods.ParallaxVessel(UnityEngine.Vector3)`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/RaytracingPlayer/Assets/Runner/GameStubs.cs#L69)

No vessel grass: the camera's own position.

