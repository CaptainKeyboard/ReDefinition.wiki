# src/DxgiProxy/Raytracing.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h)

### variable `redefinition::kRtMeshMagic`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L46)

The values and layouts the managed side and the shaders share are the contract's
(RaytracingShaders/RtContract.h); the static\_asserts below hold the structures to it.

### variable `redefinition::kRtMaterialMagic`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L47)

(with the comment of the run above)

### variable `redefinition::kRtFrameMagic`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L48)

(with the comment of the run above)

### variable `redefinition::kRtMaxTextures`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L50)

(with the comment of the run above)

### struct `redefinition::RtMeshDesc`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L56)

A mesh: vertexCount positions (three floats each), normals (three) and
texture coordinates (two) or null, vertex colours (RGBA, a byte each, as
Unity's Color32) or null for white, and indexCount indices, three per
triangle.

### field `redefinition::RtMeshDesc::size`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L60)

sizeof and kRtMeshMagic, checked against the mod's layout; the managed side's id for
the mesh; the counts, then the arrays the comment above names, copied at once (SetMesh).

### field `redefinition::RtMeshDesc::magic`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L61)

(with the comment of the run above)

### field `redefinition::RtMeshDesc::mesh`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L62)

(with the comment of the run above)

### field `redefinition::RtMeshDesc::vertexCount`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L63)

(with the comment of the run above)

### field `redefinition::RtMeshDesc::indexCount`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L64)

(with the comment of the run above)

### field `redefinition::RtMeshDesc::flags`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L65)

reserved

### field `redefinition::RtMeshDesc::positions`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L66)

(with the comment of the run above)

### field `redefinition::RtMeshDesc::normals`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L67)

(with the comment of the run above)

### field `redefinition::RtMeshDesc::uvs`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L68)

(with the comment of the run above)

### field `redefinition::RtMeshDesc::indices`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L69)

(with the comment of the run above)

### field `redefinition::RtMeshDesc::colors`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L70)

(with the comment of the run above)

### struct `redefinition::RtMaterialDesc`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L77)

A material: linear albedo, and in w the alpha below which its texture cuts the
surface out (0 for none); specular colour, smoothness as Unity's standard
shading takes it, emitted radiance, and the layer of the material texture array
(-1: none).

### field `redefinition::RtMaterialDesc::size`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L81)

sizeof and kRtMaterialMagic, checked against the mod's layout; the managed side's id
for the material.

### field `redefinition::RtMaterialDesc::magic`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L82)

(with the comment of the run above)

### field `redefinition::RtMaterialDesc::material`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L83)

(with the comment of the run above)

### field `redefinition::RtMaterialDesc::flags`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L84)

how its shine is meant: RT\_SURFACE\_\*

### field `redefinition::RtMaterialDesc::albedo`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L85)

(with the comment of the run above)

### field `redefinition::RtMaterialDesc::specular`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L86)

(with the comment of the run above)

### field `redefinition::RtMaterialDesc::smoothness`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L87)

(with the comment of the run above)

### field `redefinition::RtMaterialDesc::emission`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L88)

(with the comment of the run above)

### field `redefinition::RtMaterialDesc::texture`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L89)

(with the comment of the run above)

### field `redefinition::RtMaterialDesc::vertexColour`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L93)

Where vertexColour &gt; 0, the albedo is in Unity's colour space and the vertex
colour times this is added to it at each hit, the sum taken to linear as
Unity's colours are (Parallax's terrain: RtTerrainColour); no texture then.

### field `redefinition::RtMaterialDesc::glossDivisor`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L97)

RT\_SURFACE\_LEGACY and UNITY\_LEGACY: what the G-buffer's smoothness, or its
specular colour, is divided by for the gloss; and the gloss where no G-buffer
gives it.

### field `redefinition::RtMaterialDesc::glossMean`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L98)

(with the comment of the run above)

### field `redefinition::RtMaterialDesc::diffuseShare`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L101)

What of the frame's colour the forward light keeps as diffuse, as Deferred's
shading would (RtDeferredLook); 0 for all of it.

### field `redefinition::RtMaterialDesc::highlight`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L107)

The sun's highlight the material's shader draws by itself, in Unity's colour
space, which the forward light takes out of the frame's colour before it relights
it (RtForwardHighlight): the specular colour, and the shape -- above 0 a legacy
Blinn-Phong exponent, otherwise minus the standard shader's smoothness. All 0
for none.

### struct `redefinition::RtInstance`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L113)

One instance of a mesh this frame: a 3x4 transform, rows first, from the
mesh into camera-relative space; its material; the ray mask (bits 0-7) and
flags (kRtInstance\*).

### field `redefinition::RtInstance::transform`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L116)

The transform, the mesh's and the material's ids as handed over, the mask and flags.

### field `redefinition::RtInstance::mesh`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L117)

(with the comment of the run above)

### field `redefinition::RtInstance::material`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L118)

(with the comment of the run above)

### field `redefinition::RtInstance::mask`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L119)

(with the comment of the run above)

### field `redefinition::RtInstance::flags`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L120)

kRtInstance\*

### variable `redefinition::kRtInstanceTerrain`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L125)

Terrain, which the passes pass through for the first metre from a pixel's surface:
Parallax displaces the drawn terrain on the GPU, off the mesh the rays see.

### variable `redefinition::kRtInstanceCutout`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L127)

Set by the service for an instance whose material is cut out.

### variable `redefinition::kRtInstanceScenery`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L130)

The space centre's buildings and grounds, whose materials' defaults are taken as matt
(RT\_INSTANCE\_SCENERY, RtContract.h).

### struct `redefinition::RtGpuInstanceGroup`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L135)

A run of instances the GPU made, in the frame's t7: mesh and material as the
managed side handed them over, where the run starts in t7 and how long it is, the
ray mask and flags each of its instances takes.

### field `redefinition::RtGpuInstanceGroup::mesh`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L138)

As the comment above says, in its order; reserved pads the group to 32 bytes.

### field `redefinition::RtGpuInstanceGroup::material`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L139)

(with the comment of the run above)

### field `redefinition::RtGpuInstanceGroup::first`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L140)

(with the comment of the run above)

### field `redefinition::RtGpuInstanceGroup::count`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L141)

(with the comment of the run above)

### field `redefinition::RtGpuInstanceGroup::mask`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L142)

(with the comment of the run above)

### field `redefinition::RtGpuInstanceGroup::flags`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L143)

(with the comment of the run above)

### field `redefinition::RtGpuInstanceGroup::reserved`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L144)

(with the comment of the run above)

### variable `redefinition::kRtFrameSameFrame`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L150)

The frame's flags.
The results are copied back before the event returns, whatever the flags; the mod
still sets this bit, and it is accepted without effect.

### variable `redefinition::kRtFrameReset`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L151)

the history is not this camera's: start afresh

### variable `redefinition::kRtFrameDenoise`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L152)

the signals through ReDefinition's denoiser

### variable `redefinition::kRtFrameMotionVectors`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L153)

t5 holds motion: the previous uv is uv - motion.xy

### variable `redefinition::kRtFrameGuides`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L154)

DLSS Ray Reconstruction's guides from this frame's surfaces

### variable `redefinition::kRtFrameExtra`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L157)

A further trace of a frame already traced (the ocean's reflections): it leaves the
frame's Ray Reconstruction guides and the frame count as they are.

### variable `redefinition::kRtFrameWater`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L162)

The surface is water (Scatterer's ocean): its reflected rays stay above the
horizon; where they meet nothing, the reflections hold only the sun's and the
moons' discs mirrored by the waves, not single rays meeting them, and 65000 in w
(RtCommon.hlsli, BodiesMirroredAt).

### variable `redefinition::kRtFrameWaterNormals`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L166)

With kRtFrameWater, for the light probe: the water's normal with ReDefinition's waves
in place of its reflections (n \* 0.5 + 0.5; on Scatterer's ocean its ripples on the
level sea), to check that the waves stay on the water.

### variable `redefinition::kRtFrameLegacySmoothness`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L169)

The G-buffer's smoothness is Deferred's from KSP's legacy part shaders: taken as
their highlight (RtCommon.hlsli, LegacySmoothness). The game's; not a test's.

### variable `redefinition::kRtFrameSurfaceIntent`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L172)

The surfaces' shine as their materials mean it, found per pixel by the sun's pass and
written to u5 and u6 for the later passes and for Unity (RtCommon.hlsli, SurfaceIntent).

### variable `redefinition::kRtSignalSunVisibility`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L175)

The signals a frame traces; each writes its output slot.

### variable `redefinition::kRtSignalAmbientOcclusion`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L176)

u3: the share of the sky a point sees

### variable `redefinition::kRtSignalDiffuse`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L177)

u1: diffuse light arriving, and the hit distance

### variable `redefinition::kRtSignalSpecular`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L178)

u2: light from the specular lobe, and the hit distance

### variable `redefinition::kRtSignalForwardLight`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L179)

u4: the light to add to a forward-rendered frame

### variable `redefinition::kRtSignalPrimaryCheck`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L180)

u7: the camera ray's hit distance against the depth's

### struct `redefinition::RtDenoisedSignal`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L186)

The signals the denoiser filters: the output slot each writes, its place among
the denoiser's textures, and its kind, 0 a scalar (the sun's visibility, the
occlusion), 1 a colour (the diffuse light), 2 a colour that moves with the view
(the reflections), whose history and filter smooth surfaces shorten.

### field `redefinition::RtDenoisedSignal::signal`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L189)

The signal's bit (kRtSignal\*), its output slot, its place, its kind (0, 1 or 2).

### field `redefinition::RtDenoisedSignal::output`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L190)

(with the comment of the run above)

### field `redefinition::RtDenoisedSignal::index`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L191)

(with the comment of the run above)

### field `redefinition::RtDenoisedSignal::kind`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L192)

(with the comment of the run above)

### variable `redefinition::kRtDenoisedSignals`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L195)

How many signals the denoiser filters, and each one's entry, by its place.

### variable `redefinition::kRtDenoisedSignals(#2)`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L196)

(with the comment of the run above)

### function `redefinition::RtDenoisedFor(uint32_t signal)`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L203)

The entry of a signal the denoiser filters.

### variable `redefinition::kRtInputDepth`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L214)

The inputs, by slot: t1 depth as Direct3D's clip-space z (R32\_FLOAT), t2-t4 the
G-buffer in Unity's layout (albedo and occlusion, specular and smoothness, the
world normal as n \* 0.5 + 0.5), t5 motion vectors.

### variable `redefinition::kRtInputGBuffer0`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L215)

(with the comment of the run above)

### variable `redefinition::kRtInputGBuffer1`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L216)

(with the comment of the run above)

### variable `redefinition::kRtInputGBuffer2`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L217)

(with the comment of the run above)

### variable `redefinition::kRtInputMotion`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L218)

(with the comment of the run above)

### variable `redefinition::kRtInputEnvironment`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L219)

t6: the sky as a latitude-longitude image

### variable `redefinition::kRtInputInstances`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L224)

