# src/Raytracing/RtNative.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs)

### class `ReDefinition.Raytracing.RtNative`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L19)

The proxy's raytracing service (src/DxgiProxy/Raytracing.h), as the managed
side reaches it: exports called from the main thread, and packets for the
render events 30 (a frame) and 31 (DLSS Ray Reconstruction); event 32 frees
Ray Reconstruction's resources once it is no longer used, event 33 what the
frames made once raytracing is no longer used.

Free of KSP's types, like everything in this folder but the sources that
collect KSP's scene: the raytracing test player compiles it on its own.

Its constants and the packets' layouts are the contract's
(src/DxgiProxy/RaytracingShaders/RtContract.h, RT\_&lt;NAME&gt;), which
tests/ReDefinition.Tests holds them to (RtContractTests).

### constant `ReDefinition.Raytracing.RtNative.Proxy`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L22)

The proxy the exports are in, the game's dxgi.dll next to KSP\_x64.exe.

### constant `ReDefinition.Raytracing.RtNative.FrameEvent`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L25)

The render events' ids for RenderEvent: a frame, Ray Reconstruction, and the two releases.

### constant `ReDefinition.Raytracing.RtNative.ReconstructEvent`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L26)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.ReconstructReleaseEvent`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L27)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.ReleaseEvent`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L28)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.MeshMagic`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L31)

Each structure's second word, which the proxy checks to reject what is not one of them.

### constant `ReDefinition.Raytracing.RtNative.MaterialMagic`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L32)

'KSRA', in a MaterialDesc

### constant `ReDefinition.Raytracing.RtNative.FrameMagic`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L33)

'KSRF', in a FramePacket

### constant `ReDefinition.Raytracing.RtNative.ReconstructMagic`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L34)

'KSRR', in a ReconstructPacket

### constant `ReDefinition.Raytracing.RtNative.FlagSameFrame`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L40)

A frame's flags (FramePacket.Flags, ReconstructPacket.Flags; Raytracing.h, kRtFrame\*, says what each does):
same frame (accepted without effect), reset the history, denoise, motion vectors given, Ray
Reconstruction's guides, a further trace (the ocean's), water, the water's normals for the probe, the
G-buffer's smoothness from legacy shaders, the surfaces' intent, and the clouds' shadow alone.

### constant `ReDefinition.Raytracing.RtNative.FlagReset`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L41)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.FlagDenoise`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L42)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.FlagMotionVectors`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L43)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.FlagGuides`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L44)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.FlagExtra`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L45)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.FlagWater`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L46)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.FlagWaterNormals`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L47)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.FlagLegacySmoothness`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L48)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.FlagSurfaceIntent`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L49)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.FlagCloudShadow`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L50)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.SignalSun`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L54)

The signals a frame traces (FramePacket.Signals), each into its output slot: the sun's visibility, the
ambient occlusion, the diffuse and the specular light, and the light to add to a forward-rendered frame.

### constant `ReDefinition.Raytracing.RtNative.SignalOcclusion`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L55)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.SignalDiffuse`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L56)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.SignalSpecular`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L57)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.SignalForwardLight`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L58)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.InputDepth`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L62)

The input slots of FramePacket.Inputs: the depth as Direct3D's clip-space z, the G-buffer in Unity's
layout, the motion vectors, and the sky as a latitude-longitude image.

### constant `ReDefinition.Raytracing.RtNative.InputGBuffer0`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L63)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.InputGBuffer1`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L64)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.InputGBuffer2`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L65)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.InputMotion`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L66)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.InputEnvironment`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L67)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.InputInstances`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L69)

Instances the GPU made, three texels each, InstancesPerRow to a row (Raytracing.h).

### constant `ReDefinition.Raytracing.RtNative.InputClouds`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L71)

The main body's cloud layer (RtEveClouds; RtContract.h, RT\_INPUT\_CLOUDS).

### constant `ReDefinition.Raytracing.RtNative.InstanceTerrain`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L73)

Instance flags (Raytracing.h, kRtInstance\*).

### constant `ReDefinition.Raytracing.RtNative.InstanceScenery`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L74)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.InstancesPerRow`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L75)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.AnyFrame`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L77)

Instances and groups for every frame without its own.

### constant `ReDefinition.Raytracing.RtNative.OutputSun`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L81)

The output slots of FramePacket.Outputs, one for each signal; Surface and SurfaceMode the surfaces as their
materials mean them and how each pixel's were found (FlagSurfaceIntent).

