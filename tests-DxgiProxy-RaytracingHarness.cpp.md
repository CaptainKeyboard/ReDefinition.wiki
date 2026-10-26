# tests/DxgiProxy/RaytracingHarness.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp)

## struct `Vec3`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L74)

A point or direction in double precision, as the CPU's references take it.

### field `Vec3::x`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L77)

Its components, in Unity's axes (y up).

## struct `Mat4`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L92)

Rows first, for column vectors.

### field `Mat4::m`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L95)

The sixteen elements, row by row.

### function `Mat4::at(int r ,int c)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L97)

The element in row r and column c, to write.

### function `Mat4::at(int r ,int c#2)`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L99)

The element in row r and column c, to read.

## struct `Mesh`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L190)

A test mesh: the id it is handed to the proxy under, its data as RtMeshDesc takes it,
and its buffers for the rasterised G-buffer (UploadMeshForRaster).

### field `Mesh::id`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L193)

The id; three floats a vertex for the positions and for the normals.

### field `Mesh::positions`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L194)

(with the comment of the run above)

### field `Mesh::normals`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L195)

(with the comment of the run above)

### field `Mesh::uvs`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L196)

two a vertex, or none

### field `Mesh::colors`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L197)

RGBA bytes a vertex, or none

### field `Mesh::indices`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L198)

(with the comment of the run above)

### field `Mesh::vertexBuffer`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L199)

(with the comment of the run above)

### field `Mesh::indexBuffer`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L200)

(with the comment of the run above)

## struct `Instance`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L205)

An instance of a test mesh: drawn into the G-buffer with its albedo, smoothness and
specular, and handed to the proxy camera-relative (SendInstances).

### field `Instance::mesh`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L208)

The ids of its mesh and its material.

### field `Instance::material`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L209)

(with the comment of the run above)

### field `Instance::position`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L210)

in the world, in double precision

### field `Instance::scale`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L211)

(with the comment of the run above)

### field `Instance::albedo`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L212)

(with the comment of the run above)

### field `Instance::smoothness`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L213)

(with the comment of the run above)

### field `Instance::specular`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L215)

The G-buffer's specular colour, grey.

### field `Instance::flags`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L217)

RtInstance's flags (kRtInstance\*).

### field `Instance::hasMatrix`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L219)

A full transform in place of position and scale, rows first, mesh to world.

### field `Instance::matrix`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L220)

(with the comment of the run above)

## struct `Camera`

[line 372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L372)

The test camera, as Unity's would be: where it is and looks, its projection, and the
matrices the packets take (Update).

### field `Camera::position`

[line 376](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L376)

In the world; the vertical field of view in radians, the near and far planes; the
camera-relative world to clip space, and back.

### field `Camera::target`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L377)

(with the comment of the run above)

### field `Camera::fov`

[line 378](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L378)

(with the comment of the run above)

### field `Camera::nearPlane`

[line 379](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L379)

(with the comment of the run above)

### field `Camera::farPlane`

[line 380](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L380)

(with the comment of the run above)

### field `Camera::worldToClip`

[line 381](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L381)

camera-relative

### field `Camera::clipToWorld`

[line 382](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L382)

(with the comment of the run above)

### function `Camera::Update`

[line 385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L385)

The matrices from the position, target and projection, at the frame's aspect.

## struct `DrawConstants`

[line 455](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L455)

cbuffer Draw of kGBufferShader, per instance.

### field `DrawConstants::worldToClip`

[line 459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L459)

The camera's matrix, the instance's camera-relative transform, its albedo, and its
smoothness and specular grey in x and y.

### field `DrawConstants::model`

[line 460](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L460)

(with the comment of the run above)

### field `DrawConstants::albedo`

[line 461](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L461)

(with the comment of the run above)

### field `DrawConstants::surface`

[line 462](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L462)

(with the comment of the run above)

## struct `GBuffer`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L466)

The rasterised G-buffer's textures, as the frame's inputs, and what draws them.

### field `GBuffer::depth`

[line 468](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L468)

R32\_FLOAT, the clip-space z

### field `GBuffer::gbuffer0`

[line 469](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L469)

R8G8B8A8\_UNORM

### field `GBuffer::gbuffer1`

[line 470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L470)

(with the comment of the run above)

### field `GBuffer::gbuffer2`

[line 471](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L471)

R10G10B10A2\_UNORM

### field `GBuffer::depthStencil`

[line 472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L472)

(with the comment of the run above)

### field `GBuffer::targets`

[line 473](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L473)

(with the comment of the run above)

### field `GBuffer::depthView`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L474)

