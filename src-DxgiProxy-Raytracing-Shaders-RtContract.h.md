# src/DxgiProxy/Raytracing/Shaders/RtContract.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h)

### macro `RT_FRAME_EVENT`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L15)

The render events' ids the managed side issues on Unity's render thread (ManagedBridge.cpp,
DispatchRenderEvent): a frame, a Ray Reconstruction frame, its release, the release of all.

### macro `RT_RECONSTRUCT_EVENT`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L16)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_RELEASE_EVENT`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L17)

(with the comment of the run above)

### macro `RT_RELEASE_EVENT`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L18)

(with the comment of the run above)

### macro `RT_MESH_MAGIC`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L22)

The magic in the second field of a mesh, a material, a frame and a Ray Reconstruction
packet, which the proxy checks with the size to reject a layout it does not share.

### macro `RT_MATERIAL_MAGIC`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L23)

'KSRA'

### macro `RT_FRAME_MAGIC`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L24)

'KSRF'

### macro `RT_RECONSTRUCT_MAGIC`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L25)

Ray Reconstruction packets: 'KSRR'

### macro `RT_FLAG_SAME_FRAME`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L28)

A frame's flags (Raytracing.h, kRtFrame\*).

### macro `RT_FLAG_RESET`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L29)

(with the comment of the run above)

### macro `RT_FLAG_DENOISE`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L30)

(with the comment of the run above)

### macro `RT_FLAG_MOTION_VECTORS`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L31)

(with the comment of the run above)

### macro `RT_FLAG_GUIDES`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L32)

(with the comment of the run above)

### macro `RT_FLAG_EXTRA`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L33)

(with the comment of the run above)

### macro `RT_FLAG_WATER`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L34)

(with the comment of the run above)

### macro `RT_FLAG_WATER_NORMALS`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L35)

(with the comment of the run above)

### macro `RT_FLAG_LEGACY_SMOOTHNESS`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L36)

(with the comment of the run above)

### macro `RT_FLAG_SURFACE_INTENT`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L37)

(with the comment of the run above)

### macro `RT_FLAG_CLOUD_SHADOW`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L40)

The probe's check of the cloud layer: the sun's visibility is the clouds' transmittance
towards the sun alone (RtCommon.hlsli, CloudTransmittance), to lay over EVE's own shadow.

### macro `RT_FLAG_CUTOUT_PLAIN`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L44)

For measuring what the cut-out surfaces' tests cost (the proxy's rtCutoutTest): their
hits decided without reading the texture, half of the triangles counting; or every
surface taken as opaque, as no candidate hit stops a ray.

### macro `RT_FLAG_CUTOUT_OPAQUE`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L45)

(with the comment of the run above)

### macro `RT_FLAG_RADIANCE_CACHE`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L49)

