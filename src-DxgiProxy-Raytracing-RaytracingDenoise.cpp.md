# src/DxgiProxy/Raytracing/RaytracingDenoise.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingDenoise.cpp)

### variable `redefinition::kAtrousSteps`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingDenoise.cpp#L19)

The à-trous filter's steps a frame, each at twice the spacing of the one before.

### variable `redefinition::kDenoiserTables`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingDenoise.cpp#L21)

The tables of one frame: the preparation, two per signal, one per à-trous step.

### function `redefinition::Raytracing::DenoiseTarget::Create(ID3D12Device * device ,UINT width ,UINT height ,DXGI_FORMAT newFormat)`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingDenoise.cpp#L24)

(documented at its other declaration)

### function `redefinition::Raytracing::UseLocked(DenoiseTarget & target ,D3D12_RESOURCE_STATES wanted)`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingDenoise.cpp#L44)

(documented at its other declaration)

### function `redefinition::Raytracing::DropDenoiseTargetLocked(DenoiseTarget & target ,Slot & slot)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingDenoise.cpp#L60)

(documented at its other declaration)

### function `redefinition::Raytracing::DropDenoiseTargetsLocked(Slot & slot)`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingDenoise.cpp#L69)

(documented at its other declaration)

### function `redefinition::Raytracing::EnsureDenoiseTargetsLocked(UINT width ,UINT height ,uint32_t noisy ,Slot & slot)`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingDenoise.cpp#L90)

(documented at its other declaration)

### function `redefinition::Raytracing::EnsureFilterTargetsLocked(uint32_t present ,Slot & slot)`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingDenoise.cpp#L121)

(documented at its other declaration)

### function `redefinition::Raytracing::TableLocked(UINT slotNumber ,UINT & used ,const View & reads ,const View & writes)`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingDenoise.cpp#L175)

(documented at its other declaration)

### function `redefinition::Raytracing::BindTablesLocked(D3D12_GPU_DESCRIPTOR_HANDLE table)`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingDenoise.cpp#L202)

(documented at its other declaration)

### function `redefinition::Raytracing::RunDenoiserLocked(const RtFramePacket & packet ,UINT slotNumber ,Shared * const * outputs ,Shared * motionInput)`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingDenoise.cpp#L210)

(documented at its other declaration)

