# src/DxgiProxy/RaytracingBuildFrame.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h)

### struct `redefinition::Raytracing`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L25)

One frame's work on the meshes' structures. With rtBlasBatch the copies of all its
meshes come first, then one barrier for all the buffers they wrote, then every build
back to back, each with scratch memory of its own, and the one UAV barrier before the
scene's structure (BuildMeshesLocked) -- NVIDIA, "Best Practices for Using NVIDIA RTX
Ray Tracing (Updated)": "Consecutively execute ... all BLAS build calls. This allows
the driver to parallelize the calls to an extent. Do not place resource barriers
between consecutive calls. All BLAS build calls need unique scratch memory to allow
execution without barriers. ... you can have a single global UAV barrier before TLAS
build to ensure all BLAS builds are completed, regardless of the resource where they
reside." Without it each mesh's copies, barrier and build go in turn.

### field `redefinition::Raytracing::slotNumber`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L29)

The slot whose list records it, and the settings read once for the frame: rtBlasBatch,
rtBlasPool and rtBlasCompaction.

### field `redefinition::Raytracing::batched`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L30)

(with the comment of the run above)

### field `redefinition::Raytracing::pooled`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L31)

(with the comment of the run above)

### field `redefinition::Raytracing::compaction`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L32)

(with the comment of the run above)

### field `redefinition::Raytracing::meshId`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L34)

The mesh being prepared, for the compacted size its build asks for.

### field `redefinition::Raytracing::states`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L38)

The geometry buffers' states on this list. Buffers decay to COMMON once a list is
done on the GPU ("Using Resource Barriers to Synchronize Resource States in
Direct3D 12", State decay to common), and a copy promotes them to COPY\_DEST.

### field `redefinition::Raytracing::barriers`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L39)

(with the comment of the run above)

### field `redefinition::Raytracing::reads`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L41)

The geometry buffers the queued builds read.

### struct `redefinition::Raytracing::Copy`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L43)

The copies from the uploads, one where they follow each other in both buffers.

### field `redefinition::Raytracing::Copy::destination`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L46)

As CopyBufferRegion takes them.

### field `redefinition::Raytracing::Copy::destinationOffset`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L47)

(with the comment of the run above)

### field `redefinition::Raytracing::Copy::source`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L48)

(with the comment of the run above)

### field `redefinition::Raytracing::Copy::sourceOffset`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L49)

(with the comment of the run above)

### field `redefinition::Raytracing::Copy::size`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L50)

(with the comment of the run above)

### field `redefinition::Raytracing::copies`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L53)

The copies queued, recorded by FlushBuildsLocked.

### function `redefinition::Raytracing::CopyInto(ID3D12Resource * destination ,UINT64 destinationOffset ,ID3D12Resource * source ,UINT64 sourceOffset ,UINT64 size)`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L55)

A copy queued, joined to the one before where it carries on from it in both buffers.

### struct `redefinition::Raytracing::Build`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L71)

A structure's build queued.

### field `redefinition::Raytracing::Build::geometry`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L75)

Its geometry and its description; whether it asks for its compacted size, and
its place in the slot's buffer of them (AskSizeLocked).

### field `redefinition::Raytracing::Build::desc`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L76)

(with the comment of the run above)

### field `redefinition::Raytracing::Build::askSize`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L77)

(with the comment of the run above)

### field `redefinition::Raytracing::Build::sizeIndex`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L78)

(with the comment of the run above)

### field `redefinition::Raytracing::Build::ex`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L81)

A structure with opacity micromaps, built through NVAPI (RaytracingOmm.cpp): its
geometry, its description and the usage counts the geometry points at.

### field `redefinition::Raytracing::Build::geometryEx`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L82)

(with the comment of the run above)

### field `redefinition::Raytracing::Build::descEx`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L83)

(with the comment of the run above)

### field `redefinition::Raytracing::Build::usage`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L84)

(with the comment of the run above)

### field `redefinition::Raytracing::builds`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L87)

A deque, so that a build's inputs keep pointing at its geometry.

### field `redefinition::Raytracing::sizesAsked`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L88)

(with the comment of the run above)

### field `redefinition::Raytracing::sizes`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L89)

(with the comment of the run above)

### struct `redefinition::Raytracing::OmmArrayBuild`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L92)

The micromap arrays to build before the structures that name them.

### field `redefinition::Raytracing::OmmArrayBuild::desc`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L95)

The array's build description, and the usage counts its inputs point at.

### field `redefinition::Raytracing::OmmArrayBuild::usage`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L96)

(with the comment of the run above)

### field `redefinition::Raytracing::ommArrays`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L99)

A deque, so that a description keeps pointing at its usage counts.

### field `redefinition::Raytracing::megaGeometry`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L104)

rtMegaGeometry: the frame's clusters (RaytracingMegaGeometry.cpp), each a
CLAS built from triangles in the upload, and its meshes, each a cluster BLAS of
its clusters at an address of the mesh's own.

### field `redefinition::Raytracing::clusters`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L105)

(with the comment of the run above)

### struct `redefinition::Raytracing::ClusterMesh`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L107)

A mesh built of the frame's clusters.

### field `redefinition::Raytracing::ClusterMesh::id`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L111)

The mesh's id, its first cluster in clusters and how many it has, and where its
cluster BLAS goes.

### field `redefinition::Raytracing::ClusterMesh::firstCluster`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L112)

(with the comment of the run above)

### field `redefinition::Raytracing::ClusterMesh::clusterCount`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L113)

(with the comment of the run above)

### field `redefinition::Raytracing::ClusterMesh::blas`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L114)

(with the comment of the run above)

### field `redefinition::Raytracing::clusterMeshes`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L118)

The meshes; the most vertices and triangles of one cluster, the frame's totals of
both, and the most clusters of one mesh, for the driver's sizes (FlushClustersLocked).

### field `redefinition::Raytracing::clusterVerticesMax`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L119)

(with the comment of the run above)

### field `redefinition::Raytracing::clusterTrianglesMax`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L120)

(with the comment of the run above)

### field `redefinition::Raytracing::clusterVertices`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L121)

(with the comment of the run above)

### field `redefinition::Raytracing::clusterTriangles`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L122)

(with the comment of the run above)

### field `redefinition::Raytracing::clustersPerMeshMax`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuildFrame.h#L123)

(with the comment of the run above)

