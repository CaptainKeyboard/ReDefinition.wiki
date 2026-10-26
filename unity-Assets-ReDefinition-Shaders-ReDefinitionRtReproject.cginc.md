# unity/Assets/ReDefinition/Shaders/ReDefinitionRtReproject.cginc

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtReproject.cginc)

### variable `_ReDefinitionRtOn`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtReproject.cginc#L28)

1 around the raytraced camera's rendering (RtCamera's flag buffers), 0 for every other camera.

### variable `_ReDefinitionRtPrevViewProj`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtReproject.cginc#L29)

the previous frame's camera-relative world to clip

### variable `_ReDefinitionRtOffsetNear`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtReproject.cginc#L30)

xyz: this world to the previous camera-relative one, near the vessel

### variable `_ReDefinitionRtOffsetFar`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtReproject.cginc#L31)

the same for the bodies and what stands on them

### variable `_ReDefinitionRtSun`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtReproject.cginc#L32)

w: the view depth the raytraced frame kept

### variable `_ReDefinitionRtTexel`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtReproject.cginc#L33)

1 / width, 1 / height, width, height of its textures

### variable `kMaxDepthError`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtReproject.cginc#L36)

The relative view depth error above which a texel is another surface.

### function `RtCandidate(float3 worldPos ,float3 offset ,out float2 uv ,out float error)`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtReproject.cginc#L40)

The point carried over by one of the two offsets: the best-matching of the four texels around its place in
the frame before, its relative depth error, and whether it counts as seen there.

### function `RtFill(float2 uv ,float viewDepth ,out float2 found)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtReproject.cginc#L77)

The texel within 512 of uv, in eight directions, whose kept depth matches viewDepth
best, within twice kMaxDepthError.

### function `RtUv(float3 worldPos ,out float2 uv)`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtReproject.cginc#L109)

The previous frame's texture coordinate of a point, where the raytraced frame has it.

### function `RtUvFilled(float3 worldPos ,out float2 uv)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtReproject.cginc#L126)

RtUv, and where the raytraced frame did not see the point, the texel RtFill finds
beside it: for the diffuse light and the reflections, not the sun's shadow.

