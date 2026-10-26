# src/DxgiProxy/RaytracingShaders/RtContract.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h)

### macro `RT_FRAME_EVENT`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L15)

The render events' ids the managed side issues on Unity's render thread (ManagedBridge.cpp,
DispatchRenderEvent): a frame, a Ray Reconstruction frame, its release, the release of all.

### macro `RT_RECONSTRUCT_EVENT`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L16)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_RELEASE_EVENT`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L17)

(with the comment of the run above)

### macro `RT_RELEASE_EVENT`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L18)

(with the comment of the run above)

### macro `RT_MESH_MAGIC`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L22)

The magic in the second field of a mesh, a material, a frame and a Ray Reconstruction
packet, which the proxy checks with the size to reject a layout it does not share.

### macro `RT_MATERIAL_MAGIC`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L23)

'KSRA'

### macro `RT_FRAME_MAGIC`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L24)

'KSRF'

### macro `RT_RECONSTRUCT_MAGIC`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L25)

'KSRR'

### macro `RT_FLAG_SAME_FRAME`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L28)

A frame's flags (Raytracing.h, kRtFrame\*).

### macro `RT_FLAG_RESET`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L29)

(with the comment of the run above)

### macro `RT_FLAG_DENOISE`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L30)

(with the comment of the run above)

### macro `RT_FLAG_MOTION_VECTORS`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L31)

(with the comment of the run above)

### macro `RT_FLAG_GUIDES`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L32)

(with the comment of the run above)

### macro `RT_FLAG_EXTRA`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L33)

(with the comment of the run above)

### macro `RT_FLAG_WATER`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L34)

(with the comment of the run above)

### macro `RT_FLAG_WATER_NORMALS`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L35)

(with the comment of the run above)

### macro `RT_FLAG_LEGACY_SMOOTHNESS`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L36)

(with the comment of the run above)

### macro `RT_FLAG_SURFACE_INTENT`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L37)

(with the comment of the run above)

### macro `RT_FLAG_CLOUD_SHADOW`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L40)

The probe's check of the cloud layer: the sun's visibility is the clouds' transmittance
towards the sun alone (RtCommon.hlsli, CloudTransmittance), to lay over EVE's own shadow.

### macro `RT_FLAG_CUTOUT_PLAIN`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L44)

For measuring what the cut-out surfaces' tests cost (the proxy's rtCutoutTest): their
hits decided without reading the texture, half of the triangles counting; or every
surface taken as opaque, as no candidate hit stops a ray.

### macro `RT_FLAG_CUTOUT_OPAQUE`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L45)

(with the comment of the run above)

### macro `RT_FLAG_RADIANCE_CACHE`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L49)