(with the comment of the run above)

### field `GBuffer::vs`

[line 475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L475)

(with the comment of the run above)

### field `GBuffer::ps`

[line 476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L476)

(with the comment of the run above)

### field `GBuffer::layout`

[line 477](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L477)

(with the comment of the run above)

### field `GBuffer::constants`

[line 478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L478)

(with the comment of the run above)

### field `GBuffer::depthState`

[line 479](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L479)

(with the comment of the run above)

### field `GBuffer::rasterizer`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L480)

(with the comment of the run above)

## struct `Proxy`

[line 700](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L700)

The proxy DLL loaded as Unity loads it, and the exports the harness calls.

### field `Proxy::module`

[line 703](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L703)

The loaded dxgi.dll.

### function `Proxy::int(* available)`

[line 705](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L705)

KspRtAvailable: 1 ready, 0 no device yet, -1 not possible, the reason in the text.

### function `Proxy::int(* structSizes)`

[line 708](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L708)

KspRtStructSizes: the mesh's, the material's and the instance's sizes as the proxy has
them; the frame packet's returned.

### function `Proxy::int(* setMesh)`

[line 710](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L710)

Raytracing::SetMesh.

### function `Proxy::void(* releaseMesh)`

[line 712](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L712)

Raytracing::ReleaseMesh.

### function `Proxy::int(* setMaterial)`

[line 714](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L714)

Raytracing::SetMaterial.

### function `Proxy::int(* setMaterialTexture)`

[line 716](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L716)

Raytracing::SetMaterialTexture: a layer of the material textures, RGBA8.

### function `Proxy::int(* setInstances)`

[line 718](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L718)

Raytracing::SetInstances.

### function `Proxy::int(* setGpuGroups)`

[line 720](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L720)

Raytracing::SetGpuGroups: the GPU instance groups of a frame.

### function `Proxy::void(* passTimings)`

[line 722](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L722)

Raytracing::PassTimings.

### function `Proxy::int(* reconstructionAvailable)`

[line 724](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L724)

Raytracing::ReconstructionAvailable.

### function `Proxy::int(* status)`

[line 726](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L726)

Raytracing::Status.

### function `Proxy::void(* timings)`

[line 728](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L728)

Raytracing::Timings: the last frame's build and trace on the GPU.

### function `Proxy::void(* event)`

[line 731](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L731)

The render event callback (KspFgGetRenderEventFunc) Unity calls, with the event's id
and its data.

### function `Proxy::Load(T & function ,const char * name)`

[line 734](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L734)

An export by name into the function pointer; false where the DLL has none.

### function `Proxy::Status`

[line 742](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L742)

The service's status line (Raytracing::Status).

### function `Proxy::Reconstructed`

[line 750](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L750)

The status's count of reconstructed frames.

## struct `Outputs`

[line 792](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L792)

The frame's output textures, by the slot each signal writes.

### field `Outputs::visibility`

[line 796](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L796)

The sun's visibility, the diffuse light, the reflections, the occlusion, the forward
light, the surface's intent and its mode, the camera rays' check.

### field `Outputs::diffuse`

[line 797](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L797)

u1

### field `Outputs::specular`

[line 798](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L798)

u2

### field `Outputs::occlusion`

[line 799](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L799)

u3

### field `Outputs::forward`

[line 800](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L800)

u4

### field `Outputs::surface`

[line 801](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L801)

u5

### field `Outputs::surfaceMode`

[line 802](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L802)

u6

### field `Outputs::primary`

[line 803](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L803)

u7, R32G32B32A32\_FLOAT

## struct `Lighting`

[line 823](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L823)

What a frame traces besides the camera, with the defaults of the shadow checks.

### field `Lighting::sunColor`

[line 826](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L826)

The sun's radiance and the sky's (RtFramePacket sunColor, skyColor), linear rgb.

### field `Lighting::sky`

[line 827](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L827)

(with the comment of the run above)

### field `Lighting::ambient`

[line 829](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L829)

Unity's ambient light a forward frame has already: facing up, sideways, down.

### field `Lighting::aoDistance`

[line 830](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L830)

(with the comment of the run above)

### field `Lighting::bounces`

[line 831](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L831)

(with the comment of the run above)

### field `Lighting::diffuseDistance`

[line 832](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L832)

(with the comment of the run above)

### field `Lighting::specularDistance`

[line 833](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L833)

(with the comment of the run above)

### field `Lighting::clamp`

[line 834](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L834)

(with the comment of the run above)

### field `Lighting::environment`

[line 835](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L835)

(with the comment of the run above)

### field `Lighting::gpuInstances`

