# tests/DxgiProxy/OmmProbe.hlsl

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/OmmProbe.hlsl)

### variable `scene`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/OmmProbe.hlsl#L7)

The harness's check of an opacity micromap against the driver (RaytracingHarness.cpp,
RaytracingOmmHarness.cpp): a ray at the centre of each micro-triangle of each of a grid of
triangles, every triangle with an OMM of its own. Compiled to DXIL by the build
(CMakeLists.txt) as the passes are, with the same ray query and no shader model 6.9.

Thread t is the ray for triangle t / cells at the centre of micro-triangle t % cells.

### variable `centres`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/OmmProbe.hlsl#L8)

(with the comment of the run above)

### variable `table`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/OmmProbe.hlsl#L9)

(with the comment of the run above)

### variable `counts`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/OmmProbe.hlsl#L10)

(with the comment of the run above)

### cbuffer `Constants`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/OmmProbe.hlsl#L14)

What the harness sets per dispatch: the grid, the rays, what to expect, whether to fill the table, and
the ray flags.

### field `Constants::cells`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/OmmProbe.hlsl#L16)

micro-triangles of a triangle

### field `Constants::columns`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/OmmProbe.hlsl#L17)

triangles in a row of the grid

### field `Constants::total`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/OmmProbe.hlsl#L18)

rays

### field `Constants::expectation`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/OmmProbe.hlsl#L21)

0: the micro-triangle k of triangle k is the one that is opaque; 1: all that is
opaque is the triangle's, so any ray is expected to hit; 2: none is opaque.

### field `Constants::writeTable`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/OmmProbe.hlsl#L22)

(with the comment of the run above)

### field `Constants::rayFlags`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/OmmProbe.hlsl#L23)

(with the comment of the run above)

### function `main(uint3 id SV_DispatchThreadID)`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/OmmProbe.hlsl#L29)

One ray per thread up the grid. Its result goes into table where asked, and into counts: misses, hits, rays
that met a candidate, then the rays whose hit was not the expected one. The first 60 of those go in as
triangle &lt;&lt; 16 | micro-triangle.