The radiance cache (RadianceCache.hlsli; the proxy's rtRadianceCache), set by the proxy.
The paths read it at their hits. In a frame's own trace but not in a further one (the
ocean's), they also write their samples into it.

### macro `RT_FLAG_RADIANCE_CACHE_UPDATE`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L50)

(with the comment of the run above)

### macro `RT_FLAG_FOLIAGE_SHIFT`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L53)

What of the sun's light a cut-out surface -- a blade of grass, a fern -- lets through,
in 255ths, in these bits of the flags (the proxy's rtFoliageTransmission).

### macro `RT_FLAG_FOLIAGE_MASK`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L54)

(with the comment of the run above)

### macro `RT_SIGNAL_SUN`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L57)

The signals a frame traces (Raytracing.h, kRtSignal\*).

### macro `RT_SIGNAL_OCCLUSION`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L58)

(with the comment of the run above)

### macro `RT_SIGNAL_DIFFUSE`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L59)

(with the comment of the run above)

### macro `RT_SIGNAL_SPECULAR`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L60)

(with the comment of the run above)

### macro `RT_SIGNAL_FORWARD_LIGHT`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L61)

(with the comment of the run above)

### macro `RT_SIGNAL_PRIMARY_CHECK`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L62)

(with the comment of the run above)

### macro `RT_OUTPUT_SUN`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L65)

The output slot each signal writes.

### macro `RT_OUTPUT_DIFFUSE`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L66)

(with the comment of the run above)

### macro `RT_OUTPUT_SPECULAR`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L67)

(with the comment of the run above)

### macro `RT_OUTPUT_OCCLUSION`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L68)

(with the comment of the run above)

### macro `RT_OUTPUT_FORWARD_LIGHT`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L69)

(with the comment of the run above)

### macro `RT_OUTPUT_SURFACE`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L72)

The surfaces as their materials mean them (RT\_FLAG\_SURFACE\_INTENT): the specular colour
and smoothness in the G-buffer's terms, and how each pixel's were found (the mode / 8).

### macro `RT_OUTPUT_SURFACE_MODE`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L73)

(with the comment of the run above)

### macro `RT_OUTPUT_PRIMARY_CHECK`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L74)

(with the comment of the run above)

### macro `RT_OUTPUT_FORWARD_RATIO`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L77)

Without a G-buffer, the forward light's ratio (Raytracing.hlsl, ForwardLight); the
primary check, a test of its own, uses the same slot.

### macro `RT_SURFACE_KEEP`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L84)

How a material's shine is meant (RtMaterialDesc.flags; RtMaterialIntent.cs). The values
are the G-buffer's kept, none, KSP's legacy Blinn-Phong highlight with its gloss read
back from Deferred's smoothness (LegacyToStandard) or from Unity's own legacy specular
colour, and fixed values. The mode output also holds water and a pixel no material was
found for.

### macro `RT_SURFACE_DRY`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L85)

(with the comment of the run above)

### macro `RT_SURFACE_LEGACY`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L86)

(with the comment of the run above)

### macro `RT_SURFACE_FIXED`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L87)

(with the comment of the run above)

### macro `RT_SURFACE_UNITY_LEGACY`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L88)

(with the comment of the run above)

### macro `RT_SURFACE_WATER`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L89)

(with the comment of the run above)

### macro `RT_SURFACE_MISSED`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L90)

(with the comment of the run above)

### macro `RT_SURFACE_GROUND`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L93)

The space centre's ground: the terrain's shine where the drawn colour is its lawn,
none on its tarmac and concrete (RtCommon.hlsli, SurfaceIntent).

### macro `RT_REGION_TERRAIN`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L101)

What the camera's ray through a pixel met, in the surface mode output's z (the region / 8),
for the probe's surface images (tools/surface\_sheet.py). The regions, in order, are the
terrain at the drawn surface, the space centre's ground there, and a blade or other
scatter there. Then come ground behind a blade the rays meet in front of the drawn
surface, and nothing near. The last are something else there, and no material at the
drawn surface (something in front of it or beyond it).

### macro `RT_REGION_GROUND`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L102)

(with the comment of the run above)

### macro `RT_REGION_BLADE`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L103)

(with the comment of the run above)

### macro `RT_REGION_BEHIND_BLADE`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L104)

(with the comment of the run above)

### macro `RT_REGION_NOTHING`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L105)

(with the comment of the run above)

### macro `RT_REGION_OTHER`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L106)

(with the comment of the run above)

### macro `RT_REGION_OTHER_MISSED`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L107)

(with the comment of the run above)

### macro `RT_INPUT_DEPTH`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L110)

The input slots (Raytracing.h, kRtInput\*).

### macro `RT_INPUT_G_BUFFER0`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L111)

(with the comment of the run above)

### macro `RT_INPUT_G_BUFFER1`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L112)

(with the comment of the run above)

### macro `RT_INPUT_G_BUFFER2`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L113)

(with the comment of the run above)

### macro `RT_INPUT_MOTION`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L114)

(with the comment of the run above)

### macro `RT_INPUT_ENVIRONMENT`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L115)

(with the comment of the run above)

### macro `RT_INPUT_INSTANCES`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L116)

(with the comment of the run above)

### macro `RT_INPUT_CLOUDS`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L119)

The main body's cloud layer (RtCommon.hlsli, CloudTransmittance): an equirectangular map,
r its coverage, g the density curve at the shadow's height (ReDefinitionRtClouds.shader).

### macro `RT_INSTANCES_PER_ROW`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L120)

(with the comment of the run above)

### macro `RT_INSTANCE_TERRAIN`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L123)

An instance's flags (Raytracing.h, kRtInstance\*).

### macro `RT_INSTANCE_CUTOUT`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L124)

(with the comment of the run above)

### macro `RT_INSTANCE_SCENERY`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L127)

The space centre's buildings and grounds (RtScenerySource): their materials' untouched
defaults are taken as matt (RtMaterialIntent).

### macro `RT_GROUP_NO_NON_OPAQUE`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L134)

Set by the service in the flags of a group of GPU instances (Raytracing's AddGpuInstancesLocked),
high above the managed side's. They say that the group's cut-out instances do not take
FORCE\_NON\_OPAQUE because their opacity micromaps decide the opaque parts, or switch the
micromaps off (RaytracingOmm.cpp). GpuInstances.hlsl turns them into the instances' flags
and leaves them out of what the passes read.

### macro `RT_GROUP_DISABLE_OMMS`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L135)

(with the comment of the run above)

### macro `RT_GROUP_SERVICE_FLAGS`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L136)

(with the comment of the run above)

### macro `RT_ANY_FRAME`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L138)

(with the comment of the run above)

### macro `RT_MATERIAL_TEXTURE_SIZE`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L139)

(with the comment of the run above)

### macro `RT_MAX_MATERIAL_TEXTURES`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L140)

(with the comment of the run above)

### macro `RT_FP16_MAX`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L146)

The hit distances the signals carry in w (RtCommon.hlsli). A miss is a half float's
largest value, and a reflected ray that met a moon's disc has RT\_DISC\_HIT. In the
water's frame a ray that met the scene has at most RT\_WATER\_HIT\_LIMIT, and one that met
nothing has RT\_WATER\_SKY.

### macro `RT_DISC_HIT`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L147)

(with the comment of the run above)

### macro `RT_WATER_HIT_LIMIT`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L148)

(with the comment of the run above)

### macro `RT_WATER_SKY`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L149)

(with the comment of the run above)

### macro `RT_MESH_DESC_SIZE`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L152)

The structures' sizes in bytes.

### macro `RT_MATERIAL_DESC_SIZE`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L153)

(with the comment of the run above)

### macro `RT_INSTANCE_SIZE`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L154)

(with the comment of the run above)

### macro `RT_GPU_GROUP_SIZE`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L155)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SIZE`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L156)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_SIZE`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L157)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SIZE_FIELD`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L160)

RtFramePacket's fields, by their offset in bytes.

### macro `RT_FRAME_PACKET_MAGIC`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L161)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_FRAME_INDEX`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L162)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_FLAGS`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L163)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_WIDTH`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L164)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_HEIGHT`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L165)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SIGNALS`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L166)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_RESERVED`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L167)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_CLIP_TO_WORLD`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L168)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_WORLD_TO_CLIP`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L169)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_PREV_WORLD_TO_CLIP`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L170)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SUN_DIRECTION`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L171)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SUN_COLOR`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L172)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SKY_COLOR`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L173)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_PARAMS`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L174)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_BODY_SPHERE`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L175)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_AMBIENT`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L176)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_WORLD_TO_VIEW`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L177)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_VIEW_TO_CLIP`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L178)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_CAMERA_DELTA`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L179)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_JITTER`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L180)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_DEPTH_RANGE`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L181)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_LIGHTS`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L182)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_LIGHT_PARAMS`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L183)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_NIGHT_LIGHT`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L184)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_PLANET`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L185)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_LIGHT_SURFACE`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L186)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SEA`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L187)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_CLOUDS`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L188)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_PREV_WORLD_TO_CLIP_FAR`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L189)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_SHADOW_FADE`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L190)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_INPUTS`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L191)

(with the comment of the run above)

### macro `RT_FRAME_PACKET_OUTPUTS`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L192)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_SIZE_FIELD`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L195)

RtReconstructPacket's fields, by their offset in bytes.

### macro `RT_RECONSTRUCT_PACKET_MAGIC`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L196)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_FRAME_INDEX`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L197)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_FLAGS`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L198)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_RENDER_WIDTH`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L199)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_RENDER_HEIGHT`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L200)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_OUTPUT_WIDTH`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L201)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_OUTPUT_HEIGHT`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L202)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_MODE`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L203)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_PRESET`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L204)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_RESERVED0`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L205)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_RESERVED1`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L206)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_CLIP_TO_WORLD`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L207)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_VIEW_TO_CLIP`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L208)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_CLIP_TO_VIEW`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L209)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_CLIP_TO_PREV_CLIP`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L210)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_PREV_CLIP_TO_CLIP`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L211)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_WORLD_TO_VIEW`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L212)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_VIEW_TO_WORLD`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L213)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_JITTER`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L214)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_MOTION_SCALE`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L215)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_UP`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L216)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_RIGHT`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L217)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_FORWARD`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L218)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_NEAR_PLANE`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L219)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_FAR_PLANE`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L220)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_VERTICAL_FOV`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L221)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_RESERVED2`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L222)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_COLOUR`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L223)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_DEPTH`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L224)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_MOTION`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L225)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_G_BUFFER0`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L226)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_G_BUFFER1`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L227)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_G_BUFFER2`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L228)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_SPECULAR`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L229)

(with the comment of the run above)

### macro `RT_RECONSTRUCT_PACKET_OUTPUT`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L230)

(with the comment of the run above)

### macro `RT_CB_CLIP_TO_WORLD`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L235)

cbuffer Frame (RtCommon.hlsli, Raytracing.h RtFrameConstants): each field's register,
16 bytes each, and the registers of the shaders' names within a field;
frameIndex and frameFlags in z and w of RT\_CB\_FRAME\_SIZE's.

### macro `RT_CB_WORLD_TO_CLIP`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L236)

(with the comment of the run above)

### macro `RT_CB_PREV_WORLD_TO_CLIP`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L237)

(with the comment of the run above)

### macro `RT_CB_SUN_DIRECTION`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L238)

(with the comment of the run above)

### macro `RT_CB_SUN_COLOR`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L239)

(with the comment of the run above)

### macro `RT_CB_SKY_COLOR`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L240)

(with the comment of the run above)

### macro `RT_CB_PARAMS`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L241)

(with the comment of the run above)

### macro `RT_CB_PARAMS1`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L242)

(with the comment of the run above)

### macro `RT_CB_BODY_SPHERE`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L243)

(with the comment of the run above)

### macro `RT_CB_AMBIENT`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L244)

(with the comment of the run above)

### macro `RT_CB_AMBIENT_SIDE`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L245)

(with the comment of the run above)

### macro `RT_CB_AMBIENT_DOWN`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L246)

(with the comment of the run above)

### macro `RT_CB_FRAME_SIZE`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L247)

(with the comment of the run above)

### macro `RT_CB_LIGHTS`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L248)

(with the comment of the run above)

### macro `RT_CB_LIGHT_COLOR0`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L249)

(with the comment of the run above)

### macro `RT_CB_LIGHT_DIRECTION1`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L250)

(with the comment of the run above)

### macro `RT_CB_LIGHT_COLOR1`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L251)

(with the comment of the run above)

### macro `RT_CB_LIGHT_PARAMS`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L252)

(with the comment of the run above)

### macro `RT_CB_NIGHT_LIGHT`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L253)

(with the comment of the run above)

### macro `RT_CB_PLANET`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L254)

(with the comment of the run above)

### macro `RT_CB_LIGHT_SURFACE`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L255)

(with the comment of the run above)

### macro `RT_CB_LIGHT_SURFACE1`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L256)

(with the comment of the run above)

### macro `RT_CB_SEA`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L257)

(with the comment of the run above)

### macro `RT_CB_SEA_EAST`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L258)

(with the comment of the run above)

### macro `RT_CB_SEA_NORTH`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L259)

(with the comment of the run above)

### macro `RT_CB_CLOUDS`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L260)

(with the comment of the run above)

### macro `RT_CB_CLOUDS_1`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L261)

(with the comment of the run above)

### macro `RT_CB_CLOUDS_2`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L262)

(with the comment of the run above)

### macro `RT_CB_CLOUDS_3`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L263)

(with the comment of the run above)

### macro `RT_CB_CLOUDS_4`

[line 264](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L264)

(with the comment of the run above)

### macro `RT_CB_CLOUDS_5`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L265)

(with the comment of the run above)

### macro `RT_CB_PREV_WORLD_TO_CLIP_FAR`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L266)

(with the comment of the run above)

### macro `RT_CB_SHADOW_FADE`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L267)

(with the comment of the run above)

### macro `RT_CB_SHADOW_FADE1`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L268)

(with the comment of the run above)

### macro `RT_CB_SHADOW_FADE2`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L269)

(with the comment of the run above)

### macro `RT_CB_CACHE_TILE`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L273)

The radiance cache's (RadianceCache.hlsli), the proxy's own: its anchor's tile and the
frame it counts, the anchor within the tile and the cells' angle, its parameters, its
sizes.

### macro `RT_CB_CACHE_OFFSET`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L274)

(with the comment of the run above)

### macro `RT_CB_CACHE_PARAMS`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L275)

(with the comment of the run above)

### macro `RT_CB_CACHE_SIZES`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L276)

(with the comment of the run above)

### macro `RT_CB_REGISTERS`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/Shaders/RtContract.h#L277)

(with the comment of the run above)

