# src/DxgiProxy/Raytracing/RaytracingCache.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp)

### variable `redefinition::kCacheProbes`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp#L26)

The slots of a bucket, searched by linear probing (Capsaicin's tiles per bucket;
Binder et al.'s restricted probing).

### variable `redefinition::kCacheEntryBytes`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp#L29)

Per entry: the fingerprint (4 bytes), the frame's sums (16), the value (16), the
frame it was last met in (4), its place on the resolve's list (4).

### variable `redefinition::kCacheTile`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp#L31)

The tile the anchor is counted in, RadianceCache.hlsli's kCacheTile.

### variable `redefinition::kCacheWarmShare`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp#L35)

A cell is read once it holds this share of the most samples it keeps; a path that
meets a cell it could read traces on all the same with this chance, and refreshes
it (RtCommon.hlsli, Radiance).

### variable `redefinition::kCacheRefresh`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp#L36)

(with the comment of the run above)

### variable `redefinition::kCacheLogMs`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp#L38)

Seconds between the cache's lines in the log.

### function `redefinition::ClipToWorld(const float * m ,double x ,double y ,double z ,double out)`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp#L42)

The camera-relative point a clip-space point stands for, as RtCommon.hlsli's
ClipToWorld, in doubles.

### function `redefinition::Raytracing::PrepareRadianceCacheLocked(FrameWork & frame)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp#L52)

(documented at its other declaration)

### function `redefinition::Raytracing::WriteRadianceCacheConstantsLocked(RtFrameConstants & constants)`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp#L141)

(documented at its other declaration)

### function `redefinition::Raytracing::CachedPipelineLocked(uint32_t signal ,ID3D12PipelineState * plain)`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp#L171)

(documented at its other declaration)

### function `redefinition::Raytracing::BindRadianceCacheLocked`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp#L179)

(documented at its other declaration)

### function `redefinition::Raytracing::BeginRadianceCacheLocked(FrameWork & frame)`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp#L192)

(documented at its other declaration)

### function `redefinition::Raytracing::ResolveRadianceCacheLocked(FrameWork & frame)`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp#L210)

(documented at its other declaration)

### function `redefinition::Raytracing::ReadRadianceCacheStatsLocked(UINT slotNumber)`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp#L231)

(documented at its other declaration)

### function `redefinition::Raytracing::ReleaseRadianceCacheLocked(Slot * holder)`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingCache.cpp#L267)

(documented at its other declaration)

