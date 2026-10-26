# src/DxgiProxy/Raytracing/RaytracingMegaGeometry.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.cpp)

### variable `redefinition::kClusterTriangles`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.cpp#L43)

The triangles of a cluster, as RtCommon.hlsli's RT\_TRIANGLE counts them.

### function `redefinition::Requirements(void * function ,ID3D12Device5 * device ,const nvmg Inputs & inputs ,nvmg RequirementsInfo & info)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.cpp#L47)

The sizes a cluster operation with these inputs needs, through kGetRequirements's
function; false where there is none or it fails.

### function `redefinition::ClusterBlasInputs(uint32_t clusterCount)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.cpp#L60)

The inputs of the cluster BLAS of one mesh of clusterCount clusters, which the size
and scratch asked for it and the call that builds it both take.

### function `redefinition::Raytracing::MegaGeometryReadyLocked`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.cpp#L73)

(documented at its other declaration)

### function `redefinition::Raytracing::QueueClustersLocked(BuildFrame & frame ,Mesh & mesh ,const PendingMesh & pending ,Slot & slot)`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.cpp#L94)

(documented at its other declaration)

### function `redefinition::Raytracing::FlushClustersLocked(BuildFrame & frame ,Slot & slot)`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.cpp#L195)

(documented at its other declaration)

### function `redefinition::Raytracing::ReleaseClustersLocked(Mesh & mesh ,UINT64 freeAt)`

[line 407](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingMegaGeometry.cpp#L407)

(documented at its other declaration)

