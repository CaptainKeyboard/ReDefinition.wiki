# src/DxgiProxy/Raytracing/Shaders/RadianceCache.hlsl

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RadianceCache.hlsl)

### function `CacheClear(uint3 id SV_DispatchThreadID)`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RadianceCache.hlsl#L8)

Every entry empty, and the counts zeroed: a cache made anew, or a camera whose history
broke off (RT\_FLAG\_RESET).

### function `CacheBegin(uint3 id SV_DispatchThreadID)`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RadianceCache.hlsl#L23)

The frame's counts zeroed, before its traces count; the entries live kept.

### function `CacheResolve(uint3 id SV_DispatchThreadID)`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RadianceCache.hlsl#L35)

After the frame's traces, a thread per entry of the table. The entries the frame's samples
went into (cacheTouched) have their samples blended into their values. In one slice of
the table, a different one each frame, an entry no ray met for CACHE\_MAX\_AGE frames is let
go (GI-1.0, 2.2.1). Neither reads the whole table each frame: its 44 bytes an entry would
pass through the GPU's caches every frame.

