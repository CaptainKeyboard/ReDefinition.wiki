# src/DxgiProxy/RaytracingBuild.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuild.cpp)

### function `redefinition::RoundUp(UINT64 value ,UINT64 granularity)`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuild.cpp#L17)

The value rounded up to a multiple of the granularity.

### function `redefinition::RtBufferPool::Setup(D3D12_RESOURCE_FLAGS newFlags ,D3D12_RESOURCE_STATES newState ,UINT64 newGranularity ,UINT64 newChunkSize ,const wchar_t * newName)`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuild.cpp#L23)

(undocumented)

### function `redefinition::RtBufferPool::Allocate(ID3D12Device * device ,UINT64 size ,RtPoolRange & range)`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuild.cpp#L33)

(undocumented)

### function `redefinition::RtBufferPool::Release(const RtPoolRange & range)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuild.cpp#L86)

(undocumented)

### function `redefinition::RtBufferPool::Free(RtPoolRange & range ,UINT64 fenceValue)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuild.cpp#L110)

(undocumented)

### function `redefinition::RtBufferPool::Reclaim(UINT64 completed)`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuild.cpp#L121)

(undocumented)

### function `redefinition::RtBufferPool::ReleaseIdle(ULONGLONG now)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuild.cpp#L136)

(undocumented)

### function `redefinition::RtBufferPool::Reset`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuild.cpp#L177)

(undocumented)

### function `redefinition::RtLinearArena::Setup(D3D12_HEAP_TYPE newHeap ,D3D12_RESOURCE_FLAGS newFlags ,UINT64 newBlockSize ,const wchar_t * newName)`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuild.cpp#L184)

(undocumented)

### function `redefinition::RtLinearArena::Allocate(ID3D12Device * device ,UINT64 size ,UINT64 alignment ,ID3D12Resource * & resource ,UINT64 & offset ,D3D12_GPU_VIRTUAL_ADDRESS & address ,uint8_t * & cpu)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuild.cpp#L193)

(undocumented)

### function `redefinition::RtLinearArena::Rewind`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuild.cpp#L236)

(undocumented)

### function `redefinition::RtLinearArena::Reset`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuild.cpp#L254)

(undocumented)

### function `redefinition::RtLinearArena::Reserved`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingBuild.cpp#L259)

(undocumented)

