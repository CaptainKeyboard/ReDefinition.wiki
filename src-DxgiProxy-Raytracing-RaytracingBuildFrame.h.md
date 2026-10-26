# src/DxgiProxy/Raytracing/RaytracingBuildFrame.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h)

## struct `redefinition::Raytracing`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L26)

One frame's work on the meshes' structures. With rtBlasBatch the copies of all its
meshes come first. Then come one barrier for all the buffers they wrote, then every
build back to back, each with scratch memory of its own, and the one UAV barrier
before the scene's structure (BuildMeshesLocked). This follows NVIDIA, "Best
Practices for Using NVIDIA RTX Ray Tracing (Updated)": "Consecutively execute ...
all BLAS build calls. This allows the driver to parallelize the calls to an extent.
Do not place resource barriers between consecutive calls. All BLAS build calls need
unique scratch memory to allow execution without barriers". It goes on: "... you can
have a single global UAV barrier before TLAS build to ensure all BLAS builds are
completed, regardless of the resource where they reside." Without it each mesh's
copies, barrier and build go in turn.

### field `redefinition::Raytracing::slotNumber`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L30)

The slot whose list records it, and the settings read once for the frame: rtBlasBatch,
rtBlasPool and rtBlasCompaction.

### field `redefinition::Raytracing::batched`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L31)

(with the comment of the run above)

### field `redefinition::Raytracing::pooled`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L32)

(with the comment of the run above)

### field `redefinition::Raytracing::compaction`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L33)

(with the comment of the run above)

### field `redefinition::Raytracing::meshId`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L35)

The mesh being prepared, for the compacted size its build asks for.

### field `redefinition::Raytracing::states`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L39)

The geometry buffers' states on this list. Buffers decay to COMMON once a list is
done on the GPU ("Using Resource Barriers to Synchronize Resource States in
Direct3D 12", State decay to common), and a copy promotes them to COPY\_DEST.

### field `redefinition::Raytracing::barriers`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L40)

(with the comment of the run above)

### field `redefinition::Raytracing::reads`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L42)

The geometry buffers the queued builds read.

### field `redefinition::Raytracing::Copy::destination`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L47)

As CopyBufferRegion takes them.

### field `redefinition::Raytracing::Copy::destinationOffset`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L48)

(with the comment of the run above)

### field `redefinition::Raytracing::Copy::source`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L49)

(with the comment of the run above)

### field `redefinition::Raytracing::Copy::sourceOffset`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L50)

(with the comment of the run above)

### field `redefinition::Raytracing::Copy::size`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L51)

(with the comment of the run above)

### field `redefinition::Raytracing::copies`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L54)

The copies queued, recorded by FlushBuildsLocked.

### function `redefinition::Raytracing::CopyInto(ID3D12Resource * destination ,UINT64 destinationOffset ,ID3D12Resource * source ,UINT64 sourceOffset ,UINT64 size)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L56)

A copy queued, joined to the one before where it carries on from it in both buffers.

### field `redefinition::Raytracing::Build::geometry`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L76)

Its geometry and its description; whether it asks for its compacted size, and
its place in the slot's buffer of them (AskSizeLocked).

### field `redefinition::Raytracing::Build::desc`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L77)

(with the comment of the run above)

### field `redefinition::Raytracing::Build::askSize`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L78)

(with the comment of the run above)

### field `redefinition::Raytracing::Build::sizeIndex`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L79)

(with the comment of the run above)

### field `redefinition::Raytracing::Build::ex`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L82)

A structure with opacity micromaps, built through NVAPI (RaytracingOmm.cpp): its
geometry, its description and the usage counts the geometry points at.

### field `redefinition::Raytracing::Build::geometryEx`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L83)

(with the comment of the run above)

### field `redefinition::Raytracing::Build::descEx`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L84)

(with the comment of the run above)

### field `redefinition::Raytracing::Build::usage`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L85)

(with the comment of the run above)

### field `redefinition::Raytracing::builds`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L88)

A deque, so that a build's inputs keep pointing at its geometry.

### field `redefinition::Raytracing::sizesAsked`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L89)

(with the comment of the run above)

### field `redefinition::Raytracing::sizes`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L90)

(with the comment of the run above)

### field `redefinition::Raytracing::OmmArrayBuild::desc`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L96)

The array's build description, and the usage counts its inputs point at.

### field `redefinition::Raytracing::OmmArrayBuild::usage`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L97)

(with the comment of the run above)

### field `redefinition::Raytracing::ommArrays`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L100)

A deque, so that a description keeps pointing at its usage counts.

### field `redefinition::Raytracing::megaGeometry`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L105)

rtMegaGeometry: the frame's clusters (RaytracingMegaGeometry.cpp), each a
CLAS built from triangles in the upload, and its meshes, each a cluster BLAS of
its clusters at an address of the mesh's own.

### field `redefinition::Raytracing::clusters`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L106)

(with the comment of the run above)

### field `redefinition::Raytracing::ClusterMesh::id`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L112)

The mesh's id, its first cluster in clusters and how many it has, and where its
cluster BLAS goes.

### field `redefinition::Raytracing::ClusterMesh::firstCluster`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L113)

(with the comment of the run above)

### field `redefinition::Raytracing::ClusterMesh::clusterCount`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L114)

(with the comment of the run above)

### field `redefinition::Raytracing::ClusterMesh::blas`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L115)

(with the comment of the run above)

### field `redefinition::Raytracing::clusterMeshes`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L119)

The meshes; the most vertices and triangles of one cluster, the frame's totals of
both, and the most clusters of one mesh, for the driver's sizes (FlushClustersLocked).

### field `redefinition::Raytracing::clusterVerticesMax`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L120)

(with the comment of the run above)

### field `redefinition::Raytracing::clusterTrianglesMax`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L121)

(with the comment of the run above)

### field `redefinition::Raytracing::clusterVertices`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L122)

(with the comment of the run above)

### field `redefinition::Raytracing::clusterTriangles`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L123)

(with the comment of the run above)

### field `redefinition::Raytracing::clustersPerMeshMax`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L124)

(with the comment of the run above)

## struct `redefinition::Raytracing::Copy`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L44)

The copies from the uploads, one where they follow each other in both buffers.

## struct `redefinition::Raytracing::Build`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L72)

A structure's build queued.

## struct `redefinition::Raytracing::OmmArrayBuild`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L93)

The micromap arrays to build before the structures that name them.

## struct `redefinition::Raytracing::ClusterMesh`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuildFrame.h#L108)

A mesh built of the frame's clusters.

