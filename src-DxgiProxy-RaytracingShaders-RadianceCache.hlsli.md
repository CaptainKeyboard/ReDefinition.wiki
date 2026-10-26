# src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli)

### variable `cacheChecksums`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L71)

The cache's buffers, as root UAVs (RaytracingDevice.cpp, BuildPipelinesLocked): per entry
its fingerprint (0 for none), the frame's sums (rgb quantized, and the count), its value
(rgb, and the samples it holds) and the frame it was last met in; past the entries, in
cacheMeta, the counts (RT\_CACHE\_STAT\_\*); the entries the frame's samples went into, as
many as RT\_CACHE\_STAT\_TOUCHED counts, for the resolve.

### variable `cacheAccumulation`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L72)

(with the comment of the run above)

### variable `cacheValues`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L73)

(with the comment of the run above)

### variable `cacheMeta`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L74)

(with the comment of the run above)

### variable `cacheTouched`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L75)

(with the comment of the run above)

### macro `CACHE_ON`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L82)

The cache's state from cbuffer Frame (RaytracingCache.cpp, WriteRadianceCacheConstantsLocked):
whether the frame reads it and writes it; the frame's count and the cells' angle; the least
cell, the most samples an entry keeps, the samples a cell is read from, the chance a path
refreshes a warm cell; the buckets, the slots of a bucket, the entries, the frames an entry
is kept unmet, and the debug view (rtRadianceCacheDebug: 1 the values, 2 the cells; 0 none).

### macro `CACHE_UPDATE`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L83)

(with the comment of the run above)

### macro `CACHE_FRAME`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L84)

(with the comment of the run above)

### macro `CACHE_ANGLE`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L85)

(with the comment of the run above)

### macro `CACHE_MIN_CELL`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L86)

(with the comment of the run above)

### macro `CACHE_MAX_SAMPLES`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L87)

(with the comment of the run above)

### macro `CACHE_WARM_SAMPLES`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L88)

(with the comment of the run above)

### macro `CACHE_REFRESH`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L89)

(with the comment of the run above)

### macro `CACHE_BUCKETS`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L90)

(with the comment of the run above)

### macro `CACHE_PROBES`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L91)

(with the comment of the run above)

### macro `CACHE_ENTRIES`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L92)

(with the comment of the run above)

### macro `CACHE_MAX_AGE`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L93)

(with the comment of the run above)

### macro `CACHE_DEBUG`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L94)

(with the comment of the run above)

### macro `RT_CACHE_STAT_INSERTED`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L98)

The counts, at CACHE\_ENTRIES + these in cacheMeta (Raytracing.h, kCacheStats): the
frame's, zeroed before its traces (CacheBegin), and the entries live, kept.

### macro `RT_CACHE_STAT_FULL`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L99)

(with the comment of the run above)

### macro `RT_CACHE_STAT_QUERIES`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L100)

(with the comment of the run above)

### macro `RT_CACHE_STAT_WARM`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L101)

(with the comment of the run above)

### macro `RT_CACHE_STAT_LIVE`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L102)

(with the comment of the run above)

### macro `RT_CACHE_STAT_EVICTED`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L103)

(with the comment of the run above)

### macro `RT_CACHE_STAT_SAMPLES`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L104)

(with the comment of the run above)

### macro `RT_CACHE_STAT_TOUCHED`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L105)

(with the comment of the run above)

### macro `RT_CACHE_STATS`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L106)

(with the comment of the run above)

### macro `RT_CACHE_AGE_SLICES`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L109)

The resolve looks at one slice of the table in this many each frame for entries to evict:
an entry goes up to that many frames after CACHE\_MAX\_AGE.

### variable `kCacheNone`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L112)

The entry index of no entry: a lookup that found none.

### variable `kCacheTile`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L115)

The tile the anchor is counted in, in metres: the largest cell, so that every cell size,
a power of two, divides it.

### variable `kCacheQuantize`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L119)

Capsaicin's kHashGridCache\_FloatQuantize: the sums as integers, for atomic adds. A
sample's channel is held to kCacheMostSample, so that a frame's sum of a cell overflows
only past four thousand of the brightest samples.

### variable `kCacheMostSample`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L120)

(with the comment of the run above)

### variable `kCachePrimaryFrames`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L123)

How many frames take turns at writing a pixel's own ray into its cell (Raytracing.hlsl,
DiffuseLightAt).

### function `CacheCount(uint stat ,bool counted ,bool less false)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L127)

The counts summed over the wave, one atomic add for it (stat RT\_CACHE\_STAT\_\*); taken off
where `less`.

### function `CacheXxHash(uint value)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L136)

Capsaicin's xxHash (math/hash.hlsl), after Jarzynski and Olano, "Hash Functions for GPU
Rendering" (2020); the PCG hash is RtCommon.hlsli's Pcg, the same as Capsaicin's pcgHash.

### function `CacheCellSize(float distance)`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L150)

The cell's size at a distance from the camera: as Capsaicin's HashGridCache\_GetDesc, the
distance times the angle of rtRadianceCacheCellPixels pixels, at least the least cell,
down to a power of two -- here of a metre --, at most kCacheTile.

### struct `CacheKey`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L157)

Where a cell lies in the table: its bucket, and the fingerprint its slot holds (CacheKeyAt).

### field `CacheKey::bucket`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L160)

The bucket's index (CACHE\_BUCKETS of them), and the fingerprint, never 0.

### field `CacheKey::checksum`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L161)

(with the comment of the run above)

### function `CacheKeyAt(float3 position ,float3 normal ,float rayLength ,bool jitter ,inout Random random)`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L169)

The key of a point on a surface: Binder's algorithm 1, the level by the distance, the
point jittered by up to half a cell along the surface, its level again, its cell; then
Capsaicin's descriptor -- the level, the cell, the direction quantized to five steps an
axis, GI-1.0's test of the ray's length against the cell -- through the PCG hash for the
bucket and xxHash for the fingerprint, never 0, which marks an empty slot.

### function `CacheFind(CacheKey key)`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L198)

The entry of a key, or kCacheNone: its bucket searched to the end (HashGridCache\_FindCell
stops at the first empty slot; here an evicted entry leaves one in the middle).

### function `CacheInsert(CacheKey key)`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L210)

The entry of a key, made where there is none (HashGridCache\_InsertCell: the fingerprint
set into the first empty slot by compare-and-exchange); kCacheNone where its bucket is
full.

### function `CacheLookup(float3 position ,float3 normal ,float rayLength ,inout Random random ,out float4 value)`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L234)

The cache's value at a surface point, the light arriving there as Radiance gives it for
a cosine-weighted ray (rgb), and the samples it holds (w); false where it has no entry.
Meeting it keeps it from ageing out.

### function `CacheAdd(float3 position ,float3 normal ,float rayLength ,float3 sample ,inout Random random)`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RadianceCache.hlsli#L253)

A sample of the light arriving at a surface point into the frame's sums of its cell. The
sum rounds at random (floor of value + u), which keeps its mean. The lanes of a wave that
add to the same entry are summed first and one of them adds for all: the pixels side by
side share their cells, and atomic adds to one address wait for each other -- GI-1.0,
2.2.1: "The main bottleneck of a global hash map, such as the one we are describing, is
the extensive use of atomic operations for each insertion into the cache."

