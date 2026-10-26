# src/DxgiProxy/Raytracing/RaytracingOmmBake.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h)

## enum `redefinition::omm::State`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L26)

A micro-triangle's state, as the OMM stores it in two bits (4-state) or one (2-state):
D3D12\_RAYTRACING\_OPACITY\_MICROMAP\_STATE.

### enum member `redefinition::omm::State::kTransparent`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L30)

A ray passes, or stops; unknown, left to the shader, with the state a 2-state
reading takes it as.

### enum member `redefinition::omm::State::kOpaque`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L31)

(with the comment of the run above)

### enum member `redefinition::omm::State::kUnknownTransparent`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L32)

(with the comment of the run above)

### enum member `redefinition::omm::State::kUnknownOpaque`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L33)

(with the comment of the run above)

## struct `redefinition::omm::Corners`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L51)

The micro-triangle at `index` of an OMM subdivided `level` times, along the OMM's
space-filling curve, as its three corners on the base triangle's barycentric grid.
A corner is (u, v) with the triangle's vertex 0 at (0, 0), vertex 1 at (2^level, 0)
and vertex 2 at (0, 2^level). The u and v are the weights of vertices 1 and 2, the
hit's barycentrics in a ray query. The corners keep the order the curve enters them.

### field `redefinition::omm::Corners::u`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L54)

The three corners' u, then their v, in that order.

### field `redefinition::omm::Corners::v`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L55)

(with the comment of the run above)

## struct `redefinition::omm::TriangleUv`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L66)

One triangle's texture coordinates: u, v of its three vertices.

### field `redefinition::omm::TriangleUv::uv`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L69)

Per vertex, in the triangle's order, its u and v.

## struct `redefinition::omm::Entry`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L76)

The baker's result for a mesh: the OMMs, packed, and for each triangle either the
index of its OMM among them or a special index (RaytracingOmm.h, nvomm::kIndex\*).
Every OMM is 4-state: two bits a micro-triangle, the first micro-triangle in the
lowest bits of the first byte.

### field `redefinition::omm::Entry::byteOffset`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L80)

An OMM: where it starts in the packed data, its level, and its format
(kFormat4State), as nvomm::Desc takes them.

### field `redefinition::omm::Entry::level`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L81)

(with the comment of the run above)

### field `redefinition::omm::Entry::format`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L82)

(with the comment of the run above)

## struct `redefinition::omm::Baked`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L85)

The result itself, as the comment above says, with the counts the log reports.

### field `redefinition::omm::Baked::data`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L88)

The packed OMMs, their entries, and per triangle its OMM's index or special index.

### field `redefinition::omm::Baked::entries`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L89)

(with the comment of the run above)

### field `redefinition::omm::Baked::triangleIndex`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L90)

(with the comment of the run above)

### field `redefinition::omm::Baked::levelCount`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L92)

OMMs by their level.

### field `redefinition::omm::Baked::uniform`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L95)

Triangles by how they came out: each uniform state as a special index, and those
with an OMM of their own (or one shared with another).

### field `redefinition::omm::Baked::withOmm`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L96)

(with the comment of the run above)

### field `redefinition::omm::Baked::microTriangles`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L98)

Micro-triangles of the OMMs by their state.

## struct `redefinition::omm::Settings`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L114)

How the baker is asked: the finest level (at most 8), and the most micro-triangles
it may make in all, past which the levels are lowered.

### field `redefinition::omm::Settings::maxLevel`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L117)

The two the comment above names, in its order.

### field `redefinition::omm::Settings::maxMicroTriangles`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L118)

(with the comment of the run above)

### variable `redefinition::omm::kTextureSize`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L38)

The coverage texture's side (RtContract.h, RT\_MATERIAL\_TEXTURE\_SIZE), and its alpha
channel.

### function `redefinition::omm::MicroTriangleCount(uint32_t level)`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L41)

The micro-triangles of an OMM subdivided `level` times: 4^level.

### function `redefinition::omm::MicroTriangle(uint32_t level ,uint32_t index)`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L59)

The corners from a table made once per level, levels past 8 taken as 8; `index` must
lie below the level's MicroTriangleCount.

### function `redefinition::omm::MicroTriangleAt(uint32_t level ,double u ,double v)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L63)

The index of the micro-triangle that holds the barycentrics (u, v) of a hit, for
a level: the inverse of MicroTriangle.

### variable `redefinition::omm::kFormat4State`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L102)

The 4-state format's value, as NVAPI numbers it (nvomm::kFormat4State).

### function `redefinition::omm::OmmBytes(uint32_t level)`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L105)

The bytes an OMM of `level` takes, in two bits a micro-triangle, at least one.

### variable `redefinition::omm::kOmmAlignment`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L110)

The alignment each OMM starts at in the packed data.

### function `redefinition::omm::StateOf(const Baked & baked ,size_t triangle ,uint32_t index)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L123)

The state of a micro-triangle of a triangle as the baker has it, `index` being its
place along the curve at `level` (the OMM's own level, or any for a special index).

### function `redefinition::omm::Bake(const TriangleUv * triangles ,size_t count ,const uint8_t * alpha ,const Settings & settings ,Baked & out)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L126)

alpha: kTextureSize^2 bytes, row 0 first; uvs: one TriangleUv a triangle.

### function `redefinition::omm::Coverage(const uint8_t * alpha ,double u ,double v)`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.h#L130)

The coverage the passes read at a texture coordinate: the alpha, bilinear and
wrapped as the sampler (linearWrap) takes it; 0 to 1.

