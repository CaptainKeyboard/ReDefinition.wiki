# src/DxgiProxy/Raytracing/RaytracingOmm.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp)

### variable `redefinition::kFnvBasis`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L60)

The 64-bit FNV-1a offset basis and prime.

### variable `redefinition::kFnvPrime`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L61)

(with the comment of the run above)

### function `redefinition::Fnv(const void * bytes ,size_t size ,uint64_t hash kFnvBasis)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L64)

The bytes' 64-bit FNV-1a hash, a byte at a time, going on from hash.

### function `redefinition::SetKey(uint64_t uvHash ,uint64_t alphaHash ,uint32_t maxLevel)`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L74)

A set's key: the hash of the mesh's texture coordinates, the texture's coverage and
the subdivision level, so that meshes alike in all three share the set.

### variable `redefinition::kIdleUpdates`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L82)

The frames a set nobody holds is kept for, and the frames the micromaps stay in place
after they were switched off before the structures that have them are built plain.

### variable `redefinition::kOffGraceUpdates`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L83)

(with the comment of the run above)

### function `redefinition::RoundUp(UINT64 value ,UINT64 granularity)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L86)

The value rounded up to a multiple of the granularity.

### function `redefinition::Raytracing::OmmMemory::Reset`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L92)

(documented at its other declaration)

### function `redefinition::Raytracing::PrepareOmmLocked(const RtFramePacket & packet)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L127)

(documented at its other declaration)

### function `redefinition::Raytracing::OmmNoteTextureLocked(int layer ,const std vector uint8_t & pixels)`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L210)

(documented at its other declaration)

### function `redefinition::Raytracing::OmmCollectCutoutMeshesLocked`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L228)

(documented at its other declaration)

### function `redefinition::Raytracing::OmmNoteMeshLocked(Mesh & mesh ,const PendingMesh & pending)`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L252)

(documented at its other declaration)

### function `redefinition::Raytracing::OmmForgetMeshLocked(int32_t id)`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L277)

(documented at its other declaration)

### function `redefinition::Raytracing::OmmUnrefSetLocked(uint32_t setId ,UINT64 freeAt)`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L283)

(documented at its other declaration)

### function `redefinition::Raytracing::OmmReleaseMeshLocked(Mesh & mesh ,UINT64 freeAt)`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L292)

(documented at its other declaration)

### function `redefinition::Raytracing::OmmInstanceLocked(const Mesh & mesh ,int32_t material ,bool cutout)`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L309)

(documented at its other declaration)

### function `redefinition::Raytracing::OmmWantLocked(Mesh & mesh ,int32_t material)`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L329)

(documented at its other declaration)

### function `redefinition::Raytracing::OmmIdleLocked`

[line 356](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L356)

(documented at its other declaration)

### function `redefinition::Raytracing::OmmUpdateLocked(BuildFrame & frame ,Slot & slot)`

[line 422](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L422)

(documented at its other declaration)

### function `redefinition::Raytracing::OmmSweepSetsLocked`

[line 631](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L631)

(documented at its other declaration)

### function `redefinition::Raytracing::OmmQueueBuildLocked(BuildFrame & frame ,Mesh & mesh ,uint32_t setId ,Slot & slot)`

[line 658](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L658)

(documented at its other declaration)

### function `redefinition::Raytracing::FlushOmmArraysLocked(BuildFrame & frame)`

[line 819](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingOmm.cpp#L819)

(documented at its other declaration)