### constant `ReDefinition.Raytracing.RtNative.OutputDiffuse`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L82)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.OutputSpecular`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L83)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.OutputOcclusion`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L84)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.OutputForwardLight`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L85)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.OutputSurface`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L86)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.OutputSurfaceMode`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L87)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.OutputForwardRatio`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L90)

Without a G-buffer: how the diffuse light changes the frame's colour (Raytracing.hlsl,
ForwardLight).

### constant `ReDefinition.Raytracing.RtNative.SurfaceKeep`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L93)

How a material's shine is meant (RtMaterialIntent; RtContract.h, RT\_SURFACE\_\*).

### constant `ReDefinition.Raytracing.RtNative.SurfaceDry`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L94)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.SurfaceLegacy`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L95)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.SurfaceFixed`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L96)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.SurfaceUnityLegacy`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L97)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.SurfaceWater`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L98)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.SurfaceMissed`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L99)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.SurfaceGround`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L100)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtNative.MaterialTextureSize`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L103)

The material textures' side in texels: each material's main texture, copied small into one layer.

### constant `ReDefinition.Raytracing.RtNative.MaxMaterialTextures`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L105)

As Raytracing.h: a Direct3D 12 texture array's most layers.

### struct `ReDefinition.Raytracing.RtNative.MeshDesc`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L108)

A mesh for KspRtSetMesh, as RtMeshDesc in Raytracing.h; the proxy copies the arrays before the call returns.

### field `ReDefinition.Raytracing.RtNative.MeshDesc.Size`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L114)

Its size in bytes and MeshMagic, the id this side gives the mesh, the counts, Flags reserved (0); then
VertexCount positions and normals (three floats each), texture coordinates (two, or zero for none),
and IndexCount indices, three per triangle.

### field `ReDefinition.Raytracing.RtNative.MeshDesc.Magic`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L115)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MeshDesc.Mesh`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L116)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MeshDesc.VertexCount`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L117)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MeshDesc.IndexCount`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L118)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MeshDesc.Flags`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L119)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MeshDesc.Positions`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L120)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MeshDesc.Normals`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MeshDesc.Uvs`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L122)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MeshDesc.Indices`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L123)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MeshDesc.Colors`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L125)

RGBA bytes a vertex, as Color32, or zero for white.

### struct `ReDefinition.Raytracing.RtNative.MaterialDesc`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L129)

A material for KspRtSetMaterial, as RtMaterialDesc in Raytracing.h.

### field `ReDefinition.Raytracing.RtNative.MaterialDesc.Size`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L134)

Its size in bytes and MaterialMagic, the id this side gives the material, and how its shine is meant
(Surface\*).

### field `ReDefinition.Raytracing.RtNative.MaterialDesc.Magic`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L135)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MaterialDesc.Material`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L136)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MaterialDesc.Flags`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L137)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MaterialDesc.AlbedoR, AlbedoG, AlbedoB, AlbedoA`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L141)

Linear albedo, and in A the alpha below which its texture cuts the surface out (0 for none); the
specular colour, the smoothness as Unity's standard shading takes it, the emitted radiance, and the
layer of the material textures (KspRtSetMaterialTexture), -1 for none.

### field `ReDefinition.Raytracing.RtNative.MaterialDesc.SpecularR, SpecularG, SpecularB`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L142)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MaterialDesc.Smoothness`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L143)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MaterialDesc.EmissionR, EmissionG, EmissionB`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L144)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MaterialDesc.Texture`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L145)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.MaterialDesc.VertexColour`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L148)

Above 0: the albedo is in Unity's colour space and the vertex colour times
this is added to it (RtTerrainColour); the texture is not used.

### field `ReDefinition.Raytracing.RtNative.MaterialDesc.GlossDivisor, GlossMean`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L152)

How its shine is meant is Flags (Surface\*); for the legacy families what the
G-buffer's smoothness or specular colour is divided by for the gloss, and the gloss
where no G-buffer gives it.

### field `ReDefinition.Raytracing.RtNative.MaterialDesc.DiffuseShare`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L155)

What of the frame's colour the forward light keeps as diffuse (RtDeferredLook);
0 for all of it.

### field `ReDefinition.Raytracing.RtNative.MaterialDesc.HighlightR, HighlightG, HighlightB, HighlightShape`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L157)

The sun's highlight the material's shader draws (RtForwardHighlight).

### struct `ReDefinition.Raytracing.RtNative.Instance`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L161)

