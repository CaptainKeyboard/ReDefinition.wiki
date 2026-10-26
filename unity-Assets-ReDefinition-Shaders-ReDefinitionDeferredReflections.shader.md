# unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader)

### shader `ReDefinition/Internal-DeferredReflections`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L12)

Modified version of Unity built-in shader source.
This adds the diffuse ambient evaluation here

Deferred's reflections shader (Deferred 1.3.5, Copyright (c) 2024-2025 Ghassen
Lahmar, GPL 3.0), changed for ReDefinition (docs/development/raytracing.md, "Where
the raytraced light enters Unity's lighting"): for the camera that is raytraced,
the ambient light is the raytraced diffuse light and the reflection the raytraced
one, found for each point by ReDefinitionRtReproject.cginc -- the game's own frame's,
traced before its lighting; the frame before's, carried over, where the trace follows
the frame (the test players) --, in place of the reflection probe (the block marked
ReDefinition in frag). Everything else is Deferred's. Its name is kept apart: ReDefinition/Internal-DeferredReflections.

### pass `Pass 0`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L20)

Calculates reflection contribution from a single probe (rendered as cubes) or default reflection (rendered as full screen quad)

### pass `Pass 1`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L276)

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
screen-space reflections in their place; the probe's diffuse light's strength and how much of its colour
is kept; the IVA's rotation.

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

1: where the sea could be, which of the sea's tests (IsStockSea) a pixel fails, as
colour far over white (the light probe's -water-debug shots, src/Probe/LightProbe.cs):
red outside the band about the sea's level, green its normal not facing up, blue not
traced as water; none where it passes all.

### variable `_ReDefinitionRtOcean`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L73)

Its reflections from the water's own trace, whole and undenoised (RtCamera, TraceOcean).

### variable `_ReDefinitionRtDiffuse`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L74)

(with the comment of the run above)

### variable `_ReDefinitionRtSpecular`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L75)

(with the comment of the run above)

### function `IsStockSea(float3 worldPos ,float3 normal ,float4 traced ,out bool outside ,out bool facing)`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L87)

Whether a point is KSP's own sea, as the raytracing took it (its water frame holds the
reflected rays' hit distance in w where it traced water, 0 elsewhere: Raytracing.hlsl,
SpecularLight, with RtCommon.hlsli's IsStockWater on positions it rebuilds exactly),
facing up, and near the sea's level, against a hull beside the water. The level test
loose, as the position this pass rebuilds from Unity's depth is off by a share of the
distance, a height error of about that share of the camera's height over the sea in
every pixel (measured at sea, 2026-10-04: from 5 km up the sea in front failed a band
of a thousandth of the distance and only the far sea kept its reflection, at an edge):
within 2 m, a thousandth of the distance or a hundredth of the camera's height.
`outside`, `facing`: the level and normal tests, for the debug view.

### function `ReDefinitionRtSignal(float3 linearLight)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L102)

The raytraced signals are linear light (the raytracing's RtCommon.hlsli, InputColor):
in gamma space, as KSP renders, taken to the values Unity's lighting works with here.
Unity's lighting multiplies them by the albedo in gamma space, which for a product is
the same as multiplying in linear and converting the result.

### function `frag(unity_v2f_deferred i)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L114)

One probe's reflection and Deferred's diffuse ambient light at the pixel, the raytraced light in their
place where the raytraced frame has the point (or KSP's sea lit by its own reflection); alpha the
falloff at the probe's box. Nothing where Deferred has the probe off for the camera.

### variable `_CameraReflectionsTexture`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L295)

Unity's reflection buffer, which the first pass filled probe by probe.

### struct `v2f`

[line 298](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L298)

What the vertex function hands the fragment function.

### field `v2f::uv`

[line 299](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L299)

the screen position the reflections are read at

### field `v2f::pos`

[line 300](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L300)

the quad's clip position

### function `vert(float4 vertex POSITION)`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L304)

A full-screen quad, its screen position as the uv.

### function `frag(v2f i)`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionDeferredReflections.shader#L314)

The gathered reflections as the lighting buffer adds them: as they are in HDR, decoded from the
logarithmic LDR buffer (exp2 of minus the value) otherwise.