t7: instances the GPU made (Parallax's scatter), camera-relative, as
R32G32B32A32\_FLOAT: each the three rows of its transform in three texels side by
side, kRtInstancesPerRow to a texture row; all zero for none. The frame's
RtGpuInstanceGroup list says which mesh and material each run of them is.

### variable `redefinition::kRtInstancesPerRow`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L225)

(with the comment of the run above)

### variable `redefinition::kRtAnyFrame`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L228)

A frame's instances and groups set for every frame that has none of its own.

### variable `redefinition::kRtMaterialTextureSize`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L233)

The material textures: small copies of each material's main texture, in one
array of kRtMaterialTextureSize square RGBA8 layers, sRGB; at most as many layers
as a Direct3D 12 texture array holds (D3D12\_REQ\_TEXTURE2D\_ARRAY\_AXIS\_DIMENSION).

### variable `redefinition::kRtConstantsSize`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L235)

The bytes of a slot's constant buffer (cbuffer Frame, RtCommon.hlsli).

### struct `redefinition::RtFrameConstants`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L238)

cbuffer Frame as the shaders read it (RtCommon.hlsli), field for field.

### field `redefinition::RtFrameConstants::clipToWorld`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L242)

The packet's fields of the same names (RtFramePacket, WriteConstantsLocked), with the
size, the frame's index and its flags, to which the service adds its own (RT\_FLAG\_\*).

### field `redefinition::RtFrameConstants::worldToClip`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L243)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::prevWorldToClip`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L244)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::sunDirection`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L245)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::sunColor`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L246)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::skyColor`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L247)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::params`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L248)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::bodySphere`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L249)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::ambient`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L250)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::frameSize`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L251)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::frameIndex`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L252)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::frameFlags`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L253)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::lights`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L254)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::lightParams`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L255)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::nightLight`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L256)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::planet`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L257)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::lightSurface`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L258)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::sea`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L259)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::clouds`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L260)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::prevWorldToClipFar`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L261)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::shadowFade`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L262)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::cacheTile`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L265)

The radiance cache's (RaytracingCache.cpp): the anchor's tile and the frame, the
anchor within its tile and the cells' angle, its parameters, its sizes.

### field `redefinition::RtFrameConstants::cacheOffset`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L266)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::cacheParams`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L267)

(with the comment of the run above)

### field `redefinition::RtFrameConstants::cacheSizes`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L268)

(with the comment of the run above)

### variable `redefinition::kRtMaxMaterialTextures`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L302)

The most layers the material textures take, a texture array's limit; a material's
texture is a layer below it (SetMaterial, SetMaterialTexture).

### variable `redefinition::kRtPassTimings`

[line 307](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L307)

The number of passes whose GPU time KspRtPassTimings reports, in signal bit order;
the denoiser's time in place kRtPassDenoiser, which no signal has, the radiance
cache's resolve in place kRtPassCache, which none has either.

### variable `redefinition::kRtPassDenoiser`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L308)

(with the comment of the run above)

### variable `redefinition::kRtPassCache`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L309)

(with the comment of the run above)

### struct `redefinition::RtFramePacket`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L314)

Event 30: a frame. Matrices rows first, for column vectors: clip = worldToClip \*
(camera-relative position, 1). Clip y is +1 at the texture's first row, as
Direct3D has it.

### field `redefinition::RtFramePacket::size`

[line 319](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L319)

sizeof and kRtFrameMagic, checked against the mod's layout; the frame's index, which
its instances were handed over for, and its flags (kRtFrame\*); the size in pixels; the
signals to trace (kRtSignal\*); then the camera's matrices.

### field `redefinition::RtFramePacket::magic`

[line 320](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L320)

(with the comment of the run above)

### field `redefinition::RtFramePacket::frameIndex`

[line 321](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L321)

(with the comment of the run above)

### field `redefinition::RtFramePacket::flags`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L322)

(with the comment of the run above)

### field `redefinition::RtFramePacket::width`

[line 323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L323)

(with the comment of the run above)

### field `redefinition::RtFramePacket::height`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L324)

(with the comment of the run above)

### field `redefinition::RtFramePacket::signals`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L325)

(with the comment of the run above)

### field `redefinition::RtFramePacket::reserved`

[line 326](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L326)

(with the comment of the run above)

### field `redefinition::RtFramePacket::clipToWorld`

[line 327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L327)

(with the comment of the run above)

### field `redefinition::RtFramePacket::worldToClip`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L328)

(with the comment of the run above)

### field `redefinition::RtFramePacket::prevWorldToClip`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L329)

(with the comment of the run above)

### field `redefinition::RtFramePacket::sunDirection`

[line 330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L330)

towards the sun; w: its angular radius in radians

### field `redefinition::RtFramePacket::sunColor`

[line 331](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L331)

the sun's radiance at the scene, linear rgb

### field `redefinition::RtFramePacket::skyColor`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L332)

the sky's radiance where no environment is given

### field `redefinition::RtFramePacket::params`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L333)

(with the comment of the run above)

### field `redefinition::RtFramePacket::bodySphere`

[line 334](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L334)

the main body: centre relative to the camera, radius; radius 0 for none

### field `redefinition::RtFramePacket::ambient`

[line 335](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L335)

Unity's ambient light, which its shading added already, linear: facing up

### field `redefinition::RtFramePacket::worldToView`

[line 341](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L341)

(rgb, w 1 where Unity shades in gamma space), sideways, down
The camera as AMD FSR Ray Regeneration takes it: matrices for row vectors, rows
first, the view looking down +z and camera-relative, the projection without
the jitter; the previous position minus this one in this frame's world; the
jitter in pixels; the near and far planes.

### field `redefinition::RtFramePacket::viewToClip`

[line 342](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L342)

(with the comment of the run above)

### field `redefinition::RtFramePacket::cameraDelta`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L343)

(with the comment of the run above)

### field `redefinition::RtFramePacket::jitter`

[line 344](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L344)

(with the comment of the run above)

### field `redefinition::RtFramePacket::depthRange`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L345)

(with the comment of the run above)

### field `redefinition::RtFramePacket::lights`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L350)

Up to two bodies lit by the sun, each a light of the size of its disc
(RtReflectors): towards it with its angular radius in w, then its radiance at
the scene, linear rgb, with in w how far its shadow ray goes, to the body's
surface.

### field `redefinition::RtFramePacket::lightParams`

[line 357](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L357)

x: how many of lights are used; y: 1 where the colours Unity hands over -- the
G-buffer's albedo, the sun's and the sky's colour, the environment -- are
gamma-space values, which the light transport takes as linear first; z: how
strongly water mirrors the sun's disc (kRtFrameWater), 1 as it is; w: 1 where
the main body's sea is KSP's own, which the specular signal takes as water by
its level.

### field `redefinition::RtFramePacket::nightLight`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L361)

The least diffuse light the forward light gives a point, as Unity's colours
are (rgb): KSP's flat ambient light (RenderSettings.ambientLight, which
Deferred's lighting takes too) times the player's share of it.

### field `redefinition::RtFramePacket::planet`

[line 365](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L365)

The main body's albedo, linear rgb: a ray that misses the scene and meets the
body's sphere (bodySphere) takes the sun's and the moons' light on the
sphere there times this, in place of the sky.

### field `redefinition::RtFramePacket::lightSurface`

[line 368](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L368)

Per light (lights): its surface lit by the star, linear rgb -- its albedo times
the star's colour --, for a reflected ray that meets its disc.

### field `redefinition::RtFramePacket::sea`

[line 372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L372)

The sea's frame, fixed to the main body, for the waves (RtCommon.hlsli,
MakeSeaFrame): a point on the sea relative to the camera, and its east and north;
all 0 for none.

### field `redefinition::RtFramePacket::clouds`

[line 379](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L379)