[line 837](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L837)

Instances the GPU made, in t7's layout (Raytracing.h, kRtInputInstances).

### field `Lighting::flags`

[line 838](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L838)

(with the comment of the run above)

### field `Lighting::body`

[line 840](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L840)

The main body as a sphere, centre in the world, radius; radius 0 for none.

### field `Lighting::materialTextures`

[line 842](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L842)

Whether the materials' small textures are read (RtFramePacket params[6]).

### field `Lighting::gbuffer`

[line 845](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L845)

Whether the service reads the G-buffer, or takes the surface from its own rays
as it does for forward rendering.

### field `Lighting::previous`

[line 848](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L848)

The previous frame's world-to-clip in this frame's camera-relative space; this
frame's where not given.

### field `Lighting::width`

[line 850](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L850)

The width the packet gives, kWidth where 0; the textures stay kWidth wide.

### field `Lighting::lights`

[line 853](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L853)

The bodies the sun lights, as RtFramePacket has them: per light the direction
and angular radius, the colour and the shadow ray's reach; how many.

### field `Lighting::lightCount`

[line 854](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L854)

(with the comment of the run above)

### field `Lighting::gamma`

[line 856](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L856)

Whether Unity's colours are gamma-space values (RtFramePacket lightParams y).

### field `Lighting::planet`

[line 858](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L858)

The main body's albedo (RtFramePacket planet).

### field `Lighting::lightSurface`

[line 860](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L860)

Per light its surface lit by the star (RtFramePacket lightSurface).

### field `Lighting::sunMirror`

[line 862](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L862)

How strongly water mirrors the sun's disc (RtFramePacket lightParams z).

### field `Lighting::stockSea`

[line 865](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L865)

Whether the main body's sea is KSP's own (RtFramePacket lightParams w), and the
time its waves run on (planet w).

### field `Lighting::time`

[line 866](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L866)

(with the comment of the run above)

### field `Lighting::sea`

[line 869](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L869)

The sea's frame (RtFramePacket sea): a point on the sea in the world, its east
and north; none where sea[4..6] is zero.

### field `Lighting::cameraDelta`

[line 871](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L871)

The camera's previous position less this one (RtFramePacket.cameraDelta).

## struct `Frame`

[line 1015](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1015)

A frame read back for the checks (ReadFrame).

### field `Frame::depth`

[line 1018](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1018)

The depth and the packed G-buffer normals, a value a pixel.

### field `Frame::normals`

[line 1019](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1019)

(with the comment of the run above)

### field `Frame::visibility`

[line 1020](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1020)

four halves a texel

### field `Frame::primary`

[line 1021](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1021)

four floats a texel

### variable `kWidth`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L40)

The frame's size in pixels, and the render event a frame goes through (event 30).

### variable `kHeight`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L41)

(with the comment of the run above)

### variable `kFrameEvent`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L42)

(with the comment of the run above)

### variable `failures`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L45)

The checks failed so far; main returns 1 where any did.

### function `Check(bool passed ,const char * what ,const std string & detail)`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L48)

A check's line, PASS or FAIL, with what it checks and what it found; a failure counted.

### function `Fatal(const char * what ,HRESULT hr)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L56)

A failure that ends the run, with its HRESULT; 1, for main to return.

### function `NextToExecutable(const wchar_t * name)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L63)

The path of a file of that name in the harness executable's folder.

### function `Dot(Vec3 a ,Vec3 b)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L83)

The dot product of the two.

### function `Cross(Vec3 a ,Vec3 b)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L85)

The cross product a x b.

### function `Length(Vec3 a)`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L87)

The vector's euclidean length.

### function `Normalize(Vec3 a)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L89)

The vector scaled to length 1; not for a zero vector.

### function `Multiply(const Mat4 & a ,const Mat4 & b)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L103)

The product a \* b: b applies first to a column vector.

### function `Inverse(const Mat4 & a)`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L118)

The inverse of an invertible matrix.

### function `LookRotation(Vec3 forward ,Vec3 up)`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L153)

Unity's view space: right-handed, the camera looking down -z; here without the
camera's position, which camera-relative space has taken out.

### function `Perspective(double verticalFov ,double aspect ,double nearPlane ,double farPlane)`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L167)

Reversed depth as Unity has it on Direct3D: 1 at the near plane, 0 at the far.

### function `ToFloats(const Mat4 & a ,float * out)`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L180)

The matrix as the packets take it: sixteen floats, rows first.

### function `AddQuad(Mesh & mesh ,Vec3 a ,Vec3 b ,Vec3 c ,Vec3 d ,Vec3 n)`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L224)

