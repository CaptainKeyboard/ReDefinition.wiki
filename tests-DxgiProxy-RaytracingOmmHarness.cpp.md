# tests/DxgiProxy/RaytracingOmmHarness.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp)

## struct `NvApi`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L45)

NVAPI's functions for opacity micromaps, from the driver's nvapi64.dll.

### field `NvApi::caps`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L49)

The raytracing caps, the pipeline options, a micromap array's sizes and build, a
structure's sizes and build with micromaps.

### field `NvApi::options`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L50)

(with the comment of the run above)

### field `NvApi::arrayPrebuild`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L51)

(with the comment of the run above)

### field `NvApi::buildArray`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L52)

(with the comment of the run above)

### field `NvApi::prebuild`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L53)

(with the comment of the run above)

### field `NvApi::build`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L54)

(with the comment of the run above)

### function `NvApi::Load`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L58)

NVAPI loaded from System32 and initialised, the functions looked up by their ids;
false where any is missing.

## struct `Gpu`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L97)

The checks' own Direct3D 12 device and what a probe records and waits on.

### field `Gpu::device`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L101)

The device, its queue, allocator and list; the fence, its last value and the event
waits take; the probe shader's root signature and pipeline (OmmProbe.hlsl); NVAPI.

### field `Gpu::queue`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L102)

(with the comment of the run above)

### field `Gpu::allocator`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L103)

(with the comment of the run above)

### field `Gpu::list`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L104)

(with the comment of the run above)

### field `Gpu::fence`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L105)

(with the comment of the run above)

### field `Gpu::fenceValue`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L106)

(with the comment of the run above)

### field `Gpu::event`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L107)

(with the comment of the run above)

### field `Gpu::root`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L108)

(with the comment of the run above)

### field `Gpu::pipeline`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L109)

(with the comment of the run above)

### field `Gpu::nvapi`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L110)

(with the comment of the run above)

### function `Gpu::Buffer(UINT64 size ,D3D12_HEAP_TYPE heap ,D3D12_RESOURCE_FLAGS flags ,D3D12_RESOURCE_STATES state)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L114)

A committed buffer on that heap: upload buffers in GENERIC\_READ, readback ones in
COPY\_DEST, the rest in the state given; null where it could not be made.

### function `Gpu::Upload(const void * bytes ,size_t size)`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L130)

An upload buffer holding a copy of the bytes; null where it could not be made.

### function `Gpu::Wait`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L146)

Until the queue is past everything submitted so far.

## struct `Probe`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L159)

What one probe asks for. The triangles all have the same micro-triangles, `level`
times subdivided.

### field `Probe::level`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L162)

The subdivision level, and the OMMs' format: 2 or 4 states.

### field `Probe::format`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L163)

(with the comment of the run above)

### field `Probe::rest`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L166)

0: OMM k has micro-triangle k opaque, the rest transparent;
1: the rest unknown transparent; 2: the rest unknown opaque.

### field `Probe::special`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L168)

Special indices in place of OMMs: the triangle t takes special[t % 4].

### field `Probe::specialIndex`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L169)

(with the comment of the run above)

### field `Probe::triangles`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L172)

How many triangles, where special.

### field `Probe::geometryFlags`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L173)

(with the comment of the run above)

### field `Probe::instanceFlags`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L174)

(with the comment of the run above)

### field `Probe::blasFlags`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L175)

(with the comment of the run above)

### field `Probe::rayFlags`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L176)

(with the comment of the run above)

### field `Probe::writeTable`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L177)

(with the comment of the run above)

### field `Probe::expectation`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L179)

The shader's expectation (OmmProbe.hlsl).

## struct `Outcome`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L183)

What a probe found.

### field `Outcome::ok`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L188)

Whether it ran. Then the shader's 64 counts (misses, hits, rays that met a candidate, rays
not as expected, then the first 60 of those). Then per ray its result where writeTable
asked, and the driver's sizes of the micromap array and the structure.

### field `Outcome::counts`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L189)

(with the comment of the run above)

### field `Outcome::table`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L190)

(with the comment of the run above)

### field `Outcome::ommBytes`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L191)

(with the comment of the run above)

### field `Outcome::blasBytes`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L192)

(with the comment of the run above)

## struct `Conservative`

[line 470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L470)

What the baker is held to for a mesh of triangles. A micro-triangle it calls transparent
has coverage 0 at every point sampled in it, and one it calls opaque has coverage 1. The
check also counts how many it leaves unknown that the samples all found uniform.

### field `Conservative::microTriangles`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L474)

The micro-triangles checked; those whose state the samples contradict; those left
unknown that the samples found uniform; those left unknown.

### variable `nv`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L27)

NVAPI's opacity micromap declarations (RaytracingOmm.h).

### variable `bake`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L29)

The proxy's baker (RaytracingOmmBake.h).

### variable `failures`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L34)

The checks failed so far; RunOmmDriverChecks returns how many.

### function `Check(bool passed ,const char * what ,const std string & detail)`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L37)

A check's line, PASS or FAIL, with what it checks and what it found; a failure counted.

### function `BufferDesc(UINT64 size ,D3D12_RESOURCE_FLAGS flags D3D12_RESOURCE_FLAG_NONE)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L82)

A buffer's description: at least 256 bytes, row major.

### function `Run(Gpu & gpu ,const Probe & probe)`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L197)

One probe on the driver: its OMMs and triangles built into an array and a structure, a
ray at the centre of every micro-triangle traced, and what the rays met read back.

### function `MakeAlpha(F f)`

[line 457](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L457)

A texture of the alpha channel alone: f(x, y) in texel coordinates.

### function `Verify(const bake TriangleUv * triangles ,size_t count ,const uint8_t * alpha ,const bake Baked & baked)`

[line 479](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L479)

The baked micromaps of a mesh's triangles against the coverage sampled at sixteen points
in each micro-triangle.

### function `RandomTriangles(size_t count ,float spread)`

[line 528](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L528)

Random texture coordinates, a fixed sequence, over a few tiles, and the triangles' size
from a texel to the whole tile.

### function `RunOmmBakerChecks`

[line 552](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L552)

The order of the micro-triangles and the baker, on the CPU.

### function `RunOmmDriverChecks(IDXGIAdapter1 * adapter ,const wchar_t * shaderPath ,bool dumpTable)`

[line 703](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingOmmHarness.cpp#L703)

Runs the checks on this adapter; the number of those that failed.

