# src/DxgiProxy/RaytracingScene.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp)

### function `redefinition::NormalMatrix(const float * m ,float * out)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L26)

The inverse transpose of a 3x3 given as the first three columns of a 3x4,
rows first, into three padded rows.

### function `redefinition::Raytracing::TakeDescriptorSlotLocked(uint32_t & slot)`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L42)

(undocumented)

### function `redefinition::Raytracing::RetireBlasLocked(RtStoredBuffer & blas ,Slot & slot)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L63)

(undocumented)

### function `redefinition::Raytracing::RetireMeshLocked(Mesh & mesh ,Slot & slot)`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L74)

(undocumented)

### function `redefinition::Raytracing::FreeMeshNowLocked(Mesh & mesh)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L89)

(undocumented)

### function `redefinition::Raytracing::BlasMemory::Reset`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L103)

(undocumented)

### function `redefinition::Raytracing::IsCutoutLocked(int32_t material)`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L118)

(undocumented)

### function `redefinition::RoundUp(UINT64 value ,UINT64 granularity)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L127)

The value rounded up to a multiple of the granularity.

### variable `redefinition::kMaxSizesAsked`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L133)

The most compacted sizes one list asks for: one a mesh.

### function `redefinition::GeometryOf(D3D12_GPU_VIRTUAL_ADDRESS positions ,uint32_t vertexCount ,D3D12_GPU_VIRTUAL_ADDRESS indices ,uint32_t indexCount)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L137)

A mesh's triangles as a build takes them: float3 positions, 32-bit indices, opaque
(the passes' candidate test comes from the instance's FORCE\_NON\_OPAQUE).

### function `redefinition::Raytracing::ToCopyLocked(BuildFrame & frame ,ID3D12Resource * buffer)`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L154)

(undocumented)

### function `redefinition::Raytracing::ToReadLocked(BuildFrame & frame ,ID3D12Resource * buffer)`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L173)

(undocumented)

### function `redefinition::Raytracing::FlushBuildsLocked(BuildFrame & frame)`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L184)

(undocumented)

### function `redefinition::Raytracing::UploadSpaceLocked(BuildFrame & frame ,Slot & slot ,UINT64 size ,ID3D12Resource * & buffer ,UINT64 & offset ,uint8_t * & cpu ,UINT64 alignment)`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L229)

(undocumented)

### function `redefinition::Raytracing::ScratchLocked(BuildFrame & frame ,Slot & slot ,UINT64 size ,D3D12_GPU_VIRTUAL_ADDRESS & address)`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L250)

(undocumented)

### function `redefinition::Raytracing::MakeBlasLocked(UINT64 size ,bool pooled ,RtStoredBuffer & blas)`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L274)

(undocumented)

### function `redefinition::Raytracing::BuildMeshesLocked(Slot & slot)`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L294)

(undocumented)

### function `redefinition::Raytracing::NoteMeshBuildTimeLocked(UINT slotNumber ,double ms)`

[line 495](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L495)

(undocumented)

### function `redefinition::Raytracing::UploadMeshLocked(BuildFrame & frame ,Mesh & mesh ,const PendingMesh & pending ,Slot & slot)`

[line 515](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L515)

(undocumented)

### function `redefinition::Raytracing::AskSizeLocked(BuildFrame & frame ,int32_t id ,uint32_t serial)`

[line 690](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L690)

(undocumented)

### function `redefinition::Raytracing::CompactMeshesLocked(BuildFrame & frame ,Slot & slot)`

[line 730](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L730)

(undocumented)

### function `redefinition::Raytracing::RefineMeshesLocked(BuildFrame & frame ,Slot & slot)`

[line 777](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L777)

(undocumented)

### function `redefinition::Raytracing::RefitMeshLocked(BuildFrame & frame ,Mesh & mesh ,const PendingMesh & pending ,Slot & slot)`

[line 856](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L856)

(undocumented)

### function `redefinition::Raytracing::UploadMaterialTexturesLocked(Slot & slot)`

[line 961](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L961)

(undocumented)

### function `redefinition::Raytracing::EnsureMaterialTexturesLocked(UINT layers ,Slot & slot)`

[line 1019](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L1019)

(undocumented)

### function `redefinition::Raytracing::WriteMaterialViewLocked(UINT slotNumber)`

[line 1074](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L1074)

(undocumented)

### function `redefinition::Raytracing::BuildSceneLocked(Slot & slot ,UINT slotNumber ,uint32_t frameIndex ,Shared * gpuInstances ,UINT & instanceCount)`

[line 1089](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L1089)

(undocumented)

### struct `redefinition::GpuGroup`

[line 1275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L1275)

A group as the GPU pass reads it (RaytracingShaders/GpuInstances.hlsl).

### field `redefinition::GpuGroup::blasLow`

[line 1280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L1280)

The mesh's structure's address in two halves, its descriptor slot, the material's
index among the frame's, the run in t7 (first, count), where its instances start after
the CPU's, and the ray mask in bits 0-7 with the flags above it.

### field `redefinition::GpuGroup::blasHigh`

[line 1281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L1281)

(with the comment of the run above)

### field `redefinition::GpuGroup::meshSlot`

[line 1282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L1282)

(with the comment of the run above)

### field `redefinition::GpuGroup::material`

[line 1283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L1283)

(with the comment of the run above)

### field `redefinition::GpuGroup::first`

[line 1284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L1284)

(with the comment of the run above)

### field `redefinition::GpuGroup::count`

[line 1285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L1285)

(with the comment of the run above)

### field `redefinition::GpuGroup::start`

[line 1286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L1286)

(with the comment of the run above)

### field `redefinition::GpuGroup::maskFlags`

[line 1287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L1287)

(with the comment of the run above)

### function `redefinition::Raytracing::AddGpuInstancesLocked(Slot & slot ,UINT slotNumber ,Shared * gpuInstances ,const std vector RtGpuInstanceGroup & given ,const std unordered_map int32_t ,uint32_t & materialIndex ,UINT cpuCount ,UINT & total)`

[line 1290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingScene.cpp#L1290)

(undocumented)

