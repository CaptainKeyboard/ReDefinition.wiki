# src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp)

## struct `redefinition::omm::Level`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L27)

One level's micro-triangles along the curve, and the cells of the grid by the
micro-triangle that fills them. An upright cell (a, b) holds the triangle (a, b),
(a + 1, b), (a, b + 1). An inverted one holds the triangle (a + 1, b),
(a + 1, b + 1), (a, b + 1), the cell's other half.

### field `redefinition::omm::Level::triangles`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L31)

The micro-triangles in curve order; per cell, row by row, the index of its upright
and of its inverted micro-triangle (UINT32\_MAX for none); the grid's side, 2^level.

### field `redefinition::omm::Level::upright`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L32)

(with the comment of the run above)

### field `redefinition::omm::Level::inverted`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L33)

(with the comment of the run above)

### field `redefinition::omm::Level::side`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L34)

(with the comment of the run above)

## struct `redefinition::omm::Point`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L38)

A point on the barycentric grid, in grid steps.

### field `redefinition::omm::Point::v`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L41)

Its u and v, as Corners has them.

## struct `redefinition::omm::Point2`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L169)

A point in texel space.

### field `redefinition::omm::Point2::y`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L172)

Its coordinates, in texels.

## struct `redefinition::omm::Range`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L180)

The least and greatest alpha among the texels any bilinear sample inside a
triangle reads. In texel space a sample at p reads the texels floor(p) and
floor(p) + 1 in each axis; texel i is read from [i - 1, i + 1). The triangle is
taken a little larger than it is, to cover what a ray's barycentrics, rounded in
the hardware, may place in a neighbouring micro-triangle.

### field `redefinition::omm::Range::least`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L183)

The alpha bytes, 0 to 255; an empty range until a texel is met.

### field `redefinition::omm::Range::greatest`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L184)

(with the comment of the run above)

### variable `redefinition::omm::kTableLevels`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L21)

The levels whose tables are made, 0 to 8, the finest the baker bakes.

### variable `redefinition::omm::kChildren`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L50)

The curve is defined recursively, "by traversing into the sub-triangle nearest
vertex 0, then the middle triangle with ordering flipped, then nearest vertex 1,
then nearest vertex 2 with ordering flipped" (Vulkan specification, ray traversal,
opacity micromap). A triangle's own vertices a, b, c are in the order its children
enter them. Each row is a child as the corners of the six points a, b, c and the
midpoints of ab, bc and ca (indices 0 to 5), in the order it takes them.

### function `redefinition::omm::Descend(Level & level ,Point a ,Point b ,Point c ,uint32_t depth ,uint32_t levels)`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L59)

The triangle a, b, c at `depth` split along the curve down to `levels`, its
micro-triangles appended to the level in curve order.

### function `redefinition::omm::LevelOf(uint32_t levels)`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L79)

A level's table, made on first use under a lock and kept for the process.

### function `redefinition::omm::MicroTriangle(uint32_t level ,uint32_t index)`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L113)

From the level's table (LevelOf).

### function `redefinition::omm::MicroTriangleAt(uint32_t levels ,double u ,double v)`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L118)

(documented at its other declaration)

### function `redefinition::omm::Coverage(const uint8_t * alpha ,double u ,double v)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L139)

(documented at its other declaration)

### function `redefinition::omm::StateOf(const Baked & baked ,size_t triangle ,uint32_t index)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L156)

(documented at its other declaration)

### variable `redefinition::omm::kMargin`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L188)

How much larger the triangle is taken, in texels.

### function `redefinition::omm::Meets(const Point2 & p ,double x0 ,double x1 ,double y0 ,double y1)`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L192)

Whether the triangle meets the box [x0, x1] x [y0, y1]: a separating axis among
the box's own and the triangle's edges' normals.

### function `redefinition::omm::Footprint(const uint8_t * alpha ,Point2 & corners)`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L219)

The Range of a triangle or micro-triangle, its corners in texel space: the texels whose
reach meets it, all of the texture where it spans nearly all of it.

### function `redefinition::omm::StateFrom(const Range & range)`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L273)

The state a Range calls for: transparent only where every texel is 0, opaque only
where every one is 255, otherwise unknown, leaning to the side of the range's middle.

### function `redefinition::omm::Special(State state)`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L283)

The special index of a triangle uniform in that state (nvomm::kIndexFully\*).

### function `redefinition::omm::Bake(const TriangleUv * triangles ,size_t count ,const uint8_t * alpha ,const Settings & settings ,Baked & out)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmmBake.cpp#L290)

(documented at its other declaration)