One instance of a mesh in a frame (KspRtSetInstances), as RtInstance in Raytracing.h.

### field `ReDefinition.Raytracing.RtNative.Instance.M00, M01, M02, M03`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L165)

The 3x4 transform, rows first, from the mesh into camera-relative space.

### field `ReDefinition.Raytracing.RtNative.Instance.M10, M11, M12, M13`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L166)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.Instance.M20, M21, M22, M23`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L167)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.Instance.Mesh`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L169)

The mesh's and the material's ids, the ray mask (bits 0-7), and the flags (Instance\*).

### field `ReDefinition.Raytracing.RtNative.Instance.Material`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L170)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.Instance.Mask`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L171)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.Instance.Flags`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L172)

(with the comment of the run above)

### struct `ReDefinition.Raytracing.RtNative.GpuGroup`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L176)

A run of the GPU's instances, as RtGpuInstanceGroup in Raytracing.h.

### field `ReDefinition.Raytracing.RtNative.GpuGroup.Mesh`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L181)

The mesh and material its instances are, where the run starts in InputInstances and how long it is,
the ray mask and flags each instance takes; the reserved words 0.

### field `ReDefinition.Raytracing.RtNative.GpuGroup.Material`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L182)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.GpuGroup.First`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L183)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.GpuGroup.Count`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L184)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.GpuGroup.Mask`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L185)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.GpuGroup.Flags`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L186)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.GpuGroup.Reserved0`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L187)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.GpuGroup.Reserved1`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L188)

(with the comment of the run above)

### struct `ReDefinition.Raytracing.RtNative.FramePacket`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L193)

Event 30's packet, as RtFramePacket in Raytracing.h, which says each field's meaning in full: a frame to
trace. Matrices rows first, for column vectors and camera-relative positions.

### field `ReDefinition.Raytracing.RtNative.FramePacket.Size`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L198)

Its size in bytes and FrameMagic, the frame's index (the instances' and groups' frameIndex), its
flags (Flag\*), the size in pixels it is traced at, the signals it traces (Signal\*); Reserved 0.

### field `ReDefinition.Raytracing.RtNative.FramePacket.Magic`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L199)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.FrameIndex`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L200)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.Flags`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L201)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.Width`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L202)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.Height`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L203)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.Signals`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L204)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.Reserved`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L205)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.ClipToWorld`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L207)

The camera: clip to camera-relative world and back, and last frame's world to clip.

### field `ReDefinition.Raytracing.RtNative.FramePacket.WorldToClip`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L208)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.PrevWorldToClip`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L209)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.SunDirection`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L212)

Towards the sun with its angular radius in w, its radiance at the scene, linear, and the sky's where
no environment is given.

### field `ReDefinition.Raytracing.RtNative.FramePacket.SunColor`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L213)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.SkyColor`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L214)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.Params`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L217)

The occlusion's distance, the bounces, the diffuse and specular rays' distances, the samples' clamp,
and 1 for each of: an environment given, material textures, a G-buffer (RtCommon.hlsli, params0/1).

### field `ReDefinition.Raytracing.RtNative.FramePacket.BodySphere`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L219)

The main body: its centre relative to the camera and its radius, 0 for none.

### field `ReDefinition.Raytracing.RtNative.FramePacket.Ambient`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L222)

Unity's ambient light, which its shading added already, linear: facing up (w 1 where Unity shades in
gamma space), sideways, down.

### field `ReDefinition.Raytracing.RtNative.FramePacket.WorldToView`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L226)

The camera as AMD FSR Ray Regeneration takes it: the view looking down +z and the projection without
the jitter, rows first for row vectors; the previous position minus this one; the jitter in pixels;
the near and far planes.

### field `ReDefinition.Raytracing.RtNative.FramePacket.ViewToClip`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L227)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.CameraDelta`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L228)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.Jitter`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L229)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.DepthRange`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L230)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.Lights`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L234)

Up to two bodies lit by the sun as lights (RtReflectors): towards each with its angular radius, its
radiance with how far its shadow ray goes. LightParams: how many are used, 1 for gamma-space colours,
how strongly water mirrors the sun's disc, 1 where the sea is KSP's own.

### field `ReDefinition.Raytracing.RtNative.FramePacket.LightParams`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L235)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.NightLight`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L237)

The least diffuse light the forward light gives a point, as Unity's colours are.

### field `ReDefinition.Raytracing.RtNative.FramePacket.Planet`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L239)