A quad of the corners a to d in order, as two triangles with the normal n at each corner.

### function `MakeCube(int id)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L236)

A unit cube from -0.5 to 0.5.

### function `MakePlane(int id ,int cells)`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L252)

A unit square in the xz plane, facing up, split into cells so that no triangle is
so large that the rasteriser's and the ray's precision part ways at its far end.

### function `MakeTube(int id ,int segments ,int rings)`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L268)

A tube from -0.5 to 0.5 in y, of radius 0.5, closed at both ends: a vessel's part of
2 \* segments \* (rings + 1) triangles.

### function `LoadScene(const std wstring & path ,std map int ,Mesh & meshes ,std vector Instance & instances ,int firstId)`

[line 313](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L313)

A scene file from tools/export\_rt\_scene.py.

### function `RelativeTransform(const Instance & instance ,const Vec3 & camera ,float * out)`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L394)

The 3x4 from mesh to camera-relative space, rows first.

### variable `kGBufferShader`

[line 416](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L416)

The G-buffer's shaders, HLSL compiled at run time: depth as clip-space z, the albedo,
the specular grey and smoothness, the world normal as n \* 0.5 + 0.5, as Unity lays them out.

### function `CreateTarget(ID3D11Device * device ,DXGI_FORMAT format ,UINT bind ,ComPtr ID3D11Texture2D & out)`

[line 484](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L484)

A texture of the frame's size in that format, bound as asked.

### function `CreateGBuffer(ID3D11Device * device ,GBuffer & g)`

[line 500](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L500)

The G-buffer's textures and views, its shaders compiled, and its states: reversed depth
(GREATER), no culling.

### function `UploadMeshForRaster(ID3D11Device * device ,Mesh & mesh)`

[line 559](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L559)

The mesh's vertex buffer (position and normal interleaved) and index buffer for drawing.

### function `RenderGBuffer(ID3D11DeviceContext * context ,GBuffer & g ,const Camera & camera ,std map int ,Mesh & meshes ,const std vector Instance & instances)`

[line 586](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L586)

The G-buffer cleared (depth 0, the normal up) and every instance drawn into it.

### function `ReadTexture(ID3D11Device * device ,ID3D11DeviceContext * context ,ID3D11Texture2D * texture ,UINT texelSize ,std vector T & out)`

[line 639](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L639)

A texture's texels through a staging copy, rows packed, texelSize bytes each; false where
the copy could not be made or mapped.

### function `WriteBmp(const std wstring & path ,UINT width ,UINT height ,const std vector float & rgb)`

[line 664](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L664)

A greyscale or colour image as a 24-bit BMP.

### function `SendMesh(Proxy & proxy ,const Mesh & mesh)`

[line 759](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L759)

The mesh handed to the proxy (KspRtSetMesh); its answer, 1 where it took it.

### function `SendInstances(Proxy & proxy ,const std vector Instance & instances ,const Vec3 & camera)`

[line 777](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L777)

The instances handed over relative to the camera, every ray mask bit set, for every
frame (kRtAnyFrame).

### function `CreateOutputs(ID3D11Device * device ,Outputs & outputs)`

[line 807](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L807)

The output textures at the frame's size: half floats, the camera rays' check in full floats.

### function `SendFrame(Proxy & proxy ,const Camera & camera ,GBuffer & g ,Outputs & outputs ,Vec3 towardsSun ,float sunRadius ,uint32_t frameIndex ,uint32_t signals ,const Lighting & lighting Lighting)`

[line 877](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L877)

A frame through the render event as the mod sends it. It fills the packet with the camera, the sun and the
lighting's fields, and sets the G-buffer as the inputs and the outputs. The service copies
the results back before the call returns.

### function `RayBox(Vec3 origin ,Vec3 direction ,Vec3 centre ,const double scale)`

[line 950](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L950)

Where a ray from origin meets an axis-aligned box, or a negative value.

### function `ExpectedVisibility(const Camera & camera ,const std vector float & depth ,const std vector uint32_t & normals ,const std vector Instance & boxes ,Vec3 towardsSun)`

[line 978](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L978)

The sun's visibility the CPU expects at every pixel: the depth's position, off the
surface as the pass sets it off, against every box in the scene.

### function `ReadFrame(ID3D11Device * device ,ID3D11DeviceContext * context ,GBuffer & g ,Outputs & outputs ,Frame & frame)`

[line 1025](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1025)

The depth, the normals, the sun's visibility and the camera rays' check read back.

### function `CheckVisibility(const char * what ,const Frame & frame ,const std vector int & expected)`