The main body's cloud layer, where a mod draws one (EVE; RtKsp, RtEveClouds),
with RT\_INPUT\_CLOUDS: rows 0-2 the camera-relative world to the layer's map,
affine (the rotated planet's frame); then the shadow's sphere radius, the layer's
inner and outer radii, 1 where it is there; the shadow's strength, the coverage's
time fade, the fade of the whole, the density's time fade; the shadow's colour
(rgb) and the cloud's brightness (w). All 0 for none.

### field `redefinition::RtFramePacket::prevWorldToClipFar`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L384)

prevWorldToClip for what the bodies carry -- the terrain, the scenery, the
sea --, which a floating origin shift under Krakensbane moves by more than the
camera and the vessels near it (offset + nonFrame, SharedFrame.BodyShift): the
denoiser's history takes whichever of the two finds the surface it had.

### field `redefinition::RtFramePacket::shadowFade`

[line 395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L395)

How Unity fades the sun's realtime shadow out towards its shadow distance in
forward rendering (AutoLight.cginc, UnityComputeForwardShadows), after the
screen-space shadows the raytraced sun visibility goes into, for the forward
light's estimate of what Unity shaded with: the fade's centre relative to the
camera and its type (unity\_ShadowFadeCenterAndType: 1 for the distance from the
centre, 0 for the view depth), then its scale and bias (\_LightShadowData.zw).
All 0 for none. After them how far Parallax draws its grass about the camera and
the light a meadow keeps from its ground; then the point its grass about the
vessel is drawn about, relative to the camera, and how far (RtCommon.hlsli,
MeadowShade).

### field `redefinition::RtFramePacket::kRtMaxTextures`

[line 398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L398)

Unity's textures as ID3D11Resource: the inputs, read as t1-t8 (by kRtInput\*), and the
outputs, written as u0-u7 (by RT\_OUTPUT\_\*); null for none.

### field `redefinition::RtFramePacket::kRtMaxTextures(#2)`

[line 399](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L399)

(with the comment of the run above)

### variable `redefinition::kRtReconstructMagic`

[line 403](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L403)

What RtReconstructPacket's magic holds, checked against the mod's layout.

### struct `redefinition::RtReconstructPacket`

[line 413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L413)

Event 31: a frame for DLSS Ray Reconstruction, in place of DLSS Super Resolution.
The guides come from the raytraced frame of the same frameIndex where it had
kRtFrameGuides, which needs no G-buffer; otherwise from gbuffer0-2 and specular.
clipToWorld as RtFramePacket has it, for the guides; the other matrices as
Streamline takes them (sl::Constants, DLSSDOptions), without jitter; the
jitter in pixels and the motion vector scale as Streamline's constants say.
mode is sl::DLSSMode's value, preset sl::DLSSDPreset's. flags: kRtFrameReset, and
kRtFrameLegacySmoothness as the raytraced frame had it, for guides from gbuffer1.

### field `redefinition::RtReconstructPacket::size`

[line 417](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L417)

sizeof and kRtReconstructMagic; the frame's index and flags; the render and the
output size; the mode and preset; then the camera as the comment above says.

### field `redefinition::RtReconstructPacket::magic`

[line 418](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L418)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::frameIndex`

[line 419](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L419)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::flags`

[line 420](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L420)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::renderWidth`

[line 421](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L421)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::renderHeight`

[line 422](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L422)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::outputWidth`

[line 423](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L423)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::outputHeight`

[line 424](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L424)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::mode`

[line 425](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L425)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::preset`

[line 426](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L426)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::reserved`

[line 427](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L427)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::clipToWorld`

[line 428](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L428)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::viewToClip`

[line 429](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L429)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::clipToView`

[line 430](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L430)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::clipToPrevClip`

[line 431](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L431)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::prevClipToClip`

[line 432](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L432)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::worldToView`

[line 433](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L433)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::viewToWorld`

[line 434](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L434)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::jitter`

[line 435](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L435)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::motionScale`

[line 436](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L436)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::up`

[line 437](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L437)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::right`

[line 438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L438)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::forward`

[line 439](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L439)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::nearPlane`

[line 440](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L440)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::farPlane`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L441)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::verticalFov`

[line 442](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L442)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::reserved2`

[line 443](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L443)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::colour`

[line 444](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L444)

the noisy frame, HDR, at the render size

### field `redefinition::RtReconstructPacket::depth`

[line 445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L445)

R32\_FLOAT, Direct3D's clip-space z, reversed

### field `redefinition::RtReconstructPacket::motion`

[line 446](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L446)

RG16\_FLOAT

### field `redefinition::RtReconstructPacket::gbuffer0`

[line 447](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L447)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::gbuffer1`

[line 448](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L448)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::gbuffer2`

[line 449](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L449)

(with the comment of the run above)

### field `redefinition::RtReconstructPacket::specular`

[line 450](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L450)

the reflections' output, the hit distance in w

### field `redefinition::RtReconstructPacket::output`

[line 451](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L451)

at the output size

### class `redefinition::Raytracing`

[line 534](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L534)

The service, one for the process (Get): what the managed side hands over, the device's
objects, the meshes' structures, and each frame's trace, denoising and copies back.

### function `redefinition::Raytracing::Get`

[line 537](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L537)

(undocumented)

### function `redefinition::Raytracing::Attach(const void * owner ,ID3D11Device5 * device11 ,ID3D11DeviceContext4 * context11 ,ID3D12Device * device12 ,ID3D12CommandQueue * queue)`

[line 542](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L542)

The swapchain proxy's devices and queue, from the swapchain that owns them: what the
service held before let go of, the raytracing tier checked and the shaders loaded,
and a queue of its own made where rtOwnQueue asks for it.

### function `redefinition::Raytracing::Detach(const void * owner)`

[line 546](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L546)

The owner's swapchain going: everything made on its devices let go of; another
owner's call is ignored.

### function `redefinition::Raytracing::Available(char * buffer ,int size)`

[line 549](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L549)

1 ready, 0 no device yet, -1 not possible here; the text says why.

### function `redefinition::Raytracing::SetMesh(const RtMeshDesc * desc)`

[line 552](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L552)

From the main thread; the data is copied before they return.

### function `redefinition::Raytracing::ReleaseMesh(int32_t mesh)`

[line 554](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L554)

The mesh of that id dropped from the hand-over and released by the next frame.

### function `redefinition::Raytracing::SetMaterial(const RtMaterialDesc * desc)`

[line 557](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L557)

A material handed over, replacing the one of its id; 0 where its layout or its
texture layer is rejected.

### function `redefinition::Raytracing::ReleaseMaterial(int32_t material)`

[line 559](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L559)

The material of that id forgotten by the next frame.

### function `redefinition::Raytracing::SetInstances(const RtInstance * instances ,int count ,uint32_t frameIndex)`

[line 562](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L562)

A frame's instances and GPU instance groups, taken by the frame of that index
(RtFramePacket's frameIndex); a frame without its own takes the newest.

### function `redefinition::Raytracing::SetGpuGroups(const RtGpuInstanceGroup * groups ,int count ,uint32_t frameIndex)`

[line 564](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L564)

The GPU instance groups of a frame, as SetInstances takes its instances.

### function `redefinition::Raytracing::SetMaterialTexture(int layer ,const uint8_t * pixels ,int size)`

[line 566](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L566)

A layer of the material textures: size by size pixels, RGBA8, rows from the top.

### function `redefinition::Raytracing::OnFrame(const void * data)`

[line 569](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L569)

From the render thread.

### function `redefinition::Raytracing::OnReconstruct(const void * data)`

[line 572](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L572)

Render event 31: an RtReconstructPacket's frame through DLSS Ray Reconstruction
(RaytracingReconstruct.cpp), by Streamline or NGX as rrPath chooses.

### function `redefinition::Raytracing::OnReconstructRelease`

[line 575](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L575)

Ray Reconstruction no longer used by the mod: Streamline's resources for it,
or NGX's feature, freed (OnReconstructRelease, render event 32).

### function `redefinition::Raytracing::OnRelease`

[line 578](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L578)

Raytracing no longer used by the mod (render event 33): what is made per frame
size, the shared copies of Unity's textures and the meshes it released go.

### function `redefinition::Raytracing::ReconstructionAvailable(char * buffer ,int size)`

[line 582](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L582)

Whether DLSS Ray Reconstruction runs: 1 yes, 0 no, the reason in buffer --
through Streamline or through NGX (rrPath, RaytracingReconstruct.cpp).

### function `redefinition::Raytracing::ReconstructedFrames`

[line 584](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L584)

The frames Ray Reconstruction has evaluated since the proxy loaded.

### function `redefinition::Raytracing::Status(char * buffer ,int size)`

[line 589](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L589)

A line for the log: a removed device's reason first, then the counts, timings and
memory of the latest frames and the last problem. Returns the generation. Not under
the service's mutex, which the render thread holds through its waits.

### function `redefinition::Raytracing::HandOverFor(uint32_t managedGeneration)`

[line 593](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L593)

From the main thread, before it hands anything over: the generation (Status) its
ids are of. What it hands over for another than the service's own is dropped.

### function `redefinition::Raytracing::Generation`

[line 596](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L596)

The count of devices let go of (generation), without a lock.

### function `redefinition::Raytracing::Timings(float & build ,float & trace)`

[line 599](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L599)

What the last frame took on the GPU, in milliseconds: building, tracing.

### function `redefinition::Raytracing::PassTimings(float * out ,int count)`

[line 602](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L602)

Each pass's time, by signal bit, the denoiser's at kRtPassDenoiser; 0 for a pass
that did not run.

### function `redefinition::Raytracing::Raytracing`

[line 606](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L606)

Made only by Get.

### struct `redefinition::Raytracing::PendingMesh`

[line 609](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L609)

A mesh handed over and not yet built: SetMesh's copy of its data.

### field `redefinition::Raytracing::PendingMesh::positions`

[line 612](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L612)

Three floats a vertex; its attributes; three indices a triangle; the vertices.

### field `redefinition::Raytracing::PendingMesh::attributes`

[line 613](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L613)

normal xyz, uv xy, the colour's four bytes: six floats a vertex

### field `redefinition::Raytracing::PendingMesh::indices`

[line 614](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L614)

(with the comment of the run above)

### field `redefinition::Raytracing::PendingMesh::vertexCount`

[line 615](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L615)

(with the comment of the run above)

### field `redefinition::Raytracing::PendingMesh::indexHash`

[line 618](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L618)

The indices' FNV-1a hash, an index at a time, for whether a mesh handed over again keeps its
triangles (RefitMeshLocked).

### field `redefinition::Raytracing::PendingMesh::failures`

[line 620](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L620)

Frames its build failed in; at kMeshAttempts it is dropped.

### field `redefinition::Raytracing::kMeshAttempts`

[line 623](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L623)

The frames a pending mesh's build may fail in before it is dropped.

### struct `redefinition::Raytracing::Mesh`

[line 626](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L626)

A mesh on the device: its geometry, its bottom-level structure and its descriptor slot.

### field `redefinition::Raytracing::Mesh::positions`

[line 630](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L630)

Its vertices, attributes and indices in buffers of their own, or in a range
of the geometry pool (Config.h, rtBlasPool); where each lies, either way.

### field `redefinition::Raytracing::Mesh::attributes`

[line 631](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L631)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::indices`

[line 632](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L632)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::geometry`

[line 633](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L633)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::positionsBuffer`

[line 634](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L634)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::attributesBuffer`

[line 635](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L635)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::indicesBuffer`

[line 636](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L636)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::positionsOffset`

[line 637](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L637)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::attributesOffset`

[line 638](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L638)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::indicesOffset`

[line 639](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L639)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::geometryBytes`

[line 640](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L640)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::blas`

[line 641](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L641)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::updateScratch`

[line 644](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L644)

Where the mesh was handed over again with the same triangles: its structure
built to be updated, and the scratch its updates take.

### field `redefinition::Raytracing::Mesh::slot`

[line 645](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L645)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::built`

[line 646](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L646)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::updatable`

[line 647](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L647)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::vertexCount`

[line 648](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L648)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::indexCount`

[line 649](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L649)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::indexHash`

[line 650](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L650)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::refine`

[line 653](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L653)

Its structure on the way to its final form (rtBlasCompaction): kRefine\*; and
a number for the structure it has now, new with every one.

### field `redefinition::Raytracing::Mesh::blasSerial`

[line 654](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L654)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::clasBatch`

[line 657](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L657)

rtMegaGeometry: the batch of CLAS its cluster BLAS is built of, 0 for none
(BlasMemory::clasBatches).

### field `redefinition::Raytracing::Mesh::id`

[line 659](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L659)

The id it was handed over under.

### field `redefinition::Raytracing::Mesh::ommSet`

[line 663](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L663)

Opacity micromaps (RaytracingOmm.cpp): the set its structure is built with, 0 for
none, and the texture layer and the coverage's hash it was baked for; whether its
texture coordinates are kept for baking, and whether a bake is asked for.

### field `redefinition::Raytracing::Mesh::ommLayer`

[line 664](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L664)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::ommAlphaHash`

[line 665](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L665)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::ommSource`

[line 666](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L666)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::ommAsked`

[line 667](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L667)

(with the comment of the run above)

### field `redefinition::Raytracing::Mesh::ommCheckedAt`

[line 670](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L670)

The count of changes of any texture's coverage (OmmMemory::alphaChanges) when its
set was last found to fit.

### field `redefinition::Raytracing::kRefineNone`

[line 673](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L673)

Mesh::refine: the structure in its final form (kRefineNone), or one of the steps before.

### field `redefinition::Raytracing::kRefineRebuild`

[line 674](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L674)

built PREFER\_FAST\_BUILD, to be rebuilt

### field `redefinition::Raytracing::kRefineCompact`

[line 675](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L675)

built with ALLOW\_COMPACTION, its size asked for

### struct `redefinition::Raytracing::MaterialData`

[line 679](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L679)

A material as the shaders read it (MaterialData, RtCommon.hlsli), in the slot's
materials buffer; made from RtMaterialDesc by SetMaterial.

### field `redefinition::Raytracing::MaterialData::albedo`

[line 682](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L682)

As RtMaterialDesc has them; texture -1 where the vertex colour takes its place.

### field `redefinition::Raytracing::MaterialData::specular`

[line 683](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L683)

(with the comment of the run above)

### field `redefinition::Raytracing::MaterialData::smoothness`

[line 684](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L684)

(with the comment of the run above)

### field `redefinition::Raytracing::MaterialData::emission`

[line 685](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L685)

(with the comment of the run above)

### field `redefinition::Raytracing::MaterialData::texture`

[line 686](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L686)

(with the comment of the run above)

### field `redefinition::Raytracing::MaterialData::vertexColour`

[line 689](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L689)

The vertex colour's factor, the RT\_SURFACE\_\* flags as a float, the gloss divisor
and the gloss mean (RtMaterialDesc).

### field `redefinition::Raytracing::MaterialData::look`

[line 691](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L691)

x: the diffuse share (RtMaterialDesc), 1 where none was given.

### field `redefinition::Raytracing::MaterialData::highlight`

[line 693](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L693)

The highlight the material's shader draws (RtMaterialDesc).

### struct `redefinition::Raytracing::InstanceData`

[line 698](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L698)

Per instance of the scene, by its InstanceID, as the shaders read it (InstanceData,
RtCommon.hlsli).

### field `redefinition::Raytracing::InstanceData::meshSlot`

[line 702](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L702)

The mesh's descriptor slot, the material's index among the frame's (0 the grey of
an unknown one), the instance's flags with kRtInstanceCutout, padding.

### field `redefinition::Raytracing::InstanceData::material`

[line 703](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L703)

(with the comment of the run above)

### field `redefinition::Raytracing::InstanceData::flags`

[line 704](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L704)

(with the comment of the run above)

### field `redefinition::Raytracing::InstanceData::pad`

[line 705](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L705)

(with the comment of the run above)

### field `redefinition::Raytracing::InstanceData::normalRows`

[line 706](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L706)

the inverse transpose of the transform's 3x3, rows first, padded

### struct `redefinition::Raytracing::Shared`

[line 710](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L710)

A copy of one of Unity's textures that both devices see (SharedForLocked).

### field `redefinition::Raytracing::Shared::texture`

[line 714](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L714)

The copy; when a frame last took it (GetTickCount64), for its eviction; the
fence value of the last list that used it.

### field `redefinition::Raytracing::Shared::lastUse`

[line 715](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L715)

(with the comment of the run above)

### field `redefinition::Raytracing::Shared::lastFence`

[line 716](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L716)

(with the comment of the run above)

### struct `redefinition::Raytracing::DenoiseTarget`

[line 720](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L720)

A texture of the denoiser's own, with the state it is in.

### field `redefinition::Raytracing::DenoiseTarget::resource`

[line 723](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L723)

The texture, the state it is in now, and the format it was made in.

### field `redefinition::Raytracing::DenoiseTarget::state`

[line 724](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L724)

(with the comment of the run above)

### field `redefinition::Raytracing::DenoiseTarget::format`

[line 725](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L725)

(with the comment of the run above)

### function `redefinition::Raytracing::DenoiseTarget::Create(ID3D12Device * device ,UINT width ,UINT height ,DXGI_FORMAT format)`

[line 728](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L728)

Made anew at this size and format, writable, in UNORDERED\_ACCESS; false where the
device would not make it.

### struct `redefinition::Raytracing::GuideTargets`

[line 732](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L732)

The guides DLSS Ray Reconstruction takes (RaytracingShaders/Reconstruct.hlsl).

### field `redefinition::Raytracing::GuideTargets::albedo`

[line 735](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L735)

The four guides and the size they were made at (EnsureGuidesLocked).

### field `redefinition::Raytracing::GuideTargets::specularAlbedo`

[line 736](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L736)

(with the comment of the run above)

### field `redefinition::Raytracing::GuideTargets::normalRoughness`

[line 737](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L737)

(with the comment of the run above)

### field `redefinition::Raytracing::GuideTargets::hitDistance`

[line 738](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L738)

(with the comment of the run above)

### field `redefinition::Raytracing::GuideTargets::width`

[line 739](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L739)

(with the comment of the run above)

### field `redefinition::Raytracing::GuideTargets::height`

[line 740](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L740)

(with the comment of the run above)

### field `redefinition::Raytracing::GuideTargets::fromFrame`

[line 742](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L742)

The raytraced frame that wrote them, where one did.

### field `redefinition::Raytracing::GuideTargets::frame`

[line 743](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L743)

(with the comment of the run above)

### struct `redefinition::Raytracing::View`

[line 747](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L747)

A texture a pass reads or writes: a resource and the format to view it in.

### field `redefinition::Raytracing::View::resource`

[line 750](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L750)

Null for an empty view; the format the view is made in.

### field `redefinition::Raytracing::View::format`

[line 751](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L751)

(with the comment of the run above)

### function `redefinition::Raytracing::Of(const DenoiseTarget * target)`

[line 754](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L754)

The view of a denoiser's texture, an empty one for null.

### function `redefinition::Raytracing::Of(const Shared * shared)`

[line 759](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L759)

The view of a shared copy's Direct3D 12 side, an empty one for null.

### struct `redefinition::Raytracing::Regeneration`

[line 766](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L766)

AMD FSR Ray Regeneration: its DLL's functions, its context, and the guides it
takes (RaytracingRegenerate.cpp).

### field `redefinition::Raytracing::Regeneration::module`

[line 770](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L770)

The DLL and its functions; the context, made for a size and the AMD signals it
denoises (RegenerationReadyLocked); whether loading the DLL was tried once.

### field `redefinition::Raytracing::Regeneration::api`

[line 771](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L771)

(with the comment of the run above)

### field `redefinition::Raytracing::Regeneration::context`

[line 772](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L772)

(with the comment of the run above)

### field `redefinition::Raytracing::Regeneration::tried`

[line 773](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L773)

(with the comment of the run above)

### field `redefinition::Raytracing::Regeneration::width`

[line 774](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L774)

(with the comment of the run above)

### field `redefinition::Raytracing::Regeneration::height`

[line 775](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L775)

(with the comment of the run above)

### field `redefinition::Raytracing::Regeneration::signals`

[line 776](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L776)

(with the comment of the run above)

### field `redefinition::Raytracing::Regeneration::unsupported`

[line 779](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L779)

Set where the device gave no context or a dispatch failed: not tried again
until the device goes.

### field `redefinition::Raytracing::Regeneration::reset`

[line 780](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L780)

(with the comment of the run above)

### field `redefinition::Raytracing::Regeneration::lastFrame`

[line 782](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L782)

The last frame AMD's denoiser took, and whether the one before this did.

### field `redefinition::Raytracing::Regeneration::hadFrame`

[line 783](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L783)

(with the comment of the run above)

### field `redefinition::Raytracing::Regeneration::previousWasAmd`

[line 784](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L784)

(with the comment of the run above)

### field `redefinition::Raytracing::Regeneration::linearDepth`

[line 785](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L785)

(with the comment of the run above)

### field `redefinition::Raytracing::Regeneration::linearDepthBefore`

[line 788](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L788)

The linear depth the guides pass wrote the frame before, which it reads to
find where the near reprojection has no surface (Regenerate.hlsl).

### field `redefinition::Raytracing::Regeneration::motion`

[line 789](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L789)

(with the comment of the run above)

### field `redefinition::Raytracing::Regeneration::normals`

[line 790](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L790)

(with the comment of the run above)

### field `redefinition::Raytracing::Regeneration::specularAlbedo`

[line 791](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L791)

(with the comment of the run above)

### field `redefinition::Raytracing::Regeneration::diffuseAlbedo`

[line 792](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L792)

(with the comment of the run above)

### struct `redefinition::Raytracing::DenoiseTargets`

[line 802](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L802)

Per signal (kRtDenoised: sun, diffuse, specular, occlusion): the noisy trace, and
the history and its moments for this frame and the one before; a work texture,
and one in half floats per signal; the view distance and normal for this frame
and the one before; the signals the last run filtered, by their place. Each made
only for the signals that take it (EnsureDenoiseTargetsLocked,
EnsureFilterTargetsLocked): for all four signals they take 296 bytes a pixel,
485 MB at 1707x960.

### field `redefinition::Raytracing::DenoiseTargets::kRtDenoisedSignals`

[line 806](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L806)

As the comment above lists them; the size they were made at; which of each pair
is this frame's (parity); fresh where the view distances and normals are new.

### field `redefinition::Raytracing::DenoiseTargets::kRtDenoisedSignals(#2)`

[line 807](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L807)

(with the comment of the run above)

### field `redefinition::Raytracing::DenoiseTargets::kRtDenoisedSignals(#3)`

[line 808](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L808)

(with the comment of the run above)

### field `redefinition::Raytracing::DenoiseTargets::work`

[line 809](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L809)

(with the comment of the run above)

### field `redefinition::Raytracing::DenoiseTargets::kRtDenoisedSignals(#4)`

[line 810](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L810)

(with the comment of the run above)

### field `redefinition::Raytracing::DenoiseTargets::linearDepth`

[line 811](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L811)

(with the comment of the run above)

### field `redefinition::Raytracing::DenoiseTargets::normal`

[line 812](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L812)

(with the comment of the run above)

### field `redefinition::Raytracing::DenoiseTargets::width`

[line 813](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L813)

(with the comment of the run above)

### field `redefinition::Raytracing::DenoiseTargets::height`

[line 814](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L814)

(with the comment of the run above)

### field `redefinition::Raytracing::DenoiseTargets::parity`

[line 815](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L815)

(with the comment of the run above)

### field `redefinition::Raytracing::DenoiseTargets::fresh`

[line 816](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L816)

(with the comment of the run above)

### field `redefinition::Raytracing::DenoiseTargets::lastPresent`

[line 817](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L817)

(with the comment of the run above)

### field `redefinition::Raytracing::DenoiseTargets::framesWithout`

[line 819](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L819)

The frames in a row, not the further traces, that did not take the denoiser.

### field `redefinition::Raytracing::kDenoiseUnusedFrames`

[line 823](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L823)

After this many, the denoiser's textures go (TakeNoisyTargetsLocked): Ray
Reconstruction, or the denoiser turned off.

### field `redefinition::Raytracing::kSlots`

[line 826](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L826)

The frames in flight: each slot has its command allocator and buffers (Slot).

### field `redefinition::Raytracing::kCacheStats`

[line 833](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L833)

The world-space hash grid of the indirect light (RaytracingCache.cpp,
RaytracingShaders/RadianceCache.hlsli): per entry its fingerprint, the frame's
sums, its value and the frame it was last used in, whose buffer's tail holds the
counts (kCacheStats), copied per slot for the CPU to read; and the list of the
entries the frame's samples went into.

### struct `redefinition::Raytracing::RadianceCache`

[line 835](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L835)

The cache's buffers and its state between frames.

### field `redefinition::Raytracing::RadianceCache::checksums`

[line 839](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L839)

The buffers in the order the comment above names them, the readback of the
counts, and the entries' count as a power of two.

### field `redefinition::Raytracing::RadianceCache::accumulation`

[line 840](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L840)

(with the comment of the run above)

### field `redefinition::Raytracing::RadianceCache::values`

[line 841](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L841)

(with the comment of the run above)

### field `redefinition::Raytracing::RadianceCache::meta`

[line 842](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L842)

(with the comment of the run above)

### field `redefinition::Raytracing::RadianceCache::touched`

[line 843](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L843)

(with the comment of the run above)

### field `redefinition::Raytracing::RadianceCache::statsReadback`

[line 844](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L844)

(with the comment of the run above)

### field `redefinition::Raytracing::RadianceCache::log2Entries`

[line 845](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L845)

(with the comment of the run above)

### field `redefinition::Raytracing::RadianceCache::clear`

[line 848](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L848)

To be cleared before the frame's passes read it: made anew, or the camera's
history broken (kRtFrameReset).

### field `redefinition::Raytracing::RadianceCache::active`

[line 850](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L850)

Whether this frame reads it, and writes it (not a further trace).

### field `redefinition::Raytracing::RadianceCache::update`

[line 851](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L851)

(with the comment of the run above)

### field `redefinition::Raytracing::RadianceCache::anchor`

[line 854](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L854)

The camera's place in the cache's frame, summed from the frames' moves
(RtFramePacket.cameraDelta), in metres; the frames it counted.

### field `redefinition::Raytracing::RadianceCache::frame`

[line 855](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L855)

(with the comment of the run above)

### field `redefinition::Raytracing::RadianceCache::cellAngle`

[line 857](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L857)

The cells' angle this frame, from the camera's projection.

### field `redefinition::Raytracing::RadianceCache::kSlots`

[line 860](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L860)

Which slots' lists copied the counts; the counts the latest of them read, and
whether they stand for the cache running, under statusLock.

### field `redefinition::Raytracing::RadianceCache::kCacheStats`

[line 861](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L861)

(with the comment of the run above)

### field `redefinition::Raytracing::RadianceCache::reported`

[line 862](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L862)

(with the comment of the run above)

### field `redefinition::Raytracing::RadianceCache::nextLog`

[line 863](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L863)

(with the comment of the run above)

### field `redefinition::Raytracing::kMaxMeshes`

[line 867](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L867)

The meshes' descriptor slots; a slot's frame views (t1-t8, u0-u7); the descriptors of
a slot's tables after the trace; the views of one such table (TableLocked).

### field `redefinition::Raytracing::kFrameDescriptors`

[line 868](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L868)

(with the comment of the run above)

### field `redefinition::Raytracing::kDenoiseDescriptors`

[line 869](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L869)

(with the comment of the run above)

### field `redefinition::Raytracing::kTableSize`

[line 870](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L870)

(with the comment of the run above)

### field `redefinition::Raytracing::kForwardLightTable`

[line 874](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L874)

Tables at fixed places at the end of a slot's kDenoiseDescriptors, counted back
from it; the denoiser's and Ray Reconstruction's guides' tables are taken from
its start and stay below kFixedTables.

### field `redefinition::Raytracing::kFrameGuidesTable`

[line 875](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L875)

(with the comment of the run above)

### field `redefinition::Raytracing::kGpuInstancesTable`

[line 876](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L876)

(with the comment of the run above)

### field `redefinition::Raytracing::kRegenerationGuidesTable`

[line 877](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L877)

(with the comment of the run above)

### field `redefinition::Raytracing::kRegenerationAlbedoTable`

[line 878](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L878)

(with the comment of the run above)

### field `redefinition::Raytracing::kFixedTables`

[line 879](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L879)

(with the comment of the run above)

### field `redefinition::Raytracing::kMaterialViews`

[line 884](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L884)

The shader-visible heap: per slot its frame's views (kFrameDescriptors); the
meshes' index and attribute views (2 kMaxMeshes); per slot the material
textures' view, written with the frame so that a slot still running reads its
own; per slot its tables of the passes after the trace (kDenoiseDescriptors).

### field `redefinition::Raytracing::kSlotTables`

[line 885](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L885)

(with the comment of the run above)

### field `redefinition::Raytracing::kHeapDescriptors`

[line 886](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L886)

(with the comment of the run above)

### struct `redefinition::Raytracing::Slot`

[line 890](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L890)

One of the kSlots frames in flight: what its command list records into and reads,
reused once the GPU is past it (WaitForSlotLocked).

### field `redefinition::Raytracing::Slot::allocator`

[line 895](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L895)

Its allocator; the frame's constants (cbuffer Frame), mapped; the upload buffers of
the scene's instance descriptions, their InstanceData and the frame's materials,
and how many instances and materials they have room for.

### field `redefinition::Raytracing::Slot::constants`

[line 896](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L896)

(with the comment of the run above)

### field `redefinition::Raytracing::Slot::constantsMapped`

[line 897](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L897)

(with the comment of the run above)

### field `redefinition::Raytracing::Slot::instanceDescs`

[line 898](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L898)

(with the comment of the run above)

### field `redefinition::Raytracing::Slot::instanceData`

[line 899](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L899)

(with the comment of the run above)

### field `redefinition::Raytracing::Slot::materials`

[line 900](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L900)

(with the comment of the run above)

### field `redefinition::Raytracing::Slot::instanceCapacity`

[line 901](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L901)

(with the comment of the run above)

### field `redefinition::Raytracing::Slot::materialCapacity`

[line 902](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L902)

(with the comment of the run above)

### field `redefinition::Raytracing::Slot::sceneDescs`

[line 905](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L905)

With instances from the GPU: all instances in default buffers the GPU
completes, and the groups for its pass.

### field `redefinition::Raytracing::Slot::sceneData`

[line 906](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L906)

(with the comment of the run above)

### field `redefinition::Raytracing::Slot::gpuGroups`

[line 907](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L907)

(with the comment of the run above)

### field `redefinition::Raytracing::Slot::sceneCapacity`

[line 908](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L908)

(with the comment of the run above)

### field `redefinition::Raytracing::Slot::gpuGroupCapacity`

[line 909](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L909)

(with the comment of the run above)

### field `redefinition::Raytracing::Slot::sceneState`

[line 912](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L912)

The state the scene buffers are in once the slot's list has run, and the one
its recorded list leaves them in, taken over only when it is executed.

### field `redefinition::Raytracing::Slot::sceneStateRecorded`

[line 913](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L913)

(with the comment of the run above)

### field `redefinition::Raytracing::Slot::instanceDataAddress`

[line 914](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L914)

(with the comment of the run above)

### field `redefinition::Raytracing::Slot::done`

[line 915](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L915)

(with the comment of the run above)

### field `redefinition::Raytracing::Slot::sceneReadUntil`

[line 919](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L919)

The last list of another slot that read this slot's scene (a further trace of
the same frame, ReuseSceneLocked): its instances and materials are written by
the CPU when the slot is taken again, so that waits for this one too.

### field `redefinition::Raytracing::Slot::timed`

[line 922](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L922)

Whether the slot's list resolves its timestamps: not for a frame that stopped
early.

### field `redefinition::Raytracing::Slot::extra`

[line 924](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L924)

Whether its last list was an extra trace (kRtFrameExtra), timed apart.

### field `redefinition::Raytracing::Slot::reconstruction`

[line 926](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L926)

Whether its last list was Ray Reconstruction's, which stamps its own entries.

### field `redefinition::Raytracing::Slot::guided`

[line 929](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L929)

Whether its last list wrote the frame's guides for Ray Reconstruction, and
stamped the end of that pass.

### field `redefinition::Raytracing::Slot::held`

[line 931](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L931)

What the slot's list uses, held until the slot comes round again.

### struct `redefinition::Raytracing::FrameWork`

[line 935](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L935)

One frame's work between the steps of OnFrame (Raytracing.cpp).

### field `redefinition::Raytracing::FrameWork::packet`

[line 939](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L939)

The frame's packet; its slot and the slot's number; the shared copies of its input
and output textures, by slot.

### field `redefinition::Raytracing::FrameWork::slotNumber`

[line 940](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L940)

(with the comment of the run above)

### field `redefinition::Raytracing::FrameWork::slot`

[line 941](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L941)

(with the comment of the run above)

### field `redefinition::Raytracing::FrameWork::kRtMaxTextures`

[line 942](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L942)

(with the comment of the run above)

### field `redefinition::Raytracing::FrameWork::kRtMaxTextures(#2)`

[line 943](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L943)

(with the comment of the run above)

### field `redefinition::Raytracing::FrameWork::kRtMaxTextures(#3)`

[line 946](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L946)

With the denoiser, its noisy texture an output slot's pass writes in place of
Unity's.

### field `redefinition::Raytracing::FrameWork::denoising`

[line 947](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L947)

(with the comment of the run above)

### field `redefinition::Raytracing::FrameWork::extra`

[line 948](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L948)

(with the comment of the run above)

### field `redefinition::Raytracing::FrameWork::timestampBase`

[line 949](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L949)

(with the comment of the run above)

### field `redefinition::Raytracing::FrameWork::frameTable`

[line 951](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L951)

The frame's views in the heap: t1-t8, then u0-u7.

### field `redefinition::Raytracing::FrameWork::back`

[line 953](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L953)

Unity's textures back into COMMON once the passes are done.

### field `redefinition::Raytracing::FrameWork::built`

[line 954](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L954)

(with the comment of the run above)

### field `redefinition::Raytracing::FrameWork::instanceCount`

[line 955](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L955)

(with the comment of the run above)

### field `redefinition::Raytracing::FrameWork::sceneSlot`

[line 958](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L958)

The slot whose scene the passes read: the frame's own, or for a further trace
of the same frame (the ocean's) the trace's before it (ReuseSceneLocked).

### field `redefinition::Raytracing::FrameWork::sceneSlotNumber`

[line 959](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L959)

(with the comment of the run above)

### function `redefinition::Raytracing::EvictTexturesLocked`

[line 963](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L963)

OnFrame's steps, in the order it takes them (Raytracing.cpp).

### function `redefinition::Raytracing::TakeTexturesLocked(FrameWork & frame)`

[line 965](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L965)

The shared copies of the frame's textures, its inputs copied into them.

### function `redefinition::Raytracing::BeginListLocked(FrameWork & frame)`

[line 967](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L967)

The next slot, its list reset, the first timestamp.

### function `redefinition::Raytracing::BuildMeshesLocked(Slot & slot)`

[line 969](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L969)

The released meshes retired, the pending ones built; how many were built.

### function `redefinition::Raytracing::UploadMaterialTexturesLocked(Slot & slot)`

[line 972](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L972)

The material textures' array grown to the highest pending layer and the pending
layers copied in; false only where the array could not be made.

### function `redefinition::Raytracing::TakeNoisyTargetsLocked(FrameWork & frame)`

[line 976](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L976)

With the denoiser, its noisy textures for the passes to write in place of Unity's
outputs; without it for kDenoiseUnusedFrames, its textures let go. False where they
could not be made.

### function `redefinition::Raytracing::ReuseSceneLocked(FrameWork & frame)`

[line 980](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L980)

A further trace of the frame whose scene was just built (kRtFrameExtra with
kRtFrameSameFrame, no mesh built in between): its scene is that one. False if
there is none to take.

### function `redefinition::Raytracing::WriteFrameViewsLocked(FrameWork & frame)`

[line 983](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L983)

The frame's views in the slot's part of the heap: t1-t8 of the shared inputs, u0-u7
of the outputs or the denoiser's noisy textures in their place.

### function `redefinition::Raytracing::WriteConstantsLocked(const FrameWork & frame)`

[line 986](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L986)

cbuffer Frame from the packet, with the flags the settings add and the radiance
cache's constants.

### function `redefinition::Raytracing::TransitionTexturesLocked(FrameWork & frame)`

[line 989](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L989)

Unity's textures from COMMON into the states the passes use, each once, with the
barriers back kept for FinishFrameLocked.

### function `redefinition::Raytracing::BindFrameLocked(const FrameWork & frame)`

[line 992](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L992)

The heap, the root signature and the frame's root parameters on the list: before the
passes, and again after anything that sets its own.

### function `redefinition::Raytracing::RunPassesLocked(FrameWork & frame)`

[line 995](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L995)

The signals' passes in kRtPassOrder, the denoisers and the radiance cache's resolve
in their places, each pass's end stamped.

### function `redefinition::Raytracing::DispatchPassLocked(FrameWork & frame ,uint32_t signal ,ID3D12PipelineState * pipeline)`

[line 998](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L998)

One pass dispatched in 8 x 8 groups after a barrier on what came before; the forward
light reads the finished diffuse light and reflections as textures.

### function `redefinition::Raytracing::RunDenoisersLocked(FrameWork & frame)`

[line 1001](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1001)

AMD FSR Ray Regeneration and ReDefinition's denoiser, in the denoiser's place
among the passes.

### function `redefinition::Raytracing::WriteFrameGuidesLocked(FrameWork & frame)`

[line 1004](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1004)

DLSS Ray Reconstruction's guides from this frame's surfaces (kRtFrameGuides), for the
reconstruction of the same frame; not with the denoiser, nor in a further trace.

### function `redefinition::Raytracing::PrepareRadianceCacheLocked(FrameWork & frame)`

[line 1009](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1009)

The radiance cache (RaytracingCache.cpp): made, cleared or let go as the settings
say, before the frame's constants; its constants and bindings; its clearing or the
frame's counts zeroed before the passes; its resolve after them; the counts read
once the slot's list is done.

### function `redefinition::Raytracing::WriteRadianceCacheConstantsLocked(RtFrameConstants & constants)`

[line 1011](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1011)

The cache's tile, offset, parameters and sizes into cbuffer Frame, where it runs.

### function `redefinition::Raytracing::BindRadianceCacheLocked`

[line 1013](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1013)

Its buffers at root parameters 12-16, where it is there.

### function `redefinition::Raytracing::BeginRadianceCacheLocked(FrameWork & frame)`

[line 1015](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1015)

Cleared where it is new or the history broke off, otherwise the frame's counts zeroed.

### function `redefinition::Raytracing::ResolveRadianceCacheLocked(FrameWork & frame)`

[line 1018](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1018)

The frame's sums resolved into the values and the counts copied for the CPU; not in a
further trace.

### function `redefinition::Raytracing::ReadRadianceCacheStatsLocked(UINT slotNumber)`

[line 1020](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1020)

The counts a done slot's list copied, read for the status and the log.

### function `redefinition::Raytracing::ReleaseRadianceCacheLocked(Slot * holder)`

[line 1022](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1022)

Its buffers let go of, held by the given slot until its list is done (null: at once).

### function `redefinition::Raytracing::CachedPipelineLocked(uint32_t signal ,ID3D12PipelineState * plain)`

[line 1025](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1025)

The pass's pipeline with the cache where this frame uses it (the diffuse light's and
the reflections' own), the given one otherwise.

### function `redefinition::Raytracing::FinishFrameLocked(FrameWork & frame)`

[line 1027](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1027)

The textures back, the list submitted, the results copied into Unity's textures.

### function `redefinition::Raytracing::EnsureDeviceLocked`

[line 1030](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1030)

The device's objects (RaytracingDevice.cpp).

### function `redefinition::Raytracing::LoadShadersLocked`

[line 1033](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1033)

The passes' compiled shaders from the proxy's own resources (RCDATA), once; false
where one is missing.

### function `redefinition::Raytracing::BuildPipelinesLocked`

[line 1036](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1036)

The root signature and a pipeline per pass and per entry of kRtDenoiseEntries, made
with opacity micromaps' support where they are wanted and the driver has them.

### function `redefinition::Raytracing::SharedForLocked(void * unityTexture ,std string & problem)`

[line 1039](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1039)

The shared copy of one of Unity's textures, made anew where its size or format
changed; null with the reason in problem where it cannot be shared.

### function `redefinition::Raytracing::TakeDescriptorSlotLocked(uint32_t & slot)`

[line 1041](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1041)

The scene (RaytracingScene.cpp).

### field `redefinition::Raytracing::BuildFrame`

[line 1044](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1044)

One frame's copies, barriers and builds of the meshes' structures
(RaytracingScene.cpp).

### function `redefinition::Raytracing::UploadMeshLocked(BuildFrame & frame ,Mesh & mesh ,const PendingMesh & pending ,Slot & slot)`

[line 1047](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1047)

A new mesh's buffers made, its data copied in and its build queued. False,
with nothing queued, where a buffer could not be made.

### function `redefinition::Raytracing::RefitMeshLocked(BuildFrame & frame ,Mesh & mesh ,const PendingMesh & pending ,Slot & slot)`

[line 1051](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1051)

A built mesh handed over again with the same vertex count and indices: its new
vertices into its own buffers and its structure updated, not made anew. False,
with nothing recorded, where a buffer could not be made.

### function `redefinition::Raytracing::FlushBuildsLocked(BuildFrame & frame)`

[line 1053](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1053)

The frame's barriers and queued builds into the list.

### function `redefinition::Raytracing::CompactMeshesLocked(BuildFrame & frame ,Slot & slot)`

[line 1056](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1056)

rtBlasCompaction's later steps: the structures compacted whose compacted size came
back, those built fast rebuilt for tracing. How many structures changed.

### function `redefinition::Raytracing::RefineMeshesLocked(BuildFrame & frame ,Slot & slot)`

[line 1059](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1059)

The structures built fast rebuilt for tracing, with compaction, rtBlasRefineBudget
triangles a frame and at least one structure; how many were rebuilt.

### function `redefinition::Raytracing::ToCopyLocked(BuildFrame & frame ,ID3D12Resource * buffer)`

[line 1062](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1062)

Into the frame's list: a geometry buffer ready to copy into, or to be read by a
build.

### function `redefinition::Raytracing::ToReadLocked(BuildFrame & frame ,ID3D12Resource * buffer)`

[line 1065](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1065)

The buffer noted for the barrier into NON\_PIXEL\_SHADER\_RESOURCE that comes with the
builds (FlushBuildsLocked).

### function `redefinition::Raytracing::UploadSpaceLocked(BuildFrame & frame ,Slot & slot ,UINT64 size ,ID3D12Resource * & buffer ,UINT64 & offset ,uint8_t * & cpu ,UINT64 alignment)`

[line 1068](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1068)

Upload memory for the frame's copies: from the slot's arena where the pools are on,
else a buffer of its own held by the slot; where it lies, for the GPU and the CPU.

### function `redefinition::Raytracing::ScratchLocked(BuildFrame & frame ,Slot & slot ,UINT64 size ,D3D12_GPU_VIRTUAL_ADDRESS & address)`

[line 1072](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1072)

A build's scratch, 256-byte aligned, in UNORDERED\_ACCESS or COMMON: from the slot's
arena where the pools are on, else a buffer of its own held by the slot.

### function `redefinition::Raytracing::MakeBlasLocked(UINT64 size ,bool pooled ,RtStoredBuffer & blas)`

[line 1075](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1075)

The memory of a bottom-level structure of that size: a range of the structures' pool,
or a committed buffer of its own.

### function `redefinition::Raytracing::AskSizeLocked(BuildFrame & frame ,int32_t id ,uint32_t serial)`

[line 1077](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1077)

A compacted size asked of the build queued last, into the slot's buffer of them.

### function `redefinition::Raytracing::RetireBlasLocked(RtStoredBuffer & blas ,Slot & slot)`

[line 1080](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1080)

A structure let go of: its buffer held by the slot, or its range freed once the queue
is past the list being recorded.

### function `redefinition::Raytracing::RetireMeshLocked(Mesh & mesh ,Slot & slot)`

[line 1083](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1083)

A mesh's buffers held by the slot, its descriptor slot free again once the
slot's list is done.

### function `redefinition::Raytracing::FreeMeshNowLocked(Mesh & mesh)`

[line 1085](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1085)

The same with the queue idle: all free at once.

### function `redefinition::Raytracing::MegaGeometryReadyLocked`

[line 1088](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1088)

rtMegaGeometry (RaytracingMegaGeometry.cpp): whether the device's driver offers
RTX Mega Geometry's cluster operations, asked once a device.

### function `redefinition::Raytracing::QueueClustersLocked(BuildFrame & frame ,Mesh & mesh ,const PendingMesh & pending ,Slot & slot)`

[line 1091](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1091)

A new mesh's clusters queued, false where its runs of 256 triangles do not each fit
a cluster or the memory could not be had, nothing queued then.

### function `redefinition::Raytracing::FlushClustersLocked(BuildFrame & frame ,Slot & slot)`

[line 1094](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1094)

The frame's clusters built: their CLAS in one range, then each mesh's cluster BLAS;
a mesh that gets none is built the usual way.

### function `redefinition::Raytracing::ReleaseClustersLocked(Mesh & mesh ,UINT64 freeAt)`

[line 1097](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1097)

A mesh's share of its batch of CLAS let go of, the batch freed past the fence value
once no mesh holds it.

### function `redefinition::Raytracing::NoteMeshBuildTimeLocked(UINT slotNumber ,double ms)`

[line 1099](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1099)

From WaitForSlotLocked: the GPU's time of a slot's mesh builds.

### function `redefinition::Raytracing::PrepareOmmLocked(const RtFramePacket & packet)`

[line 1103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1103)

Opacity micromaps (RaytracingOmm.cpp, Config.h rtOpacityMicromaps). Asked once a frame
before anything is recorded: whether the driver has them, the pipelines made with
their support once they are wanted, and what the frame's instances do with them.

### function `redefinition::Raytracing::OmmNoteTextureLocked(int layer ,const std vector uint8_t & pixels)`

[line 1105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1105)

The texture coverage of a layer, kept for baking.

### function `redefinition::Raytracing::OmmNoteMeshLocked(Mesh & mesh ,const PendingMesh & pending)`

[line 1107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1107)

A new mesh: its texture coordinates kept where a cut-out instance may use it.

### function `redefinition::Raytracing::OmmCollectCutoutMeshesLocked`

[line 1110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1110)

The meshes cut-out instances of the scenes held use (or may: a material not known
yet), where the driver has micromaps.

### function `redefinition::Raytracing::OmmUpdateLocked(BuildFrame & frame ,Slot & slot)`

[line 1113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1113)

A frame's bakes taken in, bakes asked for, structures with micromaps queued.
How many structures it built again.

### function `redefinition::Raytracing::OmmIdleLocked`

[line 1117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1117)

While rtOpacityMicromaps is 0 after having been 1: the bakes in flight dropped at once,
and past a grace period the meshes with micromaps queued to be built plain again
(RefineMeshesLocked lets go of their sets), the sets nobody holds freed.

### function `redefinition::Raytracing::OmmSweepSetsLocked`

[line 1120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1120)

The sets nobody has held for a while nor waits for freed, their arrays past the list
being recorded.

### function `redefinition::Raytracing::OmmUnrefSetLocked(uint32_t setId ,UINT64 freeAt)`

[line 1123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1123)

A set let go of by one mesh, freed past freeAt once none holds it; a mesh's share of
its set let go of.

### function `redefinition::Raytracing::OmmReleaseMeshLocked(Mesh & mesh ,UINT64 freeAt)`

[line 1125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1125)

A mesh's share of its set let go of, and the mesh counted out of the status's.

### function `redefinition::Raytracing::OmmForgetMeshLocked(int32_t id)`

[line 1127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1127)

A mesh released: its texture coordinates and its request for a bake forgotten.

### struct `redefinition::Raytracing::OmmFlags`

[line 1131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1131)

How an instance of a mesh and a material stands with the micromaps: whether its
flags drop FORCE\_NON\_OPAQUE (the micromap decides the opaque parts), and whether
they switch the micromaps off.

### field `redefinition::Raytracing::OmmFlags::dropNonOpaque`

[line 1134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1134)

The two answers, in the order the comment above gives them.

### field `redefinition::Raytracing::OmmFlags::disable`

[line 1135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1135)

(with the comment of the run above)

### function `redefinition::Raytracing::OmmInstanceLocked(const Mesh & mesh ,int32_t material ,bool cutout)`

[line 1140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1140)

For a mesh with a set: the micromaps apply where the instance is cut out by the
texture layer and coverage they were baked for and are live this frame; otherwise
they are switched off for the instance.

### function `redefinition::Raytracing::OmmWantLocked(Mesh & mesh ,int32_t material)`

[line 1142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1142)

A scene's cut-out instance of a mesh with no micromap yet: asked for.

### function `redefinition::Raytracing::OmmQueueBuildLocked(BuildFrame & frame ,Mesh & mesh ,uint32_t setId ,Slot & slot)`

[line 1146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1146)

A mesh's structure queued anew with its set's micromaps, the set's array built first
where no mesh used it yet; the structure it had let go of. False where memory or the
driver's sizes could not be had.

### function `redefinition::Raytracing::FlushOmmArraysLocked(BuildFrame & frame)`

[line 1149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1149)

The frame's micromap arrays' builds recorded, then a barrier before the structures
that name them.

### function `redefinition::Raytracing::IsCutoutLocked(int32_t material)`

[line 1152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1152)

Whether a material's texture cuts its surface out.

### function `redefinition::Raytracing::BuildSceneLocked(Slot & slot ,UINT slotNumber ,uint32_t frameIndex ,Shared * gpuInstances ,UINT & instanceCount)`

[line 1155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1155)

The scene's top-level structure for a frame: its instances (or the newest scene's)
with built meshes, its materials, the GPU's instances after them; how many instances.

### function `redefinition::Raytracing::AddGpuInstancesLocked(Slot & slot ,UINT slotNumber ,Shared * gpuInstances ,const std vector RtGpuInstanceGroup & given ,const std unordered_map int32_t ,uint32_t & materialIndex ,UINT cpuCount ,UINT & total)`

[line 1157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1157)

The GPU's instances after the CPU's in the slot's scene buffers.

### function `redefinition::Raytracing::EnsureUploadBuffer(Microsoft WRL ComPtr ID3D12Resource & buffer ,UINT64 size)`

[line 1160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1160)

A new upload buffer of that size in GENERIC\_READ, in place of the one given.

### function `redefinition::Raytracing::WriteMaterialViewLocked(UINT slotNumber)`

[line 1162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1162)

The material textures' view in the slot's place of the heap.

### function `redefinition::Raytracing::EnsureMaterialTexturesLocked(UINT layers ,Slot & slot)`

[line 1165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1165)

The material textures' array with room for that many layers, grown by doubling up to
kRtMaxMaterialTextures, the layers there are copied over; the old one held by the slot.

### function `redefinition::Raytracing::EnsureDenoiseTargetsLocked(UINT width ,UINT height ,uint32_t noisy ,Slot & slot)`

[line 1169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1169)

The denoiser's textures (DenoiseTargets): the noisy ones of the signals by their
place in kRtDenoised, then the filter's for the signals it filters; each let go
into the slot's held resources where it is no longer taken.

### function `redefinition::Raytracing::EnsureFilterTargetsLocked(uint32_t present ,Slot & slot)`

[line 1171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1171)

The filter's textures for the signals present (by their place in kRtDenoised).

### function `redefinition::Raytracing::DropDenoiseTargetLocked(DenoiseTarget & target ,Slot & slot)`

[line 1173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1173)

One of the denoiser's textures emptied, the texture held by the slot until it is done.

### function `redefinition::Raytracing::DropDenoiseTargetsLocked(Slot & slot)`

[line 1175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1175)

All of the denoiser's textures dropped so.

### function `redefinition::Raytracing::UseLocked(DenoiseTarget & target ,D3D12_RESOURCE_STATES wanted)`

[line 1178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1178)

A texture of the service's own into the state wanted, with a barrier; a UAV barrier
where it is already writable, so that one dispatch's writes come before the next's.

### function `redefinition::Raytracing::TableLocked(UINT slotNumber ,UINT & used ,const View & reads ,const View & writes)`

[line 1181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1181)

Views for one dispatch of the passes in space 3: eight to read, four to write.
Returns the table's start on the GPU; the writes follow the reads.

### function `redefinition::Raytracing::BindTablesLocked(D3D12_GPU_DESCRIPTOR_HANDLE table)`

[line 1185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1185)

A table of TableLocked's layout bound: its reads at root parameter 10, its writes
at 11.

### function `redefinition::Raytracing::RunDenoiserLocked(const RtFramePacket & packet ,UINT slotNumber ,Shared * const * outputs ,Shared * motionInput)`

[line 1189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1189)

ReDefinition's denoiser (RaytracingDenoise.cpp) for the packet's denoised signals: its
prepare, temporal, variance and à-trous steps from their noisy textures, the last step
into Unity's outputs.

### function `redefinition::Raytracing::RegenerationReadyLocked(const RtFramePacket & packet)`

[line 1192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1192)

AMD FSR Ray Regeneration for the diffuse light and the reflections where its DLL
runs on this GPU; false where ReDefinition's denoiser takes them.

### function `redefinition::Raytracing::RunRegenerationLocked(const RtFramePacket & packet ,UINT slotNumber ,Shared * const * outputs ,Shared * motionInput ,Slot & slot)`

[line 1195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1195)

The guides AMD's denoiser takes written and its dispatch recorded, for the diffuse
light and the reflections into Unity's outputs; false where it did not run.

### function `redefinition::Raytracing::ReleaseRegenerationLocked`

[line 1198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1198)

AMD's context destroyed and its guides let go of; the DLL stays loaded.

### function `redefinition::Raytracing::EnsureGuidesLocked(std vector Microsoft WRL ComPtr ID3D12Resource & held ,UINT width ,UINT height)`

[line 1200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1200)

The guides at this size, the ones before held by the slot until it is done.

### function `redefinition::Raytracing::EnsureDefaultBuffer(Microsoft WRL ComPtr ID3D12Resource & buffer ,UINT64 size ,D3D12_RESOURCE_STATES state ,D3D12_RESOURCE_FLAGS flags)`

[line 1202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1202)

A new buffer in GPU memory of that size, state and flags, in place of the one given.

### function `redefinition::Raytracing::SubmitLocked(Slot & slot ,Shared * const * inputs ,Shared * const * outputs)`

[line 1206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1206)

Closes the list and executes it; the fence value it signals, or 0 where the list
could not be closed and the device's objects were let go of.

### function `redefinition::Raytracing::WaitForSlotLocked(Slot & slot)`

[line 1209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1209)

Until the GPU is past the slot's list and any later one that read its scene; then its
timestamps and the radiance cache's counts read where the list wrote them.

### function `redefinition::Raytracing::WaitForAllLocked`

[line 1211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1211)

Until the GPU is past every list submitted.

### function `redefinition::Raytracing::ReleaseLocked`

[line 1212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1212)

(undocumented)

### function `redefinition::Raytracing::SetProblem(const std string & text)`

[line 1214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1214)

The status's last problem, logged where it differs from the one before.

### field `redefinition::Raytracing::mutex`

[line 1218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1218)

The service's state: held by the render thread through a frame, a reconstruction or a
release, and by Attach, Detach and Available.

### field `redefinition::Raytracing::owner`

[line 1223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1223)

The swapchain proxy that attached the devices; whether they are attached; Unity's
Direct3D 11 device and context; the proxy's Direct3D 12 device and the queue the
service submits to (its own, or the swapchain's).

### field `redefinition::Raytracing::device11`

[line 1225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1225)

(with the comment of the run above)

### field `redefinition::Raytracing::context11`

[line 1226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1226)

(with the comment of the run above)

### field `redefinition::Raytracing::device`

[line 1227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1227)

(with the comment of the run above)

### field `redefinition::Raytracing::queue`

[line 1228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1228)

(with the comment of the run above)

### field `redefinition::Raytracing::statusDevice`

[line 1232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1232)

The device for Status, and the debug layer's messages where it is on
(REDEFINITION\_D3D12\_DEBUG), under statusLock: Status, from the main thread,
does not wait for the mutex.

### field `redefinition::Raytracing::debugMessages`

[line 1233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1233)

(with the comment of the run above)

### field `redefinition::Raytracing::tier`

[line 1234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1234)

(with the comment of the run above)

### field `redefinition::Raytracing::unavailable`

[line 1235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1235)

(with the comment of the run above)

### field `redefinition::Raytracing::shaders`

[line 1237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1237)

(with the comment of the run above)

### field `redefinition::Raytracing::rootSignature`

[line 1238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1238)

(with the comment of the run above)

### field `redefinition::Raytracing::pipelines`

[line 1239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1239)

(with the comment of the run above)

### field `redefinition::Raytracing::denoisePipelines`

[line 1240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1240)

(with the comment of the run above)

### field `redefinition::Raytracing::denoise`

[line 1241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1241)

(with the comment of the run above)

### field `redefinition::Raytracing::guides`

[line 1242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1242)

(with the comment of the run above)

### field `redefinition::Raytracing::regeneration`

[line 1243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1243)

(with the comment of the run above)

### field `redefinition::Raytracing::regenerationWhy`

[line 1244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1244)

(with the comment of the run above)

### field `redefinition::Raytracing::cache`

[line 1245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1245)

(with the comment of the run above)

### field `redefinition::Raytracing::heap`

[line 1247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1247)

(with the comment of the run above)

### field `redefinition::Raytracing::increment`

[line 1248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1248)

(with the comment of the run above)

### field `redefinition::Raytracing::freeSlots`

[line 1249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1249)

(with the comment of the run above)

### field `redefinition::Raytracing::retiredSlots`

[line 1251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1251)

Descriptor slots of meshes gone, free again once the queue is past the value.

### field `redefinition::Raytracing::copied12`

[line 1253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1253)

(with the comment of the run above)

### field `redefinition::Raytracing::copied11`

[line 1254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1254)

(with the comment of the run above)

### field `redefinition::Raytracing::copiedValue`

[line 1255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1255)

(with the comment of the run above)

### field `redefinition::Raytracing::fence12`

[line 1256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1256)

(with the comment of the run above)

### field `redefinition::Raytracing::fence11`

[line 1257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1257)

(with the comment of the run above)

### field `redefinition::Raytracing::fenceEvent`

[line 1258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1258)

(with the comment of the run above)

### field `redefinition::Raytracing::fenceValue`

[line 1259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1259)

(with the comment of the run above)

### field `redefinition::Raytracing::reconstructionEvaluated`

[line 1262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1262)

Whether Ray Reconstruction was evaluated since its resources were last freed,
and through which: Streamline's sl.dlss\_d or NGX (DlssRayReconstruction.h).

### field `redefinition::Raytracing::reconstructionThroughNgx`

[line 1263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1263)

(with the comment of the run above)

### field `redefinition::Raytracing::kSlots(#2)`

[line 1266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1266)

(with the comment of the run above)

### field `redefinition::Raytracing::slotIndex`

[line 1267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1267)

(with the comment of the run above)

### field `redefinition::Raytracing::list`

[line 1268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1268)

(with the comment of the run above)

### field `redefinition::Raytracing::tlas`

[line 1270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1270)

(with the comment of the run above)

### field `redefinition::Raytracing::tlasScratch`

[line 1271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1271)

(with the comment of the run above)

### field `redefinition::Raytracing::tlasSize`

[line 1272](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1272)

(with the comment of the run above)

### field `redefinition::Raytracing::tlasScratchSize`

[line 1273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1273)

(with the comment of the run above)

### field `redefinition::Raytracing::timestamps`

[line 1275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1275)

(with the comment of the run above)

### field `redefinition::Raytracing::timestampReadback`

[line 1276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1276)

(with the comment of the run above)

### field `redefinition::Raytracing::timestampFrequency`

[line 1277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1277)

(with the comment of the run above)

### field `redefinition::Raytracing::materialTextures`

[line 1279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1279)

(with the comment of the run above)

### field `redefinition::Raytracing::materialTextureLayers`

[line 1280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1280)

(with the comment of the run above)

### field `redefinition::Raytracing::pendingTextures`

[line 1283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1283)

From the main thread through the hand-over below, taken by the next frame.

### field `redefinition::Raytracing::pendingMeshes`

[line 1284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1284)

(with the comment of the run above)

### field `redefinition::Raytracing::pendingReleases`

[line 1285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1285)

(with the comment of the run above)

### field `redefinition::Raytracing::materialData`

[line 1286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1286)

(with the comment of the run above)

### struct `redefinition::Raytracing::FrameScene`

[line 1289](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1289)

A frame's instances and GPU instance groups, as SetInstances and SetGpuGroups hand
them over.

### field `redefinition::Raytracing::FrameScene::frameIndex`

[line 1292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1292)

The frame they are for (kRtAnyFrame: every frame), the instances, the groups.

### field `redefinition::Raytracing::FrameScene::instances`

[line 1293](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1293)

(with the comment of the run above)

### field `redefinition::Raytracing::FrameScene::groups`

[line 1294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1294)

(with the comment of the run above)

### field `redefinition::Raytracing::FrameScene::instancesSet`

[line 1297](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1297)

In the hand-over: which of the two the main thread set, or the groups taken
from a scene before it that had them set.

### field `redefinition::Raytracing::FrameScene::groupsSet`

[line 1298](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1298)

(with the comment of the run above)

### field `redefinition::Raytracing::frameScenes`

[line 1301](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1301)

The last few frames' scenes, newest last.

### struct `redefinition::Raytracing::HandOver`

[line 1309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1309)

What the main thread hands over (SetMesh, ReleaseMesh, SetMaterial,
ReleaseMaterial, SetInstances, SetGpuGroups, SetMaterialTexture), written under
handOverLock alone: the main thread never waits for the service's mutex, which
the render thread holds through a frame, its waits for the GPU and its builds
included. The render thread swaps it for the empty one under that lock at the
start of a frame and takes it into the pending state above (TakeHandOverLocked).

### field `redefinition::Raytracing::HandOver::textures`

[line 1312](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1312)

The material textures' layers set, by layer.

### field `redefinition::Raytracing::HandOver::meshes`

[line 1314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1314)

A mesh is in one of the two, by what was asked of it last.

### field `redefinition::Raytracing::HandOver::releases`

[line 1315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1315)

(with the comment of the run above)

### field `redefinition::Raytracing::HandOver::materials`

[line 1317](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1317)

A material's data, or false where it was released.

### field `redefinition::Raytracing::HandOver::scenes`

[line 1318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1318)

(with the comment of the run above)

### field `redefinition::Raytracing::handOverLock`

[line 1322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1322)

The lock of the hand-over and of handOverGeneration; the hand-over the main thread
writes; the one the render thread swapped out and empties.

### field `redefinition::Raytracing::handOver`

[line 1323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1323)

(with the comment of the run above)

### field `redefinition::Raytracing::handOverTaken`

[line 1324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1324)

(with the comment of the run above)

### function `redefinition::Raytracing::TakeHandOverLocked`

[line 1327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1327)

At a frame's start: the hand-over swapped out under its lock and taken into the
pending meshes, releases, materials, textures and frameScenes, in the order it was set.

### field `redefinition::Raytracing::meshes`

[line 1330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1330)

The meshes on the device, by the id they were handed over under.

### struct `redefinition::Raytracing::BlasMemory`

[line 1333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1333)

The memory the meshes' structures are built in (RaytracingBuild.h) and what the
slots' lists did with it.

### field `redefinition::Raytracing::BlasMemory::blas`

[line 1337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1337)

The pools of the structures and of the meshes' geometry (rtBlasPool); the bytes in
buffers of their own outside them.

### field `redefinition::Raytracing::BlasMemory::geometry`

[line 1338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1338)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::committedBlas`

[line 1339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1339)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::committedGeometry`

[line 1340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1340)

(with the comment of the run above)

### struct `redefinition::Raytracing::BlasMemory::PerSlot`

[line 1342](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1342)

A slot's share: what its list builds from and what it built.

### field `redefinition::Raytracing::BlasMemory::PerSlot::upload`

[line 1346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1346)

The arenas of its uploads and its builds' scratch (UploadSpaceLocked,
ScratchLocked).

### field `redefinition::Raytracing::BlasMemory::PerSlot::scratch`

[line 1347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1347)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::PerSlot::sizes`

[line 1350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1350)

The compacted sizes its list asked for (rtBlasCompaction), by mesh and
its structure's serial, and where they come back.

### field `redefinition::Raytracing::BlasMemory::PerSlot::sizesReadback`

[line 1351](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1351)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::PerSlot::sizesCapacity`

[line 1352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1352)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::PerSlot::asked`

[line 1353](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1353)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::PerSlot::changed`

[line 1356](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1356)

What its list built: structures changed (built, rebuilt, compacted),
meshes, triangles, and the CPU's time recording it.

### field `redefinition::Raytracing::BlasMemory::PerSlot::clusterArrays`

[line 1359](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1359)

rtMegaGeometry: the CLAS addresses its clusters' build wrote and the
cluster BLAS' destinations, side by side.

### field `redefinition::Raytracing::BlasMemory::PerSlot::clusterArraysSize`

[line 1360](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1360)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::PerSlot::builtMeshes`

[line 1361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1361)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::PerSlot::builtTriangles`

[line 1362](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1362)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::PerSlot::cpuMs`

[line 1363](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1363)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::kSlots`

[line 1366](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1366)

Per slot its share; the meshes built fast, waiting to be rebuilt (RefineMeshesLocked).

### field `redefinition::Raytracing::BlasMemory::toRefine`

[line 1367](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1367)

(with the comment of the run above)

### struct `redefinition::Raytracing::BlasMemory::ClasBatch`

[line 1372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1372)

rtMegaGeometry: a frame's CLAS in one range of the structures' pool, freed once
none of the meshes built of them is left; whether the driver has the cluster
operations (-1 not asked yet) and its functions; a cluster BLAS' size and scratch
by its count of clusters.

### field `redefinition::Raytracing::BlasMemory::ClasBatch::range`

[line 1375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1375)

The CLAS' range, and how many meshes are built of them.

### field `redefinition::Raytracing::BlasMemory::ClasBatch::meshes`

[line 1376](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1376)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::clasBatches`

[line 1379](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1379)

The batches by number and the next number; the driver's support and its functions.

### field `redefinition::Raytracing::BlasMemory::nextClasBatch`

[line 1380](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1380)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::clusterSupport`

[line 1381](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1381)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::getRequirements`

[line 1382](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1382)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::execute`

[line 1383](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1383)

(with the comment of the run above)

### struct `redefinition::Raytracing::BlasMemory::ClusterBlasSize`

[line 1385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1385)

The result's and the scratch's size of a cluster BLAS.

### field `redefinition::Raytracing::BlasMemory::ClusterBlasSize::result`

[line 1388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1388)

In bytes, as the driver gave them.

### field `redefinition::Raytracing::BlasMemory::ClusterBlasSize::scratch`

[line 1389](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1389)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::clusterBlasSizes`

[line 1393](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1393)

The cluster BLAS' sizes by their count of clusters; the next structure's serial
(Mesh::blasSerial); whether the pools and arenas are set up (BuildMeshesLocked).

### field `redefinition::Raytracing::BlasMemory::nextSerial`

[line 1394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1394)

(with the comment of the run above)

### field `redefinition::Raytracing::BlasMemory::setUp`

[line 1395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1395)

(with the comment of the run above)

### function `redefinition::Raytracing::BlasMemory::Reset`

[line 1397](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1397)

All of it let go of with the device's objects (ReleaseLocked).

### field `redefinition::Raytracing::blasMemory`

[line 1400](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1400)

The memory of the meshes' structures, and the slots' shares of it.

### struct `redefinition::Raytracing::OmmMemory`

[line 1403](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1403)

Opacity micromaps (RaytracingOmm.cpp).

### field `redefinition::Raytracing::OmmMemory::caps`

[line 1406](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1406)

The driver's: -1 not asked on this device, 0 none, 1 standard; the functions.

### field `redefinition::Raytracing::OmmMemory::pipelines`

[line 1407](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1407)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::getCaps`

[line 1408](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1408)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::setOptions`

[line 1409](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1409)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::getArrayPrebuild`

[line 1410](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1410)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::buildArray`

[line 1411](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1411)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::getPrebuildEx`

[line 1412](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1412)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::buildEx`

[line 1413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1413)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::live`

[line 1415](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1415)

What this frame's instances do (PrepareOmmLocked).

### field `redefinition::Raytracing::OmmMemory::keepNonOpaque`

[line 1416](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1416)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::announcedLine`

[line 1418](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1418)

What the log last said.

### field `redefinition::Raytracing::OmmMemory::capsWhy`

[line 1419](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1419)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::wanted`

[line 1420](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1420)

(with the comment of the run above)

### struct `redefinition::Raytracing::OmmMemory::Alpha`

[line 1422](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1422)

A texture's coverage (the alpha of its 64 x 64 pixels) and its hash, by layer.

### field `redefinition::Raytracing::OmmMemory::Alpha::bytes`

[line 1425](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1425)

A byte a pixel, rows from the top; their hash.

### field `redefinition::Raytracing::OmmMemory::Alpha::hash`

[line 1426](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1426)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::alpha`

[line 1429](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1429)

The coverages by layer, and how often any of them changed.

### field `redefinition::Raytracing::OmmMemory::alphaChanges`

[line 1430](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1430)

(with the comment of the run above)

### struct `redefinition::Raytracing::OmmMemory::Source`

[line 1432](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1432)

The texture coordinates of the meshes a cut-out instance may use, by their id.

### field `redefinition::Raytracing::OmmMemory::Source::triangles`

[line 1435](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1435)

Per triangle its three corners' coordinates; their hash.

### field `redefinition::Raytracing::OmmMemory::Source::uvHash`

[line 1436](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1436)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::sources`

[line 1440](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1440)

The meshes' coordinates by id; the meshes cut-out instances use
(OmmCollectCutoutMeshesLocked).

### field `redefinition::Raytracing::OmmMemory::cutoutMeshes`

[line 1441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1441)

(with the comment of the run above)

### struct `redefinition::Raytracing::OmmMemory::Set`

[line 1444](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1444)

A set: a baked mesh's micromaps, shared by the meshes with the same texture
coordinates and texture.

### field `redefinition::Raytracing::OmmMemory::Set::key`

[line 1448](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1448)

Its key (coordinates, coverage and level), its micromap array, each triangle's
micromap or uniform state, and the counts by level the structures name.

### field `redefinition::Raytracing::OmmMemory::Set::array`

[line 1449](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1449)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::Set::triangleIndex`

[line 1450](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1450)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::Set::usage`

[line 1451](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1451)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::Set::data`

[line 1453](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1453)

Until the array's build is recorded.

### field `redefinition::Raytracing::OmmMemory::Set::descs`

[line 1454](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1454)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::Set::arrayBuilt`

[line 1455](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1455)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::Set::refs`

[line 1456](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1456)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::Set::idleSince`

[line 1459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1459)

The update count it was last held at: a set nobody holds goes after a while, so
that a mesh handed over again finds its set.

### field `redefinition::Raytracing::OmmMemory::Set::arrayBytes`

[line 1460](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1460)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::sets`

[line 1464](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1464)

The sets by id, their ids by key, the next id; the count of updates (OmmUpdateLocked,
OmmIdleLocked), which the sets' and the switch-off's waits are counted in.

### field `redefinition::Raytracing::OmmMemory::byKey`

[line 1465](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1465)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::nextSet`

[line 1466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1466)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::updates`

[line 1467](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1467)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::offTracking`

[line 1470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1470)

While the micromaps are switched off: since which update, and whether the meshes
that have them were queued to be built plain.

### field `redefinition::Raytracing::OmmMemory::offDropped`

[line 1471](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1471)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::offSince`

[line 1472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1472)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::arrays`

[line 1473](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1473)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::poolSetUp`

[line 1474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1474)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::wantedMeshes`

[line 1476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1476)

Meshes asked for and not yet attached: the mesh and the layer, by the set's key.

### field `redefinition::Raytracing::OmmMemory::waiting`

[line 1477](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1477)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::toAttach`

[line 1478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1478)

(with the comment of the run above)

### struct `redefinition::Raytracing::OmmMemory::Job`

[line 1480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1480)

The baker's thread: jobs in, results out.

### field `redefinition::Raytracing::OmmMemory::Job::key`

[line 1484](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1484)

The set's key, the mesh's coordinates and the texture's coverage to bake, the
bake's settings, and the epoch it was asked in.

### field `redefinition::Raytracing::OmmMemory::Job::triangles`

[line 1485](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1485)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::Job::alpha`

[line 1486](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1486)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::Job::settings`

[line 1487](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1487)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::Job::epoch`

[line 1488](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1488)

(with the comment of the run above)

### struct `redefinition::Raytracing::OmmMemory::Result`

[line 1491](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1491)

A bake done, for the render thread to make a set of.

### field `redefinition::Raytracing::OmmMemory::Result::key`

[line 1494](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1494)

The job's key, the micromaps baked, the job's epoch, and the bake's time.

### field `redefinition::Raytracing::OmmMemory::Result::baked`

[line 1495](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1495)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::Result::epoch`

[line 1496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1496)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::Result::ms`

[line 1497](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1497)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::jobLock`

[line 1501](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1501)

Under jobLock, the jobs and the results, the thread woken by jobSignal; whether the
thread runs; the epoch, counted up by Reset, which drops what was asked before.

### field `redefinition::Raytracing::OmmMemory::jobSignal`

[line 1502](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1502)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::jobs`

[line 1503](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1503)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::results`

[line 1504](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1504)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::workerStarted`

[line 1505](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1505)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::metMeshes`

[line 1508](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1508)

What was done since the device came: for the status and the log.

### field `redefinition::Raytracing::OmmMemory::bakes`

[line 1509](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1509)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::bakeMs`

[line 1510](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1510)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::microTriangles`

[line 1511](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1511)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::ommEntries`

[line 1512](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1512)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::uniformTriangles`

[line 1513](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1513)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmMemory::builtTriangles`

[line 1514](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1514)

(with the comment of the run above)

### function `redefinition::Raytracing::OmmMemory::Reset`

[line 1517](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1517)

All of it let go of with the device's objects (ReleaseLocked); bakes in flight
dropped by the new epoch.

### field `redefinition::Raytracing::omm`

[line 1520](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1520)

The opacity micromaps' state on this device.

### field `redefinition::Raytracing::ommMeshes`

[line 1523](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1523)

The status's numbers: meshes with micromaps, the arrays' bytes and the triangles in
them, under statusLock.

### field `redefinition::Raytracing::ommBytes`

[line 1524](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1524)

(with the comment of the run above)

### field `redefinition::Raytracing::ommBakes`

[line 1525](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1525)

(with the comment of the run above)

### field `redefinition::Raytracing::ommBakeMs`

[line 1526](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1526)

(with the comment of the run above)

### field `redefinition::Raytracing::textures`

[line 1527](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1527)

(with the comment of the run above)

### field `redefinition::Raytracing::meshSlotsFull`

[line 1529](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1529)

The descriptor slots ran out once on this device (logged once).

### field `redefinition::Raytracing::nextEviction`

[line 1530](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1530)

(with the comment of the run above)

### field `redefinition::Raytracing::handOverGeneration`

[line 1540](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1540)

The generation the managed side hands over for (HandOverFor), UINT32\_MAX until
it says: a mesh, material, texture or scene it hands over for another than the
service's own carries ids of a device let go of, which it resends under new ids
once it sees the new generation -- built, they would never be released. Read
and changed under handOverLock, as generation is changed.

### function `redefinition::Raytracing::HandOverCurrentLocked`

[line 1543](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1543)

Whether what the main thread hands over now is for the service's generation, under
handOverLock.

### field `redefinition::Raytracing::statusLock`

[line 1551](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1551)

The lock of the status's numbers below, which the main thread reads without the
mutex; the last problem (SetProblem); the frames traced, not the further traces; the
frames Ray Reconstruction evaluated.

### field `redefinition::Raytracing::lastProblem`

[line 1552](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1552)

(with the comment of the run above)

### field `redefinition::Raytracing::frames`

[line 1553](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1553)

(with the comment of the run above)

### field `redefinition::Raytracing::reconstructed`

[line 1554](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1554)

(with the comment of the run above)

### field `redefinition::Raytracing::reconstructGuidesMs`

[line 1557](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1557)

Ray Reconstruction's GPU time (RaytracingReconstruct.cpp): its guide pass and its
evaluation, summed over the frames since the last line said so.

### field `redefinition::Raytracing::reconstructEvaluateMs`

[line 1558](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1558)

(with the comment of the run above)

### field `redefinition::Raytracing::reconstructTimed`

[line 1559](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1559)

(with the comment of the run above)

### field `redefinition::Raytracing::frameGuidesMs`

[line 1561](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1561)

The same for the guide pass inside the raytraced frame (WriteFrameGuidesLocked).

### field `redefinition::Raytracing::frameGuidesTimed`

[line 1562](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1562)

(with the comment of the run above)

### field `redefinition::Raytracing::regenerated`

[line 1563](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1563)

(with the comment of the run above)

### field `redefinition::Raytracing::liveMeshes`

[line 1564](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1564)

(with the comment of the run above)

### field `redefinition::Raytracing::lastInstances`

[line 1565](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1565)

(with the comment of the run above)

### field `redefinition::Raytracing::lastBuilt`

[line 1566](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1566)

(with the comment of the run above)

### field `redefinition::Raytracing::slowFramesLogged`

[line 1567](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1567)

(with the comment of the run above)

### field `redefinition::Raytracing::bigBuildsLogged`

[line 1568](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1568)

(with the comment of the run above)

### field `redefinition::Raytracing::bigBuildsTimedLogged`

[line 1569](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1569)

(with the comment of the run above)

### field `redefinition::Raytracing::meshBuildCount`

[line 1574](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1574)

The meshes the last frame that built any built, the CPU's time the latest frame
took on them, the GPU's of the last frame timed that changed structures and how
many were; the memory the meshes' structures and their geometry take, and what the
pools and the slots' build buffers hold in all.

### field `redefinition::Raytracing::meshBuildCpuMs`

[line 1575](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1575)

(with the comment of the run above)

### field `redefinition::Raytracing::meshBuildGpuMs`

[line 1576](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1576)

(with the comment of the run above)

### field `redefinition::Raytracing::meshBuildsTimed`

[line 1577](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1577)

(with the comment of the run above)

### field `redefinition::Raytracing::blasBytes`

[line 1578](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1578)

(with the comment of the run above)

### field `redefinition::Raytracing::geometryBytes`

[line 1579](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1579)

(with the comment of the run above)

### field `redefinition::Raytracing::buildReservedBytes`

[line 1580](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1580)

(with the comment of the run above)

### field `redefinition::Raytracing::clusteredMeshes`

[line 1582](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1582)

The meshes built from RTX Mega Geometry's clusters since the proxy loaded.

### field `redefinition::Raytracing::buildMs`

[line 1583](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1583)

(with the comment of the run above)

### field `redefinition::Raytracing::traceMs`

[line 1584](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1584)

(with the comment of the run above)

### field `redefinition::Raytracing::extraBuildMs`

[line 1586](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1586)

The same of the last extra trace (the ocean's), timed apart.

### field `redefinition::Raytracing::extraTraceMs`

[line 1587](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1587)

(with the comment of the run above)

### field `redefinition::Raytracing::builtSceneSlot`

[line 1590](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1590)

The last scene built: its slot and frame, for a further trace of that frame.
The scene's structure (tlas) is one; no other build comes between.

### field `redefinition::Raytracing::builtSceneSlotNumber`

[line 1591](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1591)

(with the comment of the run above)

### field `redefinition::Raytracing::builtSceneFrame`

[line 1592](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1592)

(with the comment of the run above)

### field `redefinition::Raytracing::builtSceneInstances`

[line 1593](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1593)

(with the comment of the run above)

### field `redefinition::Raytracing::kRtPassTimings`

[line 1594](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing.h#L1594)

(with the comment of the run above)

