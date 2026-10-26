# src/DxgiProxy/RaytracingShaders/RtCommon.hlsli

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli)

### macro `RT_AT_`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L14)

A field of cbuffer Frame in the register the contract gives it (RtContract.h, RT\_CB\_\*),
in a component of it.

### macro `RT_AT`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L15)

(with the comment of the run above)

### macro `RT_AT_Z_`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L16)

(with the comment of the run above)

### macro `RT_AT_Z`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L17)

(with the comment of the run above)

### macro `RT_AT_W_`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L18)

(with the comment of the run above)

### macro `RT_AT_W`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L19)

(with the comment of the run above)

### cbuffer `Frame`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L23)

The frame's constants (Raytracing.h, RtFrameConstants, written by WriteConstantsLocked),
each field in the register the contract gives it.

### field `Frame::clipToWorld`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L27)

The camera's matrices, rows first: clip to camera-relative world, back, and the frame
before's world to clip; then the sun, the sky, the parameters (AO\_DISTANCE and on).

### field `Frame::worldToClip`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L28)

(with the comment of the run above)

### field `Frame::prevWorldToClip`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L29)

(with the comment of the run above)

### field `Frame::sunDirection`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L30)

towards the sun; w: angular radius

### field `Frame::sunColor`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L31)

(with the comment of the run above)

### field `Frame::skyColor`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L32)

(with the comment of the run above)

### field `Frame::params0`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L33)

(with the comment of the run above)

### field `Frame::params1`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L34)

(with the comment of the run above)

### field `Frame::bodySphere`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L36)

The main body: centre relative to the camera, radius; w 0 for none.

### field `Frame::ambientUp`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L38)

Unity's ambient light facing up, linear, w 1 in gamma space; facing sideways; down.

### field `Frame::ambientSide`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L39)

(with the comment of the run above)

### field `Frame::ambientDown`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L40)

(with the comment of the run above)

### field `Frame::frameSize`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L41)

(with the comment of the run above)

### field `Frame::frameIndex`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L42)

(with the comment of the run above)

### field `Frame::frameFlags`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L43)

(with the comment of the run above)

### field `Frame::lightDirection0`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L47)

Bodies lit by the sun as lights (RtReflectors): towards each with its angular
radius in w, and its radiance, linear, with in w how far its shadow ray goes, to the
body's surface.

### field `Frame::lightColor0`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L48)

(with the comment of the run above)

### field `Frame::lightDirection1`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L49)

(with the comment of the run above)

### field `Frame::lightColor1`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L50)

(with the comment of the run above)

### field `Frame::lightParams`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L54)

x: how many lights; y: 1 where Unity's colours are gamma-space values; z: how
strongly water mirrors the sun's disc, 1 as it is; w: 1 where the main body's sea is
KSP's own (no Scatterer), found by its level.

### field `Frame::nightLight`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L56)

rgb: the least diffuse light of the forward light, as Unity's colours are.

### field `Frame::planetAlbedo`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L59)

rgb: the main body's albedo, linear; w: the time in seconds, for the waves of KSP's
own sea (StockWaves).

### field `Frame::lightSurface0`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L61)

rgb: the light's body lit by the star, linear: albedo times the star's colour.

### field `Frame::lightSurface1`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L62)

(with the comment of the run above)

### field `Frame::seaOrigin`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L65)

The sea's frame, fixed to the main body (RtCamera.Sea, SeaFrameAnchor in the game): a
point on the sea relative to the camera, and its east and north; all 0 for none.

### field `Frame::seaEast`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L66)

(with the comment of the run above)

### field `Frame::seaNorth`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L67)

(with the comment of the run above)

### field `Frame::cloudRow0`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L70)

The main body's cloud layer (Raytracing.h, RtFramePacket.clouds): the map's rows,
the radii, the strengths and fades, the colour.

### field `Frame::cloudRow1`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L71)

(with the comment of the run above)

### field `Frame::cloudRow2`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L72)

(with the comment of the run above)

### field `Frame::cloudRadii`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L73)

(with the comment of the run above)

### field `Frame::cloudFades`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L74)

(with the comment of the run above)

### field `Frame::cloudColor`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L75)

(with the comment of the run above)

### field `Frame::prevWorldToClipFar`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L78)

prevWorldToClip for what the bodies carry, which Krakensbane's origin shifts move
by more than the camera (Raytracing.h, RtFramePacket.prevWorldToClipFar).

### field `Frame::shadowFadeCentre`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L83)

How Unity fades the sun's shadow out towards its shadow distance (Raytracing.h,
RtFramePacket.shadowFade): the fade's centre relative to the camera and its type,
its scale and bias; in z how far Parallax draws its grass about the camera, in w the light a
meadow keeps from its ground (MeadowShade).

### field `Frame::shadowFadeScale`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L84)

(with the comment of the run above)

### field `Frame::meadowVessel`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L87)

The point Parallax draws its grass about the vessel from, relative to the camera, and in w how far
(MeadowShade).

### field `Frame::cacheTile`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L93)

The radiance cache (RadianceCache.hlsli; Raytracing.h, RtFrameConstants): its
anchor's tile and the frame it counts, the anchor within the tile and the cells'
angle; the least cell, the most samples, the samples it takes to be read, the chance a
path traces on all the same; its buckets, their slots, the frames an unused cell
lives, the debug view.

