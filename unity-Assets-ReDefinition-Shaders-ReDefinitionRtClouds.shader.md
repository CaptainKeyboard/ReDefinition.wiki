# unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader)

### shader `Hidden/ReDefinition/RtClouds`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L9)

The main body's cloud layer for the raytracing (src/Raytracing/Ksp/RtEveClouds.cs): EVE's
volumetric layer's maps packed into one equirectangular texture the proxy takes
(RT\_INPUT\_CLOUDS; RtCommon.hlsli, CloudTransmittanceAt): r the coverage, g the density
curve's coverage at the height of EVE's cloud shadow, for the cloud type there. As EVE's
own shaders read them (its RaymarchCloud and ScreenSpaceCloudShadow shaders): the
coverage the alpha mask's channel where it has one (useAlphaMask1, alphaMask1), else its
alpha; the type the mask's channel (useAlphaMask2, alphaMask2), else its red; the curve
DensityCurve's red at (type, height between the inner and the outer radius).

### pass `Pass 0`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L26)

The one pass: EVE's maps blitted into the packed map, a texel per pixel.

### variable `CloudCoverage`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L35)

EVE's layer's maps and alpha-mask switches, copied from its material (RtEveClouds), and the cloud
shadow's height in the layer.

### variable `CloudType`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L36)

(with the comment of the run above)

### variable `DensityCurve`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L37)

(with the comment of the run above)

### variable `useAlphaMask2`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L38)

(with the comment of the run above)

### variable `alphaMask2`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L39)

(with the comment of the run above)

### variable `_ReDefinitionCloudHeight`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L40)

(with the comment of the run above)

### function `frag(v2f_img i)`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtClouds.shader#L43)

One texel of the packed map: the coverage in r, the density curve for the texel's cloud type in g.