The main body's albedo, linear, for rays that meet its sphere; w the time for KSP's own sea's waves.

### field `ReDefinition.Raytracing.RtNative.FramePacket.LightSurface`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L242)

Per light, its body's surface lit by the star (albedo times the star's colour), for a reflected ray
that meets its disc.

### field `ReDefinition.Raytracing.RtNative.FramePacket.Sea`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L245)

The sea's frame, fixed to the main body (RtCamera.Sea): a point on the sea
relative to the camera, its east and north, each with a w; all 0 for none.

### field `ReDefinition.Raytracing.RtNative.FramePacket.Clouds`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L247)

The main body's cloud layer (Raytracing.h, RtFramePacket.clouds; RtEveClouds).

### field `ReDefinition.Raytracing.RtNative.FramePacket.PrevWorldToClipFar`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L249)

PrevWorldToClip for what the bodies carry (Raytracing.h, prevWorldToClipFar).

### field `ReDefinition.Raytracing.RtNative.FramePacket.ShadowFade`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L252)

How Unity fades the sun's shadow out in forward rendering (Raytracing.h,
RtFramePacket.shadowFade; RtCamera.ShadowFadeRead), and the meadow's shade (RtCamera.FillPacket).

### field `ReDefinition.Raytracing.RtNative.FramePacket.Inputs`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L253)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.FramePacket.Outputs`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L254)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtNative.FramePacket.CopyFrom(FramePacket)`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L257)

PacketRing's copy into its one boxed packet: the arrays by reference, which marshalling then copies.

### method `ReDefinition.Raytracing.RtNative.FramePacket.CopyTo(FramePacket)`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L263)

Into `target`, whose arrays are its own: every field, the arrays' contents.

### struct `ReDefinition.Raytracing.RtNative.ReconstructPacket`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L303)

Event 31's packet, as RtReconstructPacket in Raytracing.h: DLSS Ray
Reconstruction for the frame whose raytracing made its guides.

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Size`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L309)

Its size in bytes and ReconstructMagic, the FrameIndex of the raytraced frame whose guides it takes,
FlagReset and FlagLegacySmoothness, the render and output sizes in pixels, sl::DLSSMode's and
sl::DLSSDPreset's values; the reserved words 0.

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Magic`

[line 310](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L310)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.FrameIndex`

[line 311](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L311)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Flags`

[line 312](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L312)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.RenderWidth`

[line 313](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L313)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.RenderHeight`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L314)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.OutputWidth`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L315)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.OutputHeight`

[line 316](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L316)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Mode`

[line 317](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L317)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Preset`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L318)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Reserved0`

[line 319](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L319)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Reserved1`

[line 320](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L320)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.ClipToWorld`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L325)

ClipToWorld as the raytraced frame had it, for the guides; the other matrices as Streamline's
constants take them, without the jitter, the view looking down +z; the jitter in pixels and the
motion vectors' scale to Streamline's normalised units; the camera's axes, its planes and its
vertical field of view.

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.ViewToClip`

[line 326](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L326)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.ClipToView`

[line 327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L327)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.ClipToPrevClip`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L328)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.PrevClipToClip`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L329)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.WorldToView`

[line 330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L330)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.ViewToWorld`

[line 331](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L331)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Jitter`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L332)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.MotionScale`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L333)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Up`

[line 334](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L334)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Right`

[line 335](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L335)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Forward`

[line 336](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L336)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.NearPlane`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L337)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.FarPlane`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L338)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.VerticalFov`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L339)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Reserved2`

[line 340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L340)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Colour`

[line 344](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L344)

The textures' native pointers: the noisy frame at the render size, the depth, the motion vectors,
the G-buffer and the reflections for guides where the raytraced frame made none (the mod leaves them
zero), and the output at the output size.

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Depth`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L345)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Motion`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L346)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.GBuffer0`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L347)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.GBuffer1`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L348)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.GBuffer2`

[line 349](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L349)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Specular`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L350)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.ReconstructPacket.Output`

