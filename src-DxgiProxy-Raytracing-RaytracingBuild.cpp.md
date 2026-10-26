# src/DxgiProxy/Raytracing/RaytracingBuild.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.cpp)

### function `redefinition::RoundUp(UINT64 value ,UINT64 granularity)`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.cpp#L17)

The value rounded up to a multiple of the granularity.

### function `redefinition::RtBufferPool::Setup(D3D12_RESOURCE_FLAGS newFlags ,D3D12_RESOURCE_STATES newState ,UINT64 newGranularity ,UINT64 newChunkSize ,const wchar_t * newName)`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.cpp#L23)

(documented at its other declaration)

### function `redefinition::RtBufferPool::Allocate(ID3D12Device * device ,UINT64 size ,RtPoolRange & range)`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.cpp#L33)

(documented at its other declaration)

### function `redefinition::RtBufferPool::Release(const RtPoolRange & range)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.cpp#L86)

(documented at its other declaration)

### function `redefinition::RtBufferPool::Free(RtPoolRange & range ,UINT64 fenceValue)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.cpp#L110)

(documented at its other declaration)

### function `redefinition::RtBufferPool::Reclaim(UINT64 completed)`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.cpp#L121)

(documented at its other declaration)

### function `redefinition::RtBufferPool::ReleaseIdle(ULONGLONG now)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.cpp#L136)

(documented at its other declaration)

### function `redefinition::RtBufferPool::Reset`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.cpp#L177)

(documented at its other declaration)

### function `redefinition::RtLinearArena::Setup(D3D12_HEAP_TYPE newHeap ,D3D12_RESOURCE_FLAGS newFlags ,UINT64 newBlockSize ,const wchar_t * newName)`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.cpp#L184)

(documented at its other declaration)

### function `redefinition::RtLinearArena::Allocate(ID3D12Device * device ,UINT64 size ,UINT64 alignment ,ID3D12Resource * & resource ,UINT64 & offset ,D3D12_GPU_VIRTUAL_ADDRESS & address ,uint8_t * & cpu)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.cpp#L193)

(documented at its other declaration)

### function `redefinition::RtLinearArena::Rewind`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.cpp#L236)

(documented at its other declaration)

### function `redefinition::RtLinearArena::Reset`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.cpp#L254)

(documented at its other declaration)

### function `redefinition::RtLinearArena::Reserved`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingBuild.cpp#L259)

(documented at its other declaration)

