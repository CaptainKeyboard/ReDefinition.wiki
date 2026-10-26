# src/DxgiProxy/Raytracing/Shaders/Reconstruct.hlsl

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Reconstruct.hlsl)

### variable `specularLight`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Reconstruct.hlsl#L10)

ReconstructGuides' reflections, the hit distance in w; the four guides written.

### variable `diffuseAlbedo`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Reconstruct.hlsl#L11)

(with the comment of the run above)

### variable `specularAlbedo`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Reconstruct.hlsl#L12)

(with the comment of the run above)

### variable `normalRoughness`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Reconstruct.hlsl#L13)

(with the comment of the run above)

### variable `hitDistance`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Reconstruct.hlsl#L14)

(with the comment of the run above)

### function `WriteSky(uint2 pixel)`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Reconstruct.hlsl#L18)

The sky as NVIDIA's guide gives it (DLSS-RR Integration Guide 3.4.1-3.4.4, 3.4.9):
albedo 0.5, specular albedo, normal and roughness 0, hit distance FP16\_MAX.

### function `WriteGuides(uint2 pixel ,float3 position ,float3 albedo ,float3 specular ,float smoothness ,float3 normal ,float hit)`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Reconstruct.hlsl#L28)

A surface's guides at the pixel: its albedo, its specular albedo integrated over the view
(EnvBRDFApprox2), its normal with the roughness, the reflections' hit distance.

### function `ReconstructGuides(uint3 id SV_DispatchThreadID)`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Reconstruct.hlsl#L43)

For Ray Reconstruction's own frame (RaytracingReconstruct.cpp): the guides from Unity's
G-buffer and the depth.

### function `FrameGuides(uint3 id SV_DispatchThreadID)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Reconstruct.hlsl#L61)

Within the raytraced frame, after its passes: the reflections' output in u2.