The radiance cache (RadianceCache.hlsli; the proxy's rtRadianceCache), set by the proxy:
the paths read it at their hits, and, in a frame's own trace but not in a further one
(the ocean's), write their samples into it.

### macro `RT_FLAG_RADIANCE_CACHE_UPDATE`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L50)

(with the comment of the run above)

### macro `RT_FLAG_FOLIAGE_SHIFT`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L53)

What of the sun's light a cut-out surface -- a blade of grass, a fern -- lets through,
in 255ths, in these bits of the flags (the proxy's rtFoliageTransmission).

### macro `RT_FLAG_FOLIAGE_MASK`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L54)

(with the comment of the run above)

### macro `RT_SIGNAL_SUN`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L57)

The signals a frame traces (Raytracing.h, kRtSignal\*).

### macro `RT_SIGNAL_OCCLUSION`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L58)

(with the comment of the run above)

### macro `RT_SIGNAL_DIFFUSE`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L59)

(with the comment of the run above)

### macro `RT_SIGNAL_SPECULAR`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L60)

(with the comment of the run above)

### macro `RT_SIGNAL_FORWARD_LIGHT`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L61)

(with the comment of the run above)

### macro `RT_SIGNAL_PRIMARY_CHECK`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L62)

(with the comment of the run above)

### macro `RT_OUTPUT_SUN`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L65)

The output slot each signal writes.

### macro `RT_OUTPUT_DIFFUSE`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L66)

(with the comment of the run above)

### macro `RT_OUTPUT_SPECULAR`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L67)

(with the comment of the run above)

### macro `RT_OUTPUT_OCCLUSION`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L68)

(with the comment of the run above)

### macro `RT_OUTPUT_FORWARD_LIGHT`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L69)

(with the comment of the run above)

### macro `RT_OUTPUT_SURFACE`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L72)

The surfaces as their materials mean them (RT\_FLAG\_SURFACE\_INTENT): the specular colour
and smoothness in the G-buffer's terms, and how each pixel's were found (the mode / 8).

### macro `RT_OUTPUT_SURFACE_MODE`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L73)

(with the comment of the run above)

### macro `RT_OUTPUT_PRIMARY_CHECK`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L74)

(with the comment of the run above)

### macro `RT_OUTPUT_FORWARD_RATIO`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L77)

Without a G-buffer, the forward light's ratio (Raytracing.hlsl, ForwardLight); the
primary check, a test of its own, uses the same slot.

### macro `RT_SURFACE_KEEP`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L83)

How a material's shine is meant (RtMaterialDesc.flags; RtMaterialIntent.cs): the
G-buffer's kept, none, KSP's legacy Blinn-Phong highlight with its gloss read back from
Deferred's smoothness (LegacyToStandard) or from Unity's own legacy specular colour, or
fixed values; in the mode output also water and a pixel no material was found for.

### macro `RT_SURFACE_DRY`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L84)

(with the comment of the run above)

### macro `RT_SURFACE_LEGACY`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L85)

(with the comment of the run above)

### macro `RT_SURFACE_FIXED`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L86)

(with the comment of the run above)

### macro `RT_SURFACE_UNITY_LEGACY`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L87)

(with the comment of the run above)

### macro `RT_SURFACE_WATER`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L88)

(with the comment of the run above)

### macro `RT_SURFACE_MISSED`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L89)

(with the comment of the run above)

### macro `RT_SURFACE_GROUND`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L92)

The space centre's ground: the terrain's shine where the drawn colour is its lawn,
none on its tarmac and concrete (RtCommon.hlsli, SurfaceIntent).

### macro `RT_REGION_TERRAIN`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L99)

What the camera's ray through a pixel met, in the surface mode output's z (the region / 8),
for the probe's surface images (tools/surface\_sheet.py): the terrain at the drawn
surface, the space centre's ground there, a blade or other scatter there, ground behind
a blade the rays meet in front of the drawn surface, nothing near, something else there,
and no material at the drawn surface (something in front of it or beyond it).

### macro `RT_REGION_GROUND`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L100)

(with the comment of the run above)

### macro `RT_REGION_BLADE`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L101)

(with the comment of the run above)

### macro `RT_REGION_BEHIND_BLADE`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L102)

(with the comment of the run above)

### macro `RT_REGION_NOTHING`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L103)

(with the comment of the run above)

### macro `RT_REGION_OTHER`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L104)

(with the comment of the run above)

### macro `RT_REGION_OTHER_MISSED`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L105)

(with the comment of the run above)

### macro `RT_INPUT_DEPTH`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L108)

The input slots (Raytracing.h, kRtInput\*).

### macro `RT_INPUT_G_BUFFER0`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L109)

(with the comment of the run above)

### macro `RT_INPUT_G_BUFFER1`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L110)

(with the comment of the run above)

### macro `RT_INPUT_G_BUFFER2`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L111)

(with the comment of the run above)

### macro `RT_INPUT_MOTION`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L112)

(with the comment of the run above)

### macro `RT_INPUT_ENVIRONMENT`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L113)

(with the comment of the run above)

### macro `RT_INPUT_INSTANCES`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L114)

(with the comment of the run above)

### macro `RT_INPUT_CLOUDS`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L117)

The main body's cloud layer (RtCommon.hlsli, CloudTransmittance): an equirectangular map,
r its coverage, g the density curve at the shadow's height (ReDefinitionRtClouds.shader).

### macro `RT_INSTANCES_PER_ROW`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L118)

(with the comment of the run above)

### macro `RT_INSTANCE_TERRAIN`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L121)

An instance's flags (Raytracing.h, kRtInstance\*).

### macro `RT_INSTANCE_CUTOUT`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L122)

(with the comment of the run above)

### macro `RT_INSTANCE_SCENERY`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L125)

The space centre's buildings and grounds (RtScenerySource): their materials' untouched
defaults are taken as matt (RtMaterialIntent).

### macro `RT_GROUP_NO_NON_OPAQUE`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L132)

Set by the service in the flags of a group of GPU instances (Raytracing's AddGpuInstancesLocked),
high above the managed side's: the group's cut-out instances do not take FORCE\_NON\_OPAQUE
because their opacity micromaps decide the opaque parts, or switch the micromaps off
(RaytracingOmm.cpp). GpuInstances.hlsl turns them into the instances' flags and leaves
them out of what the passes read.

### macro `RT_GROUP_DISABLE_OMMS`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L133)

(with the comment of the run above)

### macro `RT_GROUP_SERVICE_FLAGS`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L134)

(with the comment of the run above)

### macro `RT_ANY_FRAME`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L136)

(with the comment of the run above)

### macro `RT_MATERIAL_TEXTURE_SIZE`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L137)

(with the comment of the run above)

### macro `RT_MAX_MATERIAL_TEXTURES`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L138)

(with the comment of the run above)

### macro `RT_FP16_MAX`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L143)

The hit distances the signals carry in w (RtCommon.hlsli): a miss as a half float's
largest value, a reflected ray that met a moon's disc; in the water's frame a ray that
met the scene at most RT\_WATER\_HIT\_LIMIT, one that met nothing RT\_WATER\_SKY.

### macro `RT_DISC_HIT`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L144)

(with the comment of the run above)

### macro `RT_WATER_HIT_LIMIT`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L145)

(with the comment of the run above)

### macro `RT_WATER_SKY`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L146)

(with the comment of the run above)

### macro `RT_MESH_DESC_SIZE`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L149)

The structures' sizes in bytes.

### macro `RT_MATERIAL_DESC_SIZE`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L150)

(with the comment of the run above)

### macro `RT_INSTANCE_SIZE`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L151)

(with the comment of the run above)

### macro `RT_GPU_GROUP_SIZE`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L152)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SIZE`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L153)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_SIZE`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L154)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SIZE_FIELD`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L157)

RtFramePacket's fields, by their offset in bytes.

### macro `RT_FRAME_PACKET_MAGIC`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L158)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_FRAME_INDEX`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L159)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_FLAGS`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L160)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_WIDTH`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L161)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_HEIGHT`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L162)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SIGNALS`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L163)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_RESERVED`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L164)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_CLIP_TO_WORLD`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L165)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_WORLD_TO_CLIP`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L166)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_PREV_WORLD_TO_CLIP`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L167)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SUN_DIRECTION`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L168)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SUN_COLOR`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L169)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SKY_COLOR`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L170)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_PARAMS`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L171)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_BODY_SPHERE`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L172)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_AMBIENT`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L173)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_WORLD_TO_VIEW`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L174)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_VIEW_TO_CLIP`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L175)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_CAMERA_DELTA`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L176)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_JITTER`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L177)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_DEPTH_RANGE`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L178)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_LIGHTS`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L179)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_LIGHT_PARAMS`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L180)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_NIGHT_LIGHT`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L181)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_PLANET`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L182)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_LIGHT_SURFACE`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L183)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SEA`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L184)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_CLOUDS`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L185)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_PREV_WORLD_TO_CLIP_FAR`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L186)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SHADOW_FADE`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L187)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_INPUTS`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L188)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_OUTPUTS`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L189)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_SIZE_FIELD`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L192)

RtReconstructPacket's fields, by their offset in bytes.

### macro `RT_RECONSTRUCT_PACKET_MAGIC`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L193)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_FRAME_INDEX`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L194)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_FLAGS`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L195)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_RENDER_WIDTH`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L196)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_RENDER_HEIGHT`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L197)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_OUTPUT_WIDTH`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L198)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_OUTPUT_HEIGHT`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L199)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_MODE`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L200)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_PRESET`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L201)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_RESERVED0`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L202)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_RESERVED1`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L203)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_CLIP_TO_WORLD`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L204)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_VIEW_TO_CLIP`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L205)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_CLIP_TO_VIEW`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L206)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_CLIP_TO_PREV_CLIP`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L207)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_PREV_CLIP_TO_CLIP`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L208)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_WORLD_TO_VIEW`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L209)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_VIEW_TO_WORLD`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L210)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_JITTER`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L211)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_MOTION_SCALE`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L212)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_UP`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L213)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_RIGHT`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L214)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_FORWARD`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L215)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_NEAR_PLANE`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L216)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_FAR_PLANE`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L217)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_VERTICAL_FOV`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L218)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_RESERVED2`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L219)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_COLOUR`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L220)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_DEPTH`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L221)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_MOTION`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L222)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_G_BUFFER0`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L223)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_G_BUFFER1`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L224)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_G_BUFFER2`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L225)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_SPECULAR`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L226)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_OUTPUT`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L227)

(with the comment of the run above)

### macro `RT_CB_CLIP_TO_WORLD`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L232)

cbuffer Frame (RtCommon.hlsli, Raytracing.h RtFrameConstants): each field's register,
16 bytes each, and the registers of the shaders' names within a field;
frameIndex and frameFlags in z and w of RT\_CB\_FRAME\_SIZE's.

### macro `RT_CB_WORLD_TO_CLIP`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L233)

(with the comment of the run above)

### macro `RT_CB_PREV_WORLD_TO_CLIP`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L234)

(with the comment of the run above)

### macro `RT_CB_SUN_DIRECTION`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L235)

(with the comment of the run above)

### macro `RT_CB_SUN_COLOR`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L236)

(with the comment of the run above)

### macro `RT_CB_SKY_COLOR`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L237)

(with the comment of the run above)

### macro `RT_CB_PARAMS`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L238)

(with the comment of the run above)

### macro `RT_CB_PARAMS1`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L239)

(with the comment of the run above)

### macro `RT_CB_BODY_SPHERE`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L240)

(with the comment of the run above)

### macro `RT_CB_AMBIENT`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L241)

(with the comment of the run above)

### macro `RT_CB_AMBIENT_SIDE`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L242)

(with the comment of the run above)

### macro `RT_CB_AMBIENT_DOWN`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L243)

(with the comment of the run above)

### macro `RT_CB_FRAME_SIZE`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L244)

(with the comment of the run above)

### macro `RT_CB_LIGHTS`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L245)

(with the comment of the run above)

### macro `RT_CB_LIGHT_COLOR0`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L246)

(with the comment of the run above)

### macro `RT_CB_LIGHT_DIRECTION1`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L247)

(with the comment of the run above)

### macro `RT_CB_LIGHT_COLOR1`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L248)

(with the comment of the run above)

### macro `RT_CB_LIGHT_PARAMS`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L249)

(with the comment of the run above)

### macro `RT_CB_NIGHT_LIGHT`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L250)

(with the comment of the run above)

### macro `RT_CB_PLANET`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L251)

(with the comment of the run above)

### macro `RT_CB_LIGHT_SURFACE`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L252)

(with the comment of the run above)

### macro `RT_CB_LIGHT_SURFACE1`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L253)

(with the comment of the run above)

### macro `RT_CB_SEA`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L254)

(with the comment of the run above)

### macro `RT_CB_SEA_EAST`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L255)

(with the comment of the run above)

### macro `RT_CB_SEA_NORTH`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L256)

(with the comment of the run above)

### macro `RT_CB_CLOUDS`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L257)

(with the comment of the run above)

### macro `RT_CB_CLOUDS_1`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L258)

(with the comment of the run above)

### macro `RT_CB_CLOUDS_2`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L259)

(with the comment of the run above)

### macro `RT_CB_CLOUDS_3`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L260)

(with the comment of the run above)

### macro `RT_CB_CLOUDS_4`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L261)

(with the comment of the run above)

### macro `RT_CB_CLOUDS_5`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L262)

(with the comment of the run above)

### macro `RT_CB_PREV_WORLD_TO_CLIP_FAR`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L263)

(with the comment of the run above)

### macro `RT_CB_SHADOW_FADE`

[line 264](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L264)

(with the comment of the run above)

### macro `RT_CB_SHADOW_FADE1`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L265)

(with the comment of the run above)

### macro `RT_CB_SHADOW_FADE2`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L266)

(with the comment of the run above)

### macro `RT_CB_CACHE_TILE`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L270)

The radiance cache's (RadianceCache.hlsli), the proxy's own: its anchor's tile and the
frame it counts, the anchor within the tile and the cells' angle, its parameters, its
sizes.

### macro `RT_CB_CACHE_OFFSET`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L271)

(with the comment of the run above)

### macro `RT_CB_CACHE_PARAMS`

[line 272](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L272)

(with the comment of the run above)

### macro `RT_CB_CACHE_SIZES`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L273)

(with the comment of the run above)

### macro `RT_CB_REGISTERS`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingShaders/RtContract.h#L274)

(with the comment of the run above)

