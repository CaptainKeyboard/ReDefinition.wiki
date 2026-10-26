# src/DxgiProxy/Raytracing/Shaders/Regenerate.hlsl

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Regenerate.hlsl)

### variable `linearDepthOut`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Regenerate.hlsl#L11)

The four guides written: linear depth, motion, normals, specular albedo.

### variable `motionOut`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Regenerate.hlsl#L12)

(with the comment of the run above)

### variable `normalsOut`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Regenerate.hlsl#L13)

(with the comment of the run above)

### variable `specularAlbedoOut`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Regenerate.hlsl#L14)

(with the comment of the run above)

### variable `linearDepthBefore`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Regenerate.hlsl#L16)

The linear depth this pass wrote the frame before.

### cbuffer `Step`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Regenerate.hlsl#L19)

The dispatch's root constants (RunRegenerationLocked).

### field `Step::stepFlags`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Regenerate.hlsl#L21)

2: motion vectors in t5; 4: linearDepthBefore is the frame before's

### field `Step::stepUnused`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Regenerate.hlsl#L22)

(with the comment of the run above)

### variable `kSkyDepth`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Regenerate.hlsl#L27)

A linear depth past any far plane, where nothing was drawn: outside the bounds the
denoiser is given, so it passes the sky through.

### function `NormalToOctahedronUv(float3 n)`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Regenerate.hlsl#L30)

denoising.md, 5.3.1.

### function `PreviousUv(float4 previousClip)`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Regenerate.hlsl#L40)

The uv of a point in the frame before, from its clip position there; v from the top.

### function `SurfaceBefore(float2 previousUv ,float expectedDepth)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Regenerate.hlsl#L47)

Whether the frame before had a surface at previousUv at the depth this one expects
there, by the tolerance ReDefinition's denoiser keeps history with (Denoise.hlsl).

### function `RegenerationGuides(uint3 id SV_DispatchThreadID)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Regenerate.hlsl#L56)

Per pixel the four guides of the comment at the top; the sky past every far plane.

