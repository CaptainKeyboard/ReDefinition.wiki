# src/DxgiProxy/Raytracing/RaytracingScene.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp)

## struct `redefinition::GpuGroup`

[line 1275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L1275)

A group as the GPU pass reads it (Raytracing/Shaders/GpuInstances.hlsl).

### field `redefinition::GpuGroup::blasLow`

[line 1281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L1281)

The mesh's structure's address in two halves, its descriptor slot, and the material's
index among the frame's. Then come the run in t7 (first, count) and where its
instances start after the CPU's. The last is the ray mask in bits 0-7 with the flags
above it.

### field `redefinition::GpuGroup::blasHigh`

[line 1282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L1282)

(with the comment of the run above)

### field `redefinition::GpuGroup::meshSlot`

[line 1283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L1283)

(with the comment of the run above)

### field `redefinition::GpuGroup::material`

[line 1284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L1284)

(with the comment of the run above)

### field `redefinition::GpuGroup::first`

[line 1285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L1285)

(with the comment of the run above)

### field `redefinition::GpuGroup::count`

[line 1286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L1286)

(with the comment of the run above)

### field `redefinition::GpuGroup::start`

[line 1287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L1287)

(with the comment of the run above)

### field `redefinition::GpuGroup::maskFlags`

[line 1288](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L1288)

(with the comment of the run above)

### function `redefinition::NormalMatrix(const float * m ,float * out)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L26)

The inverse transpose of a 3x3 given as the first three columns of a 3x4,
rows first, into three padded rows.

### function `redefinition::Raytracing::TakeDescriptorSlotLocked(uint32_t & slot)`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L42)

(documented at its other declaration)

### function `redefinition::Raytracing::RetireBlasLocked(RtStoredBuffer & blas ,Slot & slot)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L63)

(documented at its other declaration)

### function `redefinition::Raytracing::RetireMeshLocked(Mesh & mesh ,Slot & slot)`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L74)

(documented at its other declaration)

### function `redefinition::Raytracing::FreeMeshNowLocked(Mesh & mesh)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L89)

(documented at its other declaration)

### function `redefinition::Raytracing::BlasMemory::Reset`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L103)

(documented at its other declaration)

### function `redefinition::Raytracing::IsCutoutLocked(int32_t material)`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L118)

(documented at its other declaration)

### function `redefinition::RoundUp(UINT64 value ,UINT64 granularity)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L127)

The value rounded up to a multiple of the granularity.

### variable `redefinition::kMaxSizesAsked`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L133)

The most compacted sizes one list asks for: one a mesh.

### function `redefinition::GeometryOf(D3D12_GPU_VIRTUAL_ADDRESS positions ,uint32_t vertexCount ,D3D12_GPU_VIRTUAL_ADDRESS indices ,uint32_t indexCount)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L137)

A mesh's triangles as a build takes them: float3 positions, 32-bit indices, opaque
(the passes' candidate test comes from the instance's FORCE\_NON\_OPAQUE).

### function `redefinition::Raytracing::ToCopyLocked(BuildFrame & frame ,ID3D12Resource * buffer)`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L154)

(documented at its other declaration)

### function `redefinition::Raytracing::ToReadLocked(BuildFrame & frame ,ID3D12Resource * buffer)`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L173)

(documented at its other declaration)

### function `redefinition::Raytracing::FlushBuildsLocked(BuildFrame & frame)`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L184)

(documented at its other declaration)

### function `redefinition::Raytracing::UploadSpaceLocked(BuildFrame & frame ,Slot & slot ,UINT64 size ,ID3D12Resource * & buffer ,UINT64 & offset ,uint8_t * & cpu ,UINT64 alignment)`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L229)

(documented at its other declaration)

### function `redefinition::Raytracing::ScratchLocked(BuildFrame & frame ,Slot & slot ,UINT64 size ,D3D12_GPU_VIRTUAL_ADDRESS & address)`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L250)

(documented at its other declaration)

### function `redefinition::Raytracing::MakeBlasLocked(UINT64 size ,bool pooled ,RtStoredBuffer & blas)`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L274)

(documented at its other declaration)

### function `redefinition::Raytracing::BuildMeshesLocked(Slot & slot)`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L294)

(documented at its other declaration)

### function `redefinition::Raytracing::NoteMeshBuildTimeLocked(UINT slotNumber ,double ms)`

[line 495](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L495)

(documented at its other declaration)

### function `redefinition::Raytracing::UploadMeshLocked(BuildFrame & frame ,Mesh & mesh ,const PendingMesh & pending ,Slot & slot)`

[line 515](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L515)

(documented at its other declaration)

### function `redefinition::Raytracing::AskSizeLocked(BuildFrame & frame ,int32_t id ,uint32_t serial)`

[line 690](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L690)

(documented at its other declaration)

### function `redefinition::Raytracing::CompactMeshesLocked(BuildFrame & frame ,Slot & slot)`

[line 730](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L730)

(documented at its other declaration)

### function `redefinition::Raytracing::RefineMeshesLocked(BuildFrame & frame ,Slot & slot)`

[line 777](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L777)

(documented at its other declaration)

### function `redefinition::Raytracing::RefitMeshLocked(BuildFrame & frame ,Mesh & mesh ,const PendingMesh & pending ,Slot & slot)`

[line 856](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L856)

(documented at its other declaration)

### function `redefinition::Raytracing::UploadMaterialTexturesLocked(Slot & slot)`

[line 961](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L961)

(documented at its other declaration)

### function `redefinition::Raytracing::EnsureMaterialTexturesLocked(UINT layers ,Slot & slot)`

[line 1019](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L1019)

(documented at its other declaration)

### function `redefinition::Raytracing::WriteMaterialViewLocked(UINT slotNumber)`

[line 1074](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L1074)

(documented at its other declaration)

### function `redefinition::Raytracing::BuildSceneLocked(Slot & slot ,UINT slotNumber ,uint32_t frameIndex ,Shared * gpuInstances ,UINT & instanceCount)`

[line 1089](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L1089)

(documented at its other declaration)

### function `redefinition::Raytracing::AddGpuInstancesLocked(Slot & slot ,UINT slotNumber ,Shared * gpuInstances ,const std vector RtGpuInstanceGroup & given ,const std unordered_map int32_t ,uint32_t & materialIndex ,UINT cpuCount ,UINT & total)`

[line 1291](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingScene.cpp#L1291)

(documented at its other declaration)