[line 1035](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1035)

Compares the visibility with the CPU's, apart from pixels at a shadow's edge,
where one pixel's rasterised position and the CPU's differ by rounding.

### function `CheckPrimary(const char * what ,const Frame & frame)`

[line 1062](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1062)

The camera rays' hit distance (u7 x) against the depth's (u7 y): passes where 99.5 % of
the surface pixels agree within 0.1 %.

### function `SaveVisibility(const wchar_t * name ,const Frame & frame)`

[line 1091](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1091)

The sun's visibility as an image next to the executable: surfaces grey by how lit they
are, bluer the more their normal faces up; the sky dark blue.

### function `SendMaterial(Proxy & proxy ,int id ,const float albedo ,const float emission ,float smoothness ,float vertexColour ,float specular ,uint32_t flags RT_SURFACE_KEEP ,float glossDivisor ,float glossMean)`

[line 1108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1108)

A material without texture handed to the proxy (KspRtSetMaterial), its specular a grey;
1 where it took it.

### function `Accumulate(Proxy & proxy ,ID3D11Device * device ,ID3D11DeviceContext * context ,const Camera & camera ,GBuffer & g ,Outputs & outputs ,ID3D11Texture2D * which ,uint32_t signals ,const Lighting & lighting ,Vec3 sun ,int frames ,uint32_t firstFrame ,std vector double & mean)`

[line 1130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1130)

The mean of an output's rgb over many frames, per pixel.

### function `Finite(const std vector uint16_t & halves)`

[line 1151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1151)

Whether no half float is infinite or NaN (all exponent bits set).

### function `PositionAt(const Camera & camera ,const std vector float & depth ,size_t x ,size_t y)`

[line 1160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1160)

The camera-relative point a pixel's depth stands for.

### function `NormalOf(uint32_t packed)`

[line 1172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1172)

A G-buffer normal, R10G10B10A2 as n \* 0.5 + 0.5.

### function `Project(const Camera & camera ,Vec3 relative ,int & x ,int & y)`

[line 1179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1179)

The pixel a camera-relative point falls on.

### function `MeanAround(const std vector double & image ,int x ,int y ,int channel)`

[line 1193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1193)

One channel's mean over the 5x5 pixels about (x, y) of an rgb image.

### function `BlockDifference(const std vector double & got ,const std vector double & reference ,const std vector float & depth ,double & meanRatio)`

[line 1205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1205)

Two images of light against each other where the depth has surfaces, per 16x16 block
of surface pixels: the blocks' mean absolute difference of luminance over their mean
luminance; the ratio of the means over all those blocks in meanRatio.

### function `SaveColour(const wchar_t * name ,const std vector double & image ,double scale)`

[line 1238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1238)

An rgb image, times scale, as a BMP next to the executable.

### function `RunOmmDriverChecks(IDXGIAdapter1 * adapter ,const wchar_t * shaderPath ,bool dumpTable)`

[line 1248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1248)

RaytracingOmmHarness.cpp: opacity micromaps against the driver.

### function `MakeTuft(int id)`

[line 1252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1252)

A tuft of grass: six blades of three segments each, 36 triangles, the texture coordinates
across and along the blade, for a blade texture (OmmBladeAlpha) that cuts its shape out.

### function `OmmBladeAlpha(uint32_t x ,uint32_t y ,double ramp)`

[line 1286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1286)

The coverage of a blade: a lens with a soft edge, 255 inside, a ramp over five texels, 0 out.

### function `RunOmmProxyChecks(Proxy & proxy ,ID3D11Device * device ,ID3D11DeviceContext * context ,IDXGISwapChain1 * swapChain ,IDXGIAdapter1 * adapter ,GBuffer & g ,Outputs & outputs ,std map int ,Mesh & meshes ,const std vector Instance & scene ,const Camera & camera ,Vec3 sun ,bool expectNone)`

[line 1300](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1300)

Checks opacity micromaps through the proxy. The scene is a field of tufts of grass as a cut-out material's meshes.
The check sets the picture with them and without (the sun's visibility, the camera's rays, the diffuse
light) against each other, and reports what they cost and save.

### function `Progress(const char * step)`

[line 1713](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1713)

The check the harness is at: with stdout unbuffered (main), the last of these before a crash
says where it stopped.

### function `main(int argc ,char * * argv)`

[line 1721](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/RaytracingHarness.cpp#L1721)

Loads the proxy, makes its devices through a swapchain as Unity would, and runs the checks
(or only the opacity micromaps' with --omm, --omm-table, --omm-scene, --omm-none); 0 where
every check passed.

