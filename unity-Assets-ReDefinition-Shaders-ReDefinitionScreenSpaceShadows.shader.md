# unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader)

## shader `Hidden/ReDefinition/ScreenSpaceShadows`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L12)

Collects cascaded shadows into screen space buffer

## struct `appdata`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L47)

The full-screen quad's vertex as Unity draws it for the shadow collection, with each corner's ray.

## struct `v2f`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L61)

What the vertex function hands the fragment functions.

### pass `Pass 0`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L391)

Hard shadows, the position from the view-space ray.

### pass `Pass 1`

[line 416](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L416)

Hard shadows, the position from the inverse projection.

### pass `Pass 2`

[line 440](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L440)

Soft PCF shadows, the position from the view-space ray.

### pass `Pass 3`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L466)

Soft PCF shadows, the position from the inverse projection.

### variable `_ShadowMapTexture`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L22)

The sun's cascaded shadow map and its texel size, declared before UnityShadowLibrary.cginc so that its PCF
filters, which read both, are compiled.

### variable `_ShadowMapTexture_TexelSize`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L23)

(with the comment of the run above)

### macro `SHADOWMAPSAMPLER_AND_TEXELSIZE_DEFINED`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L24)

UnityShadowLibrary.cginc compiles its PCF filters only with it

### variable `_ODSWorldTexture`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L25)

the world positions of a stereo cubemap render

### macro `UNITY_USE_CASCADE_BLENDING`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L42)

Blend between shadow cascades to hide the transition seams?

### macro `UNITY_CASCADE_BLEND_DISTANCE`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L43)

(with the comment of the run above)

### field `appdata::vertex`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L49)

The quad's position and uv as Unity draws it.

### field `appdata::texcoord`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L50)

(with the comment of the run above)

### field `appdata::ray0`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L52)

the left eye's view-space ray

### field `appdata::ray1`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L53)

the right eye's view-space ray

### field `appdata::ray`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L55)

the view-space ray to the far plane

### field `v2f::pos`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L63)

the quad's clip position

### field `v2f::uv`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L66)

xy uv / zw screenpos

### field `v2f::ray`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L68)

View space ray, for perspective case

### field `v2f::orthoPosNear`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L70)

Orthographic view space positions (need xy as well for oblique matrices)

### field `v2f::orthoPosFar`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L71)

(with the comment of the run above)

### function `vert(appdata v)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L78)

The full-screen quad: its uv and screen position, its view-space ray, and the orthographic near and far
positions for the fragment function.

### variable `_CameraDepthTexture`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L124)

------------------------------------------------------------------
Helpers
------------------------------------------------------------------
The camera's depth, from which each pixel's position is rebuilt.

### variable `unity_ShadowCascadeScales`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L126)

sizes of cascade projections, relative to first one

### macro `GET_CASCADE_WEIGHTS`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L133)

The cascade a world position falls in, chosen by the split spheres.

### macro `GET_CASCADE_WEIGHTS(#2)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L136)

The cascade a world position falls in, chosen by its view depth z.

### macro `GET_SHADOW_COORDINATES`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L141)

A single cascade: the shadow map coordinates of a world position.

### macro `GET_SHADOW_COORDINATES(#2)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L144)

The shadow map coordinates of a world position in the cascade the weights pick.

### function `getCascadeWeights(float3 wpos ,float z)`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L151)

Gets the cascade weights based on the world position of the fragment.
Returns a float4 with only one component set that corresponds to the appropriate cascade.

### function `getCascadeWeights_splitSpheres(float3 wpos)`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L163)

Gets the cascade weights based on the world position of the fragment and the poisitions of the split spheres for each cascade.
Returns a float4 with only one component set that corresponds to the appropriate cascade.

### function `getShadowCoord(float4 wpos ,fixed4 cascadeWeights)`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L179)

Returns the shadowmap coordinates for the given fragment based on the world position and z-depth.
These coordinates belong to the shadowmap atlas that contains the maps for all cascades.

### function `getShadowCoord_SingleCascade(float4 wpos)`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L196)

Same as the getShadowCoord; but optimized for single cascade

### function `computeCameraSpacePosFromDepthAndInvProjMat(v2f i)`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L204)

Get camera space coord from depth and inv projection matrices

### function `computeCameraSpacePosFromDepthAndVSInfo(v2f i)`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L229)

Get the camera space position of the pixel from its depth and the vertex shader's
interpolated ray and orthographic near and far positions, for perspective and
orthographic cameras

### function `computeCameraSpacePosFromDepth(v2f i)`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L248)

The camera-space position of the pixel, defined in each pass for its subshader's way of finding it.

### variable `_ReDefinitionRtSunMask`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L258)

1 around the sun's own shadow mask, 0 for every other directional light's.

### function `RtShadow(float3 worldPos ,out fixed visibility)`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L262)

The raytraced sun visibility at a point, where the raytraced camera draws the sun's mask and the raytraced
frame saw the point; false where the shadow maps are to be read.

### function `frag_hard(v2f i)`

[line 278](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L278)

Hard shadow: one tap of the shadow map, or the raytraced sun visibility

### function `frag_pcfSoft(v2f i)`

[line 310](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L310)

Soft Shadow (SM 3.0)

### function `computeCameraSpacePosFromDepth(v2f i#2)`

[line 400](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L400)

The camera-space position from the view-space ray the vertex function interpolates.

### function `computeCameraSpacePosFromDepth(v2f i#3)`

[line 425](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L425)

The camera-space position from the inverse projection, per pixel.

### function `computeCameraSpacePosFromDepth(v2f i#4)`

[line 450](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L450)

The camera-space position from the view-space ray the vertex function interpolates.

### function `computeCameraSpacePosFromDepth(v2f i#5)`

[line 476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionScreenSpaceShadows.shader#L476)

The camera-space position from the inverse projection, per pixel.