[line 351](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L351)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtNative.ReconstructPacket.CopyFrom(ReconstructPacket)`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L354)

PacketRing's copy into its one boxed packet: the arrays by reference, which marshalling then copies.

### method `ReDefinition.Raytracing.RtNative.NewReconstructPacket`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L361)

A Ray Reconstruction packet with its size, magic and arrays in place, the rest for the caller to fill.

### method `ReDefinition.Raytracing.RtNative.NewFramePacket`

[line 383](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L383)

A frame packet with its size, magic and arrays in place, the rest for the caller to fill.

### method `ReDefinition.Raytracing.RtNative.KspRtAvailable(StringBuilder,int)`

[line 418](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L418)

Whether raytracing runs here: 1 ready, 0 no device yet, -1 not possible; the reason in buffer.

### method `ReDefinition.Raytracing.RtNative.KspRtStructSizes(uint,uint,uint)`

[line 422](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L422)

The proxy's sizes of MeshDesc, MaterialDesc and Instance, and FramePacket's as the result (Ready).

### method `ReDefinition.Raytracing.RtNative.KspRtSetMesh(MeshDesc)`

[line 426](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L426)

A mesh under its id, copied before the call returns: 1 taken, 0 rejected (KspRtStatus says why).

### method `ReDefinition.Raytracing.RtNative.KspRtReleaseMesh(int)`

[line 430](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L430)

Frees the mesh of that id.

### method `ReDefinition.Raytracing.RtNative.KspRtSetMaterial(MaterialDesc)`

[line 434](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L434)

A material under its id: 1 taken, 0 rejected.

### method `ReDefinition.Raytracing.RtNative.KspRtReleaseMaterial(int)`

[line 438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L438)

Frees the material of that id.

### method `ReDefinition.Raytracing.RtNative.KspRtSetMaterialTexture(int,byte[],int)`

[line 442](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L442)

A layer of the material textures: size by size RGBA8 pixels, sRGB, rows from the top; 1 taken.

### method `ReDefinition.Raytracing.RtNative.KspRtSetInstances(Instance[],int,uint)`

[line 446](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L446)

The instances of the frame frameIndex (AnyFrame: of every frame without its own), copied: 1 taken.

### method `ReDefinition.Raytracing.RtNative.KspRtSetGpuGroups(GpuGroup[],int,uint)`

[line 450](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L450)

The groups of the GPU's instances for the frame frameIndex, as KspRtSetInstances takes its instances.

### method `ReDefinition.Raytracing.RtNative.KspRtStatus(StringBuilder,int)`

[line 455](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L455)

The service's status line into buffer; returns its generation, which changes with the device, when the
meshes are to be handed over again.

### method `ReDefinition.Raytracing.RtNative.KspRtGeneration`

[line 460](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L460)

The service's generation, and the one this side's ids are of (Raytracing.h,
HandOverFor): what is handed over for an old one is dropped.

### method `ReDefinition.Raytracing.RtNative.KspRtHandOverFor(uint)`

[line 464](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L464)

Tells the service which generation the ids handed over from now on are of.

### method `ReDefinition.Raytracing.RtNative.KspRtPassTimings(float[],int)`

[line 469](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L469)

Each pass's GPU time in milliseconds by signal bit, the radiance cache's in 5 and the denoiser's in 6,
up to count of them.

### method `ReDefinition.Raytracing.RtNative.KspRtReconstructionAvailable(StringBuilder,int)`

[line 473](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L473)

Whether DLSS Ray Reconstruction runs: 1 yes, 0 no, with the reason in buffer.

### method `ReDefinition.Raytracing.RtNative.KspRtReconstructedFrames`

[line 477](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L477)

How many frames Ray Reconstruction has reconstructed since the proxy started.

### method `ReDefinition.Raytracing.RtNative.KspRtReconstructPacketSize`

[line 481](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L481)

The proxy's size of ReconstructPacket, checked against this side's before the first.

### method `ReDefinition.Raytracing.RtNative.KspFgGetRenderEventFunc`

[line 485](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L485)

The proxy's render event callback, which every event id here goes through (shared with frame generation).

### field `ReDefinition.Raytracing.RtNative.probed`

[line 490](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L490)

Whether Ready probed the proxy yet, why raytracing cannot run if the probe found it so (null if not), and
the render event callback it found.

### field `ReDefinition.Raytracing.RtNative.problem`

[line 491](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L491)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtNative.renderEvent`

[line 492](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L492)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtNative.Ready(string)`

[line 497](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L497)

Whether the proxy offers raytracing here, and why not. Probed once for the
layout; the service's own readiness is asked each time, as the device comes
later than the process.

### property `ReDefinition.Raytracing.RtNative.RenderEvent`

[line 533](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtNative.cs#L533)

The proxy's render event callback for IssuePluginEventAndData, zero until Ready found matching layouts.

