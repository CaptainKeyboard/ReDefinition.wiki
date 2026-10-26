# src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl)

### function `SunVisibility(uint3 id SV_DispatchThreadID)`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl#L9)

u0: how much of the sun a pixel sees, 0 to 1, in x; the pixel's view depth (clip w)
in w, by which the next frame's lighting finds the pixel again.
One ray a frame into the sun's disc: the denoiser averages them into a soft edge.

### function `PrimaryCheck(uint3 id SV_DispatchThreadID)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl#L73)

u7: the camera's ray through the pixel's centre against the scene, in x its hit
distance (0 for none), in y the distance the depth gives, in z the instance hit
plus one. It checks that the scene the rays see is the one Unity drew.

### function `Surface(uint2 pixel ,out float3 position ,out float3 normal)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl#L103)

The G-buffer's surface at a pixel, or false where nothing was drawn.

### function `AmbientOcclusion(uint3 id SV_DispatchThreadID)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl#L117)

u3: in x, whether a cosine-weighted ray from the pixel's surface reaches
AO\_DISTANCE: averaged, the share of the sky the point sees.

### function `DiffuseLightAt(uint3 id ,bool cached)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl#L140)

u1: the diffuse light arriving at the pixel's surface, as a radiance in Unity's
units: the pixel's albedo times it is its diffuse ambient light. The sun on the
pixel itself is left out, as Unity's lighting adds it. The first hit's distance in w.
`cached`: with the radiance cache (RadianceCache.hlsli), as DiffuseLightCached, a
pipeline of its own, so that the pass without it carries none of its code.

### function `DiffuseLight(uint3 id SV_DispatchThreadID)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl#L187)

The diffuse light's pass (RT\_DiffuseLight) without the radiance cache.

### function `DiffuseLightCached(uint3 id SV_DispatchThreadID)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl#L194)

The diffuse light's pass with the radiance cache (RT\_DiffuseLightCached, CachedPipelineLocked).

### function `SpecularLightAt(uint3 id ,bool cached)`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl#L207)

u2: the light the pixel's surface reflects towards the camera from its specular
lobe, averaged over the lobe as a filtered reflection probe gives it; Unity's
lighting multiplies it by the Fresnel term. The sun's disc is left out, as Unity's
lighting draws its highlight. The reflected ray's hit distance in w. In the water's
frame (kRtFrameWater) on KSP's own sea (STOCK\_WATER) it holds the sea alone, as the
comment at stockWater says.
`cached`: with the radiance cache, as SpecularLightCached (DiffuseLightAt).

### function `SpecularLight(uint3 id SV_DispatchThreadID)`

[line 317](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl#L317)

The reflections' pass (RT\_SpecularLight) without the radiance cache.

### function `SpecularLightCached(uint3 id SV_DispatchThreadID)`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl#L324)

The reflections' pass with the radiance cache (RT\_SpecularLightCached, CachedPipelineLocked).

### function `UnityDirectTerms(SurfaceData surface ,float3 towards ,float3 viewDirection ,out float3 highlight)`

[line 336](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl#L336)

Unity's direct light from the sun on a surface, as its shader draws it, per unit of the
light's colour after its shadow: the diffuse term returned, without the albedo, and the
highlight. The standard shader (UnityStandardBRDF.cginc, BRDF1\_Unity\_PBS, GGX): Disney's
diffuse term times N.L, and V D pi -- its square root in gamma space -- times N.L and
Schlick's Fresnel term. Unity's legacy Blinn-Phong (Lighting.cginc,
UnityBlinnPhongLight): N.L, and (N.H)^exponent times the specular colour and gloss.

### variable `finishedDiffuse`

[line 373](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl#L373)

The signals as the denoiser left them, for ForwardLight (Raytracing.cpp binds them).

### variable `finishedSpecular`

[line 374](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl#L374)

(with the comment of the run above)

### function `ForwardLight(uint3 id SV_DispatchThreadID)`

[line 382](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/Raytracing.hlsl#L382)

u4, for rendering without a G-buffer of Unity's own lighting pass to put the raytraced
light in: the light to add to the frame Unity drew, from the signals as the denoiser
left them. A signal not traced reads as none. With a G-buffer (Unity's deferred path
without Deferred's reflections pass) it is the diffuse light less KSP's flat ambient
light, which Unity's shading added already, times the G-buffer's albedo, and the
reflections. Without one (forward), the comment in the branch below says how.

