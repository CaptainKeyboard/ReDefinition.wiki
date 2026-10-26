# src/DxgiProxy/RaytracingShaders/RadianceCache.hlsl

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsl)

### function `CacheClear(uint3 id SV_DispatchThreadID)`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsl#L8)

Every entry empty, and the counts zeroed: a cache made anew, or a camera whose history
broke off (RT\_FLAG\_RESET).

### function `CacheBegin(uint3 id SV_DispatchThreadID)`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsl#L23)

The frame's counts zeroed, before its traces count; the entries live kept.

### function `CacheResolve(uint3 id SV_DispatchThreadID)`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsl#L40)

After the frame's traces, a thread per entry of the table: the entries the frame's samples
went into (cacheTouched), their samples blended into their values; and in one slice of
the table, a different one each frame, an entry no ray met for CACHE\_MAX\_AGE frames let
go (GI-1.0, 2.2.1). Neither reads the whole table each frame: its 44 bytes an entry would
pass through the GPU's caches every frame. The blend is Binder et al.'s temporal
integration, "setting alpha := N\_old / (N\_old + N\_new) correctly integrates across
frames", with their first heuristic for a world that changes, "to accumulate samples over
time up to a certain degree [...] using a fixed threshold for the number of samples"
(3.4.1): N\_old is held to CACHE\_MAX\_SAMPLES, so that the value follows a change in the
light within some frames.

