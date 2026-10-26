# unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader)

## shader `ReDefinition/Internal-DeferredReflections`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L12)

Modified version of Unity built-in shader source.
This adds the diffuse ambient evaluation here.

This is Deferred's reflections shader (Deferred 1.3.5, Copyright (c) 2024-2025 Ghassen
Lahmar, GPL 3.0), changed for ReDefinition (docs/development/flow-raytracing.md, "Where
the raytraced light enters Unity's lighting"). For the camera that is raytraced,
the ambient light is the raytraced diffuse light and the reflection the raytraced
one, in place of the reflection probe (the block marked ReDefinition in frag).
ReDefinitionRtReproject.cginc finds them for each point: the game's own frame's,
traced before its lighting, or the frame before's, carried over, where the trace follows
the frame (the test players). Everything else is Deferred's. Its name is kept apart: ReDefinition/Internal-DeferredReflections.

## struct `v2f`

[line 299](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L299)

What the vertex function hands the fragment function.

### pass `Pass 0`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L20)

Calculates reflection contribution from a single probe (rendered as cubes) or default reflection (rendered as full screen quad)

### pass `Pass 1`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L277)

Adds reflection buffer to the lighting buffer

### variable `_CameraGBufferTexture0`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L37)

Unity's G-buffer: diffuse colour and occlusion, specular colour and smoothness, normal.

### variable `_CameraGBufferTexture1`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L38)

(with the comment of the run above)

### variable `_CameraGBufferTexture2`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L39)

(with the comment of the run above)

### variable `useReflectionProbeOnCurrentCamera`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L44)

Deferred's switches for the camera being drawn: the probe's light at all, the probe's reflections, its
screen-space reflections in their place. Then the probe's diffuse light's strength and how much of its colour
is kept, and the IVA's rotation.

### variable `disableProbeReflectionsOnCurrentCamera`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L45)

(with the comment of the run above)

### variable `useSSROnCurrentCamera`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L46)

(with the comment of the run above)

### variable `deferredAmbientTint`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L47)

(with the comment of the run above)

### variable `internalSpaceToWorld`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L48)

Transform from internal space to world if on IVA camera, identity matrix otherwise

### function `distanceFromAABB(half3 p ,half3 aabbMin ,half3 aabbMax)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L51)

How far a point lies outside a box along each axis, 0 inside it.

### variable `legacyAmbientColor`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L57)

KSP's ambient light without Deferred, the floor the probe's diffuse light is mixed up from.

### variable `_ReDefinitionRtLight`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L62)

x: diffuse light, y: reflections, z: the share of KSP's night light kept

### variable `_ReDefinitionWaterSphere`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L66)

KSP's own sea, where the raytracing takes it as water (RtCamera, StockWater): the main
body's centre in Unity's world and its radius, the sea level; w 0 for none
(IsStockSea).

### variable `_ReDefinitionWaterDebug`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L71)

Value 1 shows where the sea could be, which of the sea's tests (IsStockSea) a pixel fails, as
colour far over white (the light probe's -water-debug shots, src/Probe/LightProbe.cs).
Red is outside the band about the sea's level, green its normal not facing up, blue not
traced as water. A pixel that passes all shows none.

### variable `_ReDefinitionRtOcean`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L75)

Its reflections from the water's own trace, whole and undenoised (RtCamera, TraceOcean). The water
frame holds the reflected rays' hit distance in w where it traced water, 0 elsewhere (Raytracing.hlsl,
SpecularLight, with RtCommon.hlsli's IsStockWater on positions it rebuilds exactly).

### variable `_ReDefinitionRtDiffuse`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L76)

(with the comment of the run above)

### variable `_ReDefinitionRtSpecular`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L77)

(with the comment of the run above)

### function `IsStockSea(float3 worldPos ,float3 normal ,float4 traced ,out bool outside ,out bool facing)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L86)

Whether a point is KSP's own sea, as the raytracing took it (traced, the water frame, holds
the hit distance in w), facing up, and near the sea's level, against a hull beside the
water. The level test is loose, as the position this pass rebuilds from Unity's depth is
off by a share of the distance. That is a height error of about that share of the camera's
height over the sea in every pixel. The band is within 2 m, a thousandth of the distance or
a hundredth of the camera's height. `outside`, `facing`: the level and normal tests, for
the debug view.

### function `ReDefinitionRtSignal(float3 linearLight)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L103)

The raytraced signals are linear light (the raytracing's RtCommon.hlsli, InputColor):
in gamma space, as KSP renders, taken to the values Unity's lighting works with here.
Unity's lighting multiplies them by the albedo in gamma space, which for a product is
the same as multiplying in linear and converting the result.

### function `frag(unity_v2f_deferred i)`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L115)

One probe's reflection and Deferred's diffuse ambient light at the pixel, with alpha the falloff at the
probe's box. The raytraced light stands in their place where the raytraced frame has the point (or
KSP's sea lit by its own reflection). Nothing where Deferred has the probe off for the camera.

### variable `_CameraReflectionsTexture`

[line 296](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L296)

Unity's reflection buffer, which the first pass filled probe by probe.

### field `v2f::uv`

[line 300](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L300)

the screen position the reflections are read at

### field `v2f::pos`

[line 301](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L301)

the quad's clip position

### function `vert(float4 vertex POSITION)`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L305)

A full-screen quad, its screen position as the uv.

### function `frag(v2f i)`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L315)

The gathered reflections as the lighting buffer adds them: as they are in HDR, decoded from the
logarithmic LDR buffer (exp2 of minus the value) otherwise.

