# src/DxgiProxy/RaytracingShaders/Raytracing.hlsl

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/Raytracing.hlsl)

### function `SunVisibility(uint3 id SV_DispatchThreadID)`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/Raytracing.hlsl#L9)

u0: how much of the sun a pixel sees, 0 to 1, in x; the pixel's view depth (clip w)
in w, by which the next frame's lighting finds the pixel again.
One ray a frame into the sun's disc: the denoiser averages them into a soft edge.

### function `PrimaryCheck(uint3 id SV_DispatchThreadID)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/Raytracing.hlsl#L73)

u7: the camera's ray through the pixel's centre against the scene, in x its hit
distance (0 for none), in y the distance the depth gives, in z the instance hit
plus one. It checks that the scene the rays see is the one Unity drew.

### function `Surface(uint2 pixel ,out float3 position ,out float3 normal)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/Raytracing.hlsl#L103)

The G-buffer's surface at a pixel, or false where nothing was drawn.

### function `AmbientOcclusion(uint3 id SV_DispatchThreadID)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/Raytracing.hlsl#L117)

u3: in x, whether a cosine-weighted ray from the pixel's surface reaches
AO\_DISTANCE: averaged, the share of the sky the point sees.

### function `DiffuseLightAt(uint3 id ,bool cached)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/Raytracing.hlsl#L140)

u1: the diffuse light arriving at the pixel's surface, as a radiance in Unity's
units: the pixel's albedo times it is its diffuse ambient light. The sun on the
pixel itself is left out, as Unity's lighting adds it. The first hit's distance in w.
`cached`: with the radiance cache (RadianceCache.hlsli), as DiffuseLightCached, a
pipeline of its own, so that the pass without it carries none of its code.

### function `DiffuseLight(uint3 id SV_DispatchThreadID)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/Raytracing.hlsl#L187)

The diffuse light's pass (RT\_DiffuseLight) without the radiance cache.

### function `DiffuseLightCached(uint3 id SV_DispatchThreadID)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/Raytracing.hlsl#L194)

The diffuse light's pass with the radiance cache (RT\_DiffuseLightCached, CachedPipelineLocked).

### function `SpecularLightAt(uint3 id ,bool cached)`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/Raytracing.hlsl#L210)

u2: the light the pixel's surface reflects towards the camera from its specular
lobe, averaged over the lobe as a filtered reflection probe gives it; Unity's
lighting multiplies it by the Fresnel term. The sun's disc is left out, as Unity's
lighting draws its highlight. The reflected ray's hit distance in w. In the water's
frame (kRtFrameWater) on KSP's own sea (STOCK\_WATER) only the sea (IsStockWater), its
waves and their roughness (StockWaves), whose highlight ReDefinition turns off:
what the rays meet and the sky, and the sun's and the moons' discs as on Scatterer's
ocean (BodiesMirroredAt), undenoised, as the glints are; the reflections' shader takes
it there with water's Fresnel term (ReDefinitionDeferredReflections.shader).
`cached`: with the radiance cache, as SpecularLightCached (DiffuseLightAt).

### function `SpecularLight(uint3 id SV_DispatchThreadID)`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/Raytracing.hlsl#L314)

The reflections' pass (RT\_SpecularLight) without the radiance cache.

### function `SpecularLightCached(uint3 id SV_DispatchThreadID)`

[line 321](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/Raytracing.hlsl#L321)

The reflections' pass with the radiance cache (RT\_SpecularLightCached, CachedPipelineLocked).

### function `UnityDirectTerms(SurfaceData surface ,float3 towards ,float3 viewDirection ,out float3 highlight)`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/Raytracing.hlsl#L333)

Unity's direct light from the sun on a surface, as its shader draws it, per unit of the
light's colour after its shadow: the diffuse term returned, without the albedo, and the
highlight. The standard shader (UnityStandardBRDF.cginc, BRDF1\_Unity\_PBS, GGX): Disney's
diffuse term times N.L, and V D pi -- its square root in gamma space -- times N.L and
Schlick's Fresnel term. Unity's legacy Blinn-Phong (Lighting.cginc,
UnityBlinnPhongLight): N.L, and (N.H)^exponent times the specular colour and gloss.

### variable `finishedDiffuse`

[line 370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/Raytracing.hlsl#L370)

The signals as the denoiser left them, for ForwardLight (Raytracing.cpp binds them).

### variable `finishedSpecular`

[line 371](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/Raytracing.hlsl#L371)

(with the comment of the run above)

### function `ForwardLight(uint3 id SV_DispatchThreadID)`

[line 389](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/Raytracing.hlsl#L389)

u4, for rendering without a G-buffer of Unity's own lighting pass to put the raytraced
light in: the light to add to the frame Unity drew, from the signals as the denoiser
left them; a signal not traced reads as none. With a G-buffer (Unity's deferred path
without Deferred's reflections pass): the diffuse light less KSP's flat ambient light,
which Unity's shading added already, times the G-buffer's albedo, and the reflections.
Without one (forward), the surface's colour is taken from the frame Unity drew, not
guessed from its material: u7 holds per channel k = (diffuse - ambient) / (sun + ambient),
the light Unity shaded with (the sun as the screen-space shadows let it through, our own
sun visibility, faded out towards the shadow distance as Unity fades it, and the ambient
light), and in w the largest channel of sun + ambient;
the frame's colour c becomes c + min(c, w) k (ReDefinitionRtForwardLight.shader), its
colour as Unity shaded it, capped where other lights brightened it. Unity's sun term is
its shader's own: N.L, or Disney's diffuse term for its standard shader, and the sun's
highlight the material's shader draws (UnityDirectTerms), which u4 takes back out of
the relit colour, so that it stays as drawn; u4 holds it with the reflections. Unity's
standard Fresnel term (FresnelLerp, with its surface reduction) weighs the reflections.