### field `Frame::cacheOffset`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L94)

(with the comment of the run above)

### field `Frame::cacheParams`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L95)

(with the comment of the run above)

### field `Frame::cacheSizes`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L96)

(with the comment of the run above)

### struct `InstanceData`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L101)

Per instance of the scene, by its InstanceID (Raytracing.h, InstanceData; GpuInstances.hlsl
writes the GPU's).

### field `InstanceData::meshSlot`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L106)

The mesh's descriptor slot into meshIndices and meshAttributes, the material's index in
materialData, the instance's flags (RT\_INSTANCE\_\*), padding; then the normals' matrix,
the inverse transpose of the transform's 3x3, in three padded rows.

### field `InstanceData::material`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L107)

(with the comment of the run above)

### field `InstanceData::flags`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L108)

(with the comment of the run above)

### field `InstanceData::pad`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L109)

(with the comment of the run above)

### field `InstanceData::normalRow0`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L110)

(with the comment of the run above)

### field `InstanceData::normalRow1`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L111)

(with the comment of the run above)

### field `InstanceData::normalRow2`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L112)

(with the comment of the run above)

### struct `MaterialData`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L116)

A material as the proxy writes it (Raytracing.h, MaterialData), by its index.

### field `MaterialData::albedo`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L120)

Linear albedo with the cut-out's alpha threshold in w, specular colour, smoothness,
emitted radiance, and the layer of materialTextures (-1 for none).

### field `MaterialData::specular`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L121)

(with the comment of the run above)

### field `MaterialData::smoothness`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L122)

(with the comment of the run above)

### field `MaterialData::emission`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L123)

(with the comment of the run above)

### field `MaterialData::texture`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L124)

(with the comment of the run above)

### field `MaterialData::vertexColour`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L128)

x: where &gt; 0, the albedo is in Unity's colour space and the vertex colour times x
is added to it; y: how its shine is meant (RT\_SURFACE\_\*); z: the gloss divisor;
w: the mean gloss (Raytracing.h, RtMaterialDesc).

### field `MaterialData::look`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L130)

x: what of the frame's colour the forward light keeps as diffuse (RtMaterialDesc).

### field `MaterialData::highlight`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L134)

The sun's highlight the material's shader draws (RtMaterialDesc): its specular
colour in Unity's colour space; w above 0 a legacy Blinn-Phong exponent, otherwise
minus the standard shader's smoothness. All 0 for none.

### struct `VertexAttributes`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L138)

A vertex's attributes as SetMesh lays them out, six floats (Raytracing.h, PendingMesh).

### field `VertexAttributes::normal`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L141)

The mesh's normal and texture coordinates, and its colour.

### field `VertexAttributes::uv`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L142)

(with the comment of the run above)

### field `VertexAttributes::color`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L143)

RGBA, a byte each, R lowest

### function `UnpackColor(uint c)`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L147)

A vertex colour's rgb from 0 to 1; alpha is left out.

### variable `scene`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L154)

The scene's top-level structure, then the frame's inputs (Raytracing.h, kRtInput\*): the depth
as Direct3D's clip-space z, reversed; Unity's G-buffer; the motion vectors.

### variable `depthTexture`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L155)

(with the comment of the run above)

### variable `gbuffer0`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L156)

(with the comment of the run above)

### variable `gbuffer1`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L157)

(with the comment of the run above)

### variable `gbuffer2`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L158)

(with the comment of the run above)

### variable `motionTexture`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L159)

(with the comment of the run above)

### variable `environmentTexture`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L162)

The sky's radiance by direction, as a latitude-longitude image: x the angle around
the vertical, y from straight up (0) to straight down (1).

### variable `cloudTexture`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L165)

RT\_INPUT\_CLOUDS: the cloud layer's map, r coverage, g the density curve at the shadow's
height, equirectangular (x around the map's y axis from +z, y from its +y down).

### variable `materialTextures`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L166)

(with the comment of the run above)

### variable `instanceData`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L167)

(with the comment of the run above)

### variable `materialData`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L168)

(with the comment of the run above)

### variable `meshIndices`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L169)

(with the comment of the run above)

### variable `meshAttributes`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L170)

(with the comment of the run above)

### variable `output0`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L172)

(with the comment of the run above)

### variable `output1`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L173)

(with the comment of the run above)

### variable `output2`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L174)

(with the comment of the run above)

### variable `output3`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L175)

(with the comment of the run above)

### variable `output4`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L176)

(with the comment of the run above)

### variable `output5`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L177)

(with the comment of the run above)

### variable `output6`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L178)

(with the comment of the run above)

### variable `output7`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L179)

(with the comment of the run above)

### variable `pointClamp`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L181)

(with the comment of the run above)

### variable `linearClamp`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L182)

(with the comment of the run above)

### variable `linearWrap`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L183)

(with the comment of the run above)

### macro `AO_DISTANCE`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L186)

The frame's parameters (RtFramePacket.params).

### macro `BOUNCES`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L187)

(with the comment of the run above)

### macro `DIFFUSE_DISTANCE`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L188)

(with the comment of the run above)

### macro `SPECULAR_DISTANCE`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L189)

(with the comment of the run above)

### macro `SAMPLE_CLAMP`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L190)

(with the comment of the run above)

### macro `HAS_ENVIRONMENT`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L191)

(with the comment of the run above)

### macro `MATERIAL_TEXTURES`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L192)

(with the comment of the run above)

### macro `HAS_GBUFFER`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L193)

(with the comment of the run above)

### macro `EXTRA_FRAME`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L194)

(with the comment of the run above)

### macro `WATER_SURFACE`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L195)

(with the comment of the run above)

### macro `WATER_NORMALS`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L196)

(with the comment of the run above)

### macro `LEGACY_SMOOTHNESS`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L197)

(with the comment of the run above)

### macro `SURFACE_INTENT`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L198)

(with the comment of the run above)

### macro `LIGHT_COUNT`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L199)

(with the comment of the run above)

### macro `GAMMA_INPUTS`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L200)

(with the comment of the run above)

### macro `SUN_MIRROR`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L201)

(with the comment of the run above)

### variable `kFp16Max`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L207)

The hit distances the signals carry in w: a miss as a half float's largest value; a
reflected ray that met a moon's disc (kDiscHit); in the water's frame a ray that met
the scene at most kWaterHitLimit, one that met nothing kWaterSky (ReDefinitionRtCapture
.shader, fragOceanCompose, reads both).

### variable `kDiscHit`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L208)

(with the comment of the run above)

### variable `kWaterHitLimit`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L209)

(with the comment of the run above)

### variable `kWaterSky`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L210)

(with the comment of the run above)

### macro `STOCK_WATER`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L212)

Whether the main body's sea is KSP's own, found by its level (lightParams.w).

### function `InputColor(float3 c)`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L220)

The light transport is linear: sums and averages of light -- a hemisphere of sky and
ground, samples -- hold only there. Where Unity shades in gamma space, as KSP does,
the colours it hands over are gamma-space values, taken to linear here with the
curve Unity converts by (GammaToLinearSpace, UnityCG.cginc); the materials' colours
and small textures come linear from the mod (RtScene). The signals stay linear
through the denoiser and are taken back where Unity's lighting reads them.

### function `OutputColor(float3 c)`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L229)

Unity's LinearToGammaSpace (UnityCG.cginc), for a signal read in gamma space.

### variable `kPi`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L238)

Pi, to the float's precision, for the samplers and the shading terms.

### function `ClipToWorld(float2 ndc ,float depth)`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L241)

The camera-relative position a clip-space point stands for.

### function `PixelToNdc(uint2 pixel)`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L248)

A pixel's centre in clip space: x to the right, y up, the first row at +1.

### function `IsSky(float depth)`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L255)

Nothing was drawn where depth is 0: the far plane, reversed.

### function `DecodeNormal(float4 encoded)`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L261)

The world normal from Unity's G-buffer encoding, n \* 0.5 + 0.5 (gbuffer2).

### function `DepthNormal(uint2 pixel ,float3 position)`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L268)

A pixel's normal from the depth: from the positions of the neighbours on the nearer
side, facing the camera.

### function `Pcg(uint value)`

[line 285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L285)

A per-pixel, per-frame random stream: PCG hashes of the pixel, the frame and a
counter. A further trace of a frame (EXTRA\_FRAME, the ocean's) draws streams of its
own, independent of the frame's.

### struct `Random`

[line 293](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L293)

One stream of the random numbers, MakeRandom's and NextFloat's.

### field `Random::state`

[line 296](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L296)

The last hash, which the next draw hashes again.

### function `MakeRandom(uint2 pixel ,uint frame ,uint stream)`

[line 300](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L300)

The stream for a pixel and a frame, one of several (stream) per pass.

### function `NextFloat(inout Random r)`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L308)

The stream's next number, uniform in [0, 1), from the hash's upper 24 bits.

### function `Basis(float3 n ,out float3 t ,out float3 b)`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L315)

Two directions at right angles to n.

### function `SampleCone(float3 axis ,float halfAngle ,float2 u)`

[line 326](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L326)

A direction in a cone of the given half angle around axis, uniform over its
solid angle.

### function `RayOrigin(float3 position ,float3 normal)`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L346)

Where a ray from a surface starts: off the surface along its normal, by more the
further the point is from the camera, as depth and position lose precision there.
5 cm a kilometre: at 50 cm a kilometre the rays started over Parallax's grass from some
hundreds of metres on (75 cm at 1.5 km), and its shadow faded out with the camera's
distance -- the terrain under it saw 0.94 of the sun at 1.5 km and 0.99 at 4 km, 0.68
at 200 m; 0.72 and 0.70 at 5 cm, and the shadows of the space centre's buildings and the
sun on its tarmac the same within 0.03 (the launch pad at 200 m to 4 km, 2026-10-25).

### function `BodyBlocks(float3 origin ,float3 direction)`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L354)

Whether the main body, which is not in the scene the rays see, stands in the way: its
sphere, tested by formula. What stands on it near the camera is in the scene.

### variable `kTerrainSkip`

[line 373](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L373)

How far a ray from a pixel's surface passes through terrain: Parallax displaces the
drawn terrain on the GPU by up to some tenths of a metre near the camera
(ParallaxUtils.cginc), off the mesh the rays see, which would otherwise shade the
drawn surface where it lies below. Terrain is the only non-opaque geometry
(Raytracing.h, kRtInstanceTerrain).

### function `CutoutRayFlags`

[line 376](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L376)

The ray flags the cut-out measurement asks for (RT\_FLAG\_CUTOUT\_OPAQUE): none otherwise.

### macro `RT_TRIANGLE`

[line 385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L385)

The triangle a ray query's hit is on in its mesh's index buffer. RTX Mega Geometry's cluster
structures (RaytracingMegaGeometry.cpp, rtMegaGeometry) number the triangles within each
cluster of 256 and give the cluster's number as the geometry index; every other structure
has one geometry, index 0.

### function `CandidateCounts(uint instanceId ,uint primitive ,float2 bary ,float t ,float terrainSkip ,float3 origin)`

[line 395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L395)

Whether a candidate hit of the non-opaque geometry counts: terrain only past
terrainSkip; a cut-out surface where its texture covers the point. The alpha of a
cut-out material's small texture is how much of each texel its full-size texture
covers at the cut-out's threshold (RtScene.ReadTexture), as a fine cut-out -- a blade
of grass -- is far finer than a texel; the ray stops there with that chance, so on
average the surface lets through what its cut-out does (Raytracing.h,
kRtInstanceCutout). A cut-out surface whose texture is not read yet lets every ray
through: an opaque card would shade the ground under it as a square.

### function `Unoccluded(float3 origin ,float3 direction ,float maxDistance ,float terrainSkip)`

[line 420](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L420)

True where nothing lies between origin and origin + direction \* maxDistance; terrain
nearer than terrainSkip does not count.

### function `SunUnoccluded(float3 origin ,float3 direction ,float maxDistance ,float terrainSkip)`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L441)

The same towards the sun: a cut-out surface's hit -- grass, ferns -- lets the ray on
with the chance the flags give (RT\_FLAG\_FOLIAGE\_SHIFT), as a blade of grass lets
through part of the light that falls on it.

### function `Sky(float3 direction)`

[line 476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L476)

The sky's radiance in a direction: the environment where one is given, else the
sky's colour.

### function `SkyLight(float3 direction)`

[line 489](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L489)

The sky's radiance as diffuse light: its colour taken off by skyColor.w (0 keeps it, 1
leaves its luminance alone). KSP's own sky is a painted blue under a white sun: as
light it would turn the daylight blue, where an atmosphere that tints the sun
(Scatterer's) balances its blue with a warm sun (RtKsp, SkyNeutral).

### function `SampleCosine(float3 n ,float2 u)`

[line 496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L496)

A direction over the hemisphere around n, by the cosine of its angle to n.

### function `SampleGgxVisible(float3 viewLocal ,float alpha ,float2 u)`

[line 507](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L507)

A microfacet normal of the GGX distribution as the view sees it (Heitz 2018,
"Sampling the GGX Distribution of Visible Normals"), in the frame where n is z.

### function `SmoothnessToAlpha(float smoothness)`

[line 524](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L524)

Unity's roughness from smoothness: the perceptual roughness squared.

### struct `Hit`

[line 532](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L532)

Where a ray meets the scene: the surface's point, its normal turned towards the
ray, its texture coordinate and material.

### field `Hit::found`

[line 537](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L537)

Whether it met anything, how far along the ray (the ray's length where not), the point,
the normal, the texture coordinate, the vertex colour, the material's index, and the
instance's flags.

### field `Hit::distance`

[line 538](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L538)

(with the comment of the run above)

### field `Hit::position`

[line 539](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L539)

(with the comment of the run above)

### field `Hit::normal`

[line 540](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L540)

(with the comment of the run above)

### field `Hit::uv`

[line 541](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L541)

(with the comment of the run above)

### field `Hit::color`

[line 542](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L542)

(with the comment of the run above)

### field `Hit::material`

[line 543](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L543)

(with the comment of the run above)

### field `Hit::flags`

[line 544](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L544)

(with the comment of the run above)

### function `FoliageThrough`

[line 548](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L548)

The share of the light a cut-out surface -- a blade of grass -- lets through (rtFoliageTransmission).

### function `TraceClosest(float3 origin ,float3 direction ,float maxDistance ,float terrainSkip ,float through)`

[line 555](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L555)

`through`: a cut-out surface's hit lets the ray on with that chance, as a blade lets the sky's light
through as it lets the sun's (Radiance's diffuse rays; SunUnoccluded).

### function `Albedo(MaterialData material ,float2 uv ,float3 color)`

[line 620](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L620)

A material's albedo at a point: its colour times its small texture.

### function `CloudExit(float3 position ,float3 towards ,out float3 at ,out float fade)`

[line 634](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L634)

The main body's cloud layer (EVE; RtEveClouds in the game): where a light's ray from a point
below the shadow's sphere (cloudRadii.x) leaves it, and the fade it takes there, as the
light comes from above the sphere and the point lies below it; false without a layer or
above the sphere (CloudTransmittance).

### function `CloudProbeValue(float3 at)`

[line 656](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L656)

The probe's check (RT\_FLAG\_CLOUD\_SHADOW with cloudColor.w 11, 12, 13): the map's u, v or
coverage at the exit point, in place of the transmittance.

### function `CloudTransmittanceAt(float3 at)`

[line 665](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L665)

The layer's density at a point on the shadow's sphere, and its transmittance.

### function `CloudTransmittance(float3 position ,float3 towards)`

[line 684](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L684)

What of a light's ray from a point towards it gets through the main body's cloud layer, as
EVE's own screen-space cloud shadow takes it for the sun (its ScreenSpaceCloudShadow shader,
volumetric variant): where the ray leaves the shadow's sphere above the point
(CloudExit), the coverage and the density curve at that height from the layer's map
(cloudTexture), the transmittance 1 / (1 + 7d + 26d^2), tinted by the shadow's colour at
the shadow's strength, faded in as the light comes from above and below the sphere. 1
without a layer.

### function `CloudOverSky(float3 origin ,float3 direction ,float3 sky)`

[line 698](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L698)

The sky a ray that escapes the scene sees from under the layer: the cloud where it
covers, lit by the sun and the moons from above and by the sky, darker underneath the denser it is,
over the sky by its opacity (1 - its transmittance). The reflection probe the sky comes
from otherwise (HAS\_ENVIRONMENT) holds EVE's clouds as EVE draws them already.

### function `SunAt(Hit hit ,float3 albedo ,inout Random random)`

[line 721](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L721)

What a diffuse surface point sends back of the sun, in Unity's units, where a
light's colour times N.L is what a white surface returns: where it sees the sun.

### function `PlanetRadiance(float3 origin ,float3 direction ,out float3 radiance)`

[line 739](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L739)

Where a ray that missed the scene meets the main body's sphere: the light the sphere
sends back there, its albedo times the sun's and the moons' light on it, unshaded but
by the sphere itself. Below the horizon the ground is there -- past the terrain the
scene holds, over the ocean, under the metre of terrain a pixel's rays pass through --
and the sky's capture would show it as drawn, lit by KSP's ambient light.

### function `BodyDiscs(float3 direction)`

[line 762](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L762)

A reflected ray that met nothing: the disc of a body the sun lights (RtReflectors)
where the ray meets it, the body's surface there as the sun lights it -- its albedo
times the star's light by N.L on its sphere, so a crescent shows as one. The diffuse
light takes the bodies as lights (ReflectedLightAt), and not this.

### function `BeckmannG1(float cosine ,float m)`

[line 787](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L787)

Smith's shadowing of one direction for Beckmann's distribution of roughness `m`
(Walter et al., "Microfacet Models for Refraction through Rough Surfaces", 2007,
equation 27).

### function `DiscSpecular(float3 normal ,float3 view ,float3 towards ,float radius ,float m)`

[line 808](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L808)

The specular light a disc of angular `radius` towards `towards` gives water of
Beckmann roughness `m` (the root mean square of its slopes), per unit of the disc's
illuminance. Beckmann's distribution, not GGX's: a sea's slopes are near Gaussian (Cox
and Munk), as Bruneton's ocean and Scatterer take them, and GGX's long tails let the
glints of slopes four and five times the usual mirror a disc as bright as the moon's
far to its sides -- measured at sea, 2026-10-04, a moon's path 2.5 times as wide as its
waves allow. The representative point -- the direction on the disc closest to the
reflection vector, after Frostbite's sun as a disc area light (Lagarde and de
Rousiers, "Moving Frostbite to Physically Based Rendering", 2014, listing 6) -- lit as
a punctual light, with the energy the wider lobe adds taken back by (m / m')^2,
m' = m + radius / 3 (Karis, "Real
Shading in Unreal Engine 4", 2013, equations 10 and 14), and never brighter than the
disc itself, which that approximation overshoots at grazing angles. Without the
Fresnel term, which the reader applies. Smooth water mirrors the disc as it is; rough
water spreads it into a highlight stretched at grazing angles, the sea's long path.

### variable `kStockWaterBand`

[line 836](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L836)

KSP's own sea (STOCK\_WATER), drawn into Unity's G-buffer by its ocean shader with
normals from its normal map: a pixel within kStockWaterBand metres of the main
body's sea level whose normal faces up, as the sea's does, and which is no surface
of the raytracing's scene, as a vessel's deck is. Its waves and roughness are ReDefinition's (StockWaves); kWaterLeastRoughness
the least roughness, of ripples shorter than the shortest wave.

### variable `kWaterLeastRoughness`

[line 837](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L837)

(with the comment of the run above)

### function `IsStockWater(float3 position ,float3 normal)`

[line 841](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L841)

Whether the camera's pixel at position, with its G-buffer normal, is KSP's own sea, by the
test the comment above describes.

### variable `kStockWaves`

[line 882](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L882)

KSP's own sea's waves, which its normal map barely carries. The long waves, 40 m down
to 2 m, as kStockWaves sine waves spread about a wind direction and across it, each of
slope kStockWaveSlope, running as deep water's waves do (omega^2 = g k); the ripples,
2 m down to 5 cm, as kRippleOctaves octaves of gradient noise, short-crested as
ripples are -- sine waves that short would draw straight crests across the sea, a weave
-- each of slope deviation kRippleSlope, drifting with the wind at their waves'
speed. Together a slope variance of about 0.025, Scatterer's ocean's (measured at sea:
its variance as Beckmann's m^2, m = 2 alpha, alpha 0.073 to 0.1). The time is
planetAlbedo.w, in seconds. Fixed to the body: positions from its centre along the
tangent plane under the camera. A wave is drawn as
far as a pixel resolves it -- its length against the water the pixel covers along the
wave's own direction (a ripple octave: along the view, the most), across the view and,
stretched by the grazing angle, along it -- and what it loses goes into the roughness,
as Bruneton's ocean and LEAN mapping move the slopes a pixel cannot show into the BRDF:
the glints of the ripples near by, a smooth glow far off, no flicker. xyz the normal,
w the Beckmann roughness of the waves no pixel shows, the root of their slopes' mean
square.

### variable `kStockWaveSlope`

[line 883](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L883)

(with the comment of the run above)

### variable `kRippleOctaves`

[line 884](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L884)

(with the comment of the run above)

### variable `kRippleSlope`

[line 885](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L885)

(with the comment of the run above)

### function `RippleGradient(int2 cell ,uint octave)`

[line 889](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L889)

A cell's random unit gradient, from its integer coordinates (an integer hash, exact at
any distance from the origin, as sin-based hashes are not).

### function `RippleNoise(float2 p ,uint octave)`

[line 899](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L899)

Gradient noise at p and its derivative (quintic interpolation): x the value, yz d/dp.

### struct `SeaFrame`

[line 923](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L923)

The sea under a pixel: where it lies on the sea, in metres east and north of a point
fixed to the main body near the camera (seaOrigin, seaEast, seaNorth: RtCamera.Sea), so
that the waves stay where they are on the water as the camera moves and the body turns;
its own up, and east and north turned into its own plane; the view's direction along
it; and the water the pixel covers across the view and, stretched by the grazing angle,
along it. Positions relative to that point, which lies near the camera, keep a float's
precision to millimetres. Without the point (seaEast 0, as in the raytracing's test
player) the plane under the camera.

### field `SeaFrame::north`

[line 927](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L927)

The sea's up, east and north; the pixel's place in metres east and north and the view's
direction in the plane; the water the pixel covers across and along the view.

### field `SeaFrame::along`

[line 928](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L928)

(with the comment of the run above)

### field `SeaFrame::alongFootprint`

[line 929](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L929)

(with the comment of the run above)

### function `MakeSeaFrame(float3 position ,float acrossFootprint)`

[line 933](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L933)

The sea's frame under a camera-relative point, the pixel covering acrossFootprint metres.

### function `SeaRipples(SeaFrame f ,float scale)`

[line 966](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L966)

The ripples' slopes along the frame's east and north (xy) and the slope variance of the
octaves no pixel shows (z), each octave of slope deviation kRippleSlope times `scale`.

### function `StockWaves(float3 position ,float acrossFootprint)`

[line 996](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L996)

KSP's own sea's normal and roughness at a point, the waves and ripples above kStockWaves
describes summed over the sea's frame.

### function `ScattererRipples(float3 position ,float3 normal ,float m ,float acrossFootprint)`

[line 1036](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1036)

Scatterer's ocean with the same ripples on its own normals: its waves are geometry and
normal maps down to some metres, the rest it keeps as a variance its glint spreads the
sun over (Bruneton's BRDF), which mirrors a disc as a flat patch. The ripples carry that
variance (`m`, Beckmann's, from it) as normals a pixel shows as glints, and the
roughness only what no pixel shows. xyz the normal, w the roughness.

### function `BodiesMirroredAt(float3 position ,float3 normal ,float3 view ,float m ,float terrainSkip)`

[line 1049](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1049)

The sun's and the moons' discs mirrored by water of Beckmann roughness `m`
(DiscSpecular), with nothing in the way towards the body: the sun by its light at the
player's strength (Sun reflection); a moon by its disc's light, its surface as the sun
lights it averaged over a Lambert sphere at its phase (2/3 of the full disc's centre at
full phase) times its solid angle.

### function `ReflectedLightAt(float3 position ,float3 normal ,inout Random random ,float terrainSkip)`

[line 1088](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1088)

The light of the bodies the sun lights (RtReflectors) arriving at a surface point:
one of them a sample, chosen by its brightness, towards its disc and in its shadow --
the main body, the scene -- as the sun's, weighed back by the chance it was chosen;
a white surface returns this times N.L, as for the sun.

### function `Radiance(float3 origin ,float3 direction ,float maxDistance ,uint bounces ,inout Random random ,out float firstDistance ,float firstTerrainSkip ,bool mirror false ,bool cached false)`

[line 1132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1132)

The radiance arriving along a ray, from what it hits and, bounce by bounce, what
lights that; the sky where it escapes: as light (SkyLight), or, for a mirror's ray
that sees it directly (`mirror`, its first segment), as it looks.

With the radiance cache (`cached`, the passes' own pipelines for it, and CACHE\_ON), at a
hit the path would bounce on from, the light arriving there is the cache's where its
cell holds CACHE\_WARM\_SAMPLES samples, and the path ends: its albedo times that in place
of what the bounces would bring, the light that reaches the hit itself (the sun, the
moons) traced as before. With the chance
CACHE\_REFRESH, and where the cell is cold, the path traces on; the light its bounces
bring to its first such hit -- what it gathered past the hit, divided by the weight it
had there -- goes into the cache's cell of the hit (CACHE\_UPDATE), as Binder et al.'s
vertices add "their contribution" to their voxel. As GI-1.0's "temporal radiance
feedback" (2.2.4), the cache's value holds the light of every bounce in time, where
today's paths stop after `bounces`.

### struct `SurfaceData`

[line 1217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1217)

What a pixel's surface is, for the passes: from the G-buffer where Unity's deferred
lighting filled one; without (forward rendering), from the camera's ray to the point
the depth gives, which lands on the triangle Unity drew there.

### field `SurfaceData::normal`

[line 1220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1220)

The world normal, Unity's smoothness, the albedo (linear) and the specular colour.

### field `SurfaceData::smoothness`

[line 1221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1221)

(with the comment of the run above)

### field `SurfaceData::albedo`

[line 1222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1222)

(with the comment of the run above)

### field `SurfaceData::specular`

[line 1223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1223)

(with the comment of the run above)

### field `SurfaceData::found`

[line 1226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1226)

False where neither a G-buffer nor the scene says what the surface is (a surface
the rays do not hold, KSP's sea say): the values below are a guess.

### field `SurfaceData::diffuseShare`

[line 1228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1228)

Without a G-buffer, the material's diffuse share (MaterialData.look); 1 otherwise.

### field `SurfaceData::highlight`

[line 1231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1231)

Without a G-buffer, the sun's highlight its shader draws (MaterialData.highlight), a
legacy one's colour times the gloss in the texture's alpha; 0 otherwise.

### variable `kLegacyShininessPower`

[line 1249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1249)

A surface's smoothness as KSP's legacy part shaders give its highlight. Deferred turns
their Blinn-Phong shininess into a smoothness for its G-buffer by look
(LegacyToStandard.cginc: shininess ^ 0.215 times the specular map times the root of the
specular colour's length, the specular colour over pi), which reaches 1, a mirror,
from a shininess of about 0.4 with a white specular colour (measured at sea,
2026-10-04: a capsule at 0.96 with a specular colour of 0.24; the player saw the Mun's
disc sharp in a wing). KSP's own shaders light those parts with Blinn-Phong's exponent
128 times the shininess, which Beckmann's distribution matches with
m = sqrt(2 / (n + 2)) (Walter et al. 2007): at most a shininess of 1, m 0.124, a
smoothness of 0.65. In the game only (LEGACY\_SMOOTHNESS: RtCamera.LegacySmoothness);
a test's G-buffer is Unity's own. Specular colours over Deferred's 1 / pi are Unity's standard
shaders' own and kept, and so is the standard shader's dielectric (0.2209 grey, 4 % in
the game's gamma colour space: unity\_ColorSpaceDielectricSpec), as well as the water's
frame (WATER\_SURFACE), whose surface is Scatterer's ocean with its own variance; the
specular map's share is taken for the shininess's.

### variable `kStandardDielectric`

[line 1250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1250)

(with the comment of the run above)

### function `LegacySpecular(float3 specular)`

[line 1254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1254)

Whether a G-buffer specular colour is Deferred's from a legacy part shader: no channel
over 1 / pi, and not the standard shader's dielectric grey.

### function `LegacySmoothness(float smoothness ,float3 specular)`

[line 1262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1262)

The G-buffer's smoothness taken back to the legacy shininess and on to the smoothness of
Beckmann's match, as the comment above kLegacyShininessPower says; as it is elsewhere.

### function `IntendedSpecular(MaterialData material)`

[line 1276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1276)

A material's shine as its shader means it, for a hit without a G-buffer: the legacy
families' highlight at their mean gloss (RtMaterialIntent.cs).

### variable `kMostSmoothness`

[line 1303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1303)

What a pixel's surface reflects as its material means it (SURFACE\_INTENT), in the
G-buffer's terms: the specular colour and the smoothness. Deferred's G-buffer gives every
KSP shader a shine by one formula (LegacyToStandard.cginc), diffuse-only shaders and the
space centre's ground included (shine-table, 2026-10-05: concrete at 0.16 / 0.45, the
ground at 0.22 / 0.55, steel at a smoothness of 1); the material found by the camera's
ray through the pixel says what its shader draws (RtMaterialIntent.cs): nothing for
the diffuse ones; for KSP's legacy Blinn-Phong highlight its exponent's roughness and a
specular colour as bright as the highlight, times its gloss, which Deferred's smoothness
(or Unity's own legacy specular colour) gives back divided by the material's divisor;
fixed values; or the G-buffer's own, never a perfect mirror. KSP's sea keeps the
G-buffer's, which the water's reflections replace. Where the ray finds no material at
the pixel's depth (an edge, Parallax's displaced ground), the G-buffer's, its legacy
smoothness as KSP's highlight (LegacySmoothness).

### variable `kLawnLift`

[line 1325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1325)

The light a meadow's own blades keep from the ground they stand on, for the terrain where Parallax
no longer draws them: 1 nearer than its grass's range, the meadow's shade (shadowFadeScale.w) from
the range on, faded in over its last fifth as the grass fades out, and so to the horizon. Parallax
draws its grass within its range of the camera or of the vessel, as each scatter says (Kerbin's main
grass about the vessel: meadowVessel), and the shade lies past both; on green ground, which on Kerbin
is its meadow band (Parallax's lowest texture) and not its rock, sand or snow. 1 where Parallax draws
no grass. The grass casts this shade itself where it is drawn (its blades in the rays, letting part
of the sun through: rtFoliageTransmission), so the ground beyond looks the same; as a distant
meadow's darker colour, it takes the sky's light as the sun's.
`lawn`: the space centre's lawn, where it shines as the terrain (SurfaceIntent), told from its tarmac
and concrete by its drawn colour (LawnShare). It is lifted to the terrain's look (kLawnLift): darker
than the terrain's as drawn (albedo 0.30 against the terrain's 0.39 beside it), it is as bright only
with the rough shine Deferred gives it, which it does not keep under the rays (RT\_SURFACE\_GROUND).
1.36 with the terrain's occlusion (LawnOcclusion): its picture 1.01 of the terrain's at the same
distance from the vessel by day and 1.03 in the evening, its outer edge at the launch pad 1.09 and
1.06 (medians of eleven views from 150 m to 4 km, 2026-10-25). Where Parallax draws its grass, lifted
onto the lawn (Scenery/KscGrass.cs), the grass in the rays shades it itself; past it, the lawn takes
the meadow's shade as the terrain beside it, as the space centre's lawns away from the launch pad,
which stood brighter than the terrain round them without it (2026-10-25). The lift holds wherever
Parallax's grass is drawn or not.

### function `LawnShare(float3 drawn)`

[line 1330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1330)

The share of a pixel of the space centre's ground that is its lawn, by its drawn colour: its tarmac
and concrete are grey (a saturation under 0.10 at the launch pad, 2026-10-19), its lawn a saturated
yellow-green (0.47, green over red, 2026-10-25), its yellow and orange markings red over green.

### variable `kLawnOcclusion`

[line 1343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1343)

The space centre's lawn's occlusion as the terrain's beside it: the G-buffer holds 0.85 for Parallax's
terrain and 0.99 for the lawn (the launch pad and the space centre's lawns from 150 m to 4 km,
2026-10-25), which the raytraced diffuse light is multiplied by (ReDefinitionDeferredReflections.shader).
With the albedo lifted alike (kLawnLift), the lawn took 10 to 37 % more light than the terrain under the
same sun, and its outer edge at the launch pad, with less grass about it than its middle, stood out
brighter.

### function `LawnOcclusion(float3 drawn)`

[line 1346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1346)

The occlusion the lawn's share of a pixel takes (kLawnOcclusion), 1 for none of it.

### function `MeadowShade(uint2 pixel ,float3 position ,bool lawn false ,float lift)`

[line 1353](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1353)

The meadow's shade, or the lawn's lift, at a pixel's drawn colour, as the comment above
kLawnLift says; `lift` the share of kLawnLift the lawn takes.

### function `IsBlade(Hit hit)`

[line 1392](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1392)

A blade of grass or other scatter: a cut-out, or a legacy-shaded surface that is neither terrain nor
scenery: Parallax's scatter, and a vessel's parts with KSP's specular shaders too.

### function `SurfaceIntent(uint2 pixel ,float3 position ,float3 normal ,out uint mode ,out bool terrain ,out bool lawn ,out float lift ,out uint region)`

[line 1403](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1403)

`region`: what the camera's ray met (RT\_REGION\_\*), for the probe's surface images.

### function `SurfaceAt(uint2 pixel ,float3 position)`

[line 1496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1496)

A pixel's surface (SurfaceData): the G-buffer's, with the intended shine where the sun's pass
found it; else the material of the triangle the camera's ray meets at the depth; else a
grey guess on the depth's normal, found false.

### function `SurfaceNormal(uint2 pixel ,float3 position)`

[line 1546](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1546)

A pixel's normal alone: the G-buffer's where there is one, without tracing.

### function `UnityAmbient(float3 normal)`

[line 1556](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1556)

The ambient light Unity's shading gave a surface of this normal: Unity's ambient probe
(ShadeSH9), which for flat and gradient ambient light depends on the normal's height
alone, and to second order: the quadratic through its values facing up, sideways and
down is the probe itself. In gamma space as Unity then converts it (LinearToGammaSpace,
UnityCG.cginc).

### function `EnvBRDFApprox2(float3 specularColor ,float alpha ,float nov)`

[line 1570](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtCommon.hlsli#L1570)

NVIDIA's approximation of the split-sum's environment term (ProgrammingGuideDLSS\_RR.md
4.2.1, after Ray Tracing Gems, chapter 32), as the guide gives it: the specular albedo
DLSS Ray Reconstruction and AMD FSR Ray Regeneration take as a guide.

