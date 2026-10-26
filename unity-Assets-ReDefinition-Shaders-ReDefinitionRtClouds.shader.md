# unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader)

## shader `Hidden/ReDefinition/RtClouds`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L10)

The main body's cloud layer for the raytracing (src/Raytracing/Ksp/RtEveClouds.cs). EVE's
volumetric layer's maps are packed into one equirectangular texture the proxy takes
(RT\_INPUT\_CLOUDS; RtCommon.hlsli, CloudTransmittanceAt). In it r is the coverage, g the
density curve's coverage at the height of EVE's cloud shadow, for the cloud type there.
The maps are read as EVE's own shaders read them (its RaymarchCloud and
ScreenSpaceCloudShadow shaders). The coverage is the alpha mask's channel where it has
one (useAlphaMask1, alphaMask1), else its alpha. The type is the mask's channel
(useAlphaMask2, alphaMask2), else its red. The curve is DensityCurve's red at (type,
height between the inner and the outer radius).

### pass `Pass 0`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L27)

The one pass: EVE's maps blitted into the packed map, a texel per pixel.

### variable `CloudCoverage`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L36)

EVE's layer's maps and alpha-mask switches, copied from its material (RtEveClouds), and the cloud
shadow's height in the layer.

### variable `CloudType`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L37)

(with the comment of the run above)

### variable `DensityCurve`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L38)

(with the comment of the run above)

### variable `useAlphaMask2`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L39)

(with the comment of the run above)

### variable `alphaMask2`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L40)

(with the comment of the run above)

### variable `_ReDefinitionCloudHeight`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L41)

(with the comment of the run above)

### function `frag(v2f_img i)`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L44)

One texel of the packed map: the coverage in r, the density curve for the texel's cloud type in g.

