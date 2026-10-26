# src/DxgiProxy/RaytracingDevice.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingDevice.cpp)

### function `redefinition::OwnModule`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingDevice.cpp#L23)

The proxy's own DLL, whose resources hold the shaders.

### function `redefinition::Raytracing::LoadShadersLocked`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingDevice.cpp#L32)

(undocumented)

### function `redefinition::Raytracing::EnsureDeviceLocked`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingDevice.cpp#L71)

(undocumented)

### function `redefinition::Raytracing::BuildPipelinesLocked`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingDevice.cpp#L167)

(undocumented)

### function `redefinition::Raytracing::SharedForLocked(void * unityTexture ,std string & problem)`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingDevice.cpp#L347)

(undocumented)

### function `redefinition::Raytracing::EnsureUploadBuffer(ComPtr ID3D12Resource & buffer ,UINT64 size)`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingDevice.cpp#L377)

(undocumented)

### function `redefinition::Raytracing::EnsureDefaultBuffer(ComPtr ID3D12Resource & buffer ,UINT64 size ,D3D12_RESOURCE_STATES state ,D3D12_RESOURCE_FLAGS flags)`

[line 388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingDevice.cpp#L388)

(undocumented)

### function `redefinition::Raytracing::SubmitLocked(Slot & slot ,Shared * const * inputs ,Shared * const * outputs)`

[line 399](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingDevice.cpp#L399)

(undocumented)

### function `redefinition::Raytracing::WaitForSlotLocked(Slot & slot)`

[line 430](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingDevice.cpp#L430)

(undocumented)

### function `redefinition::Raytracing::WaitForAllLocked`

[line 527](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingDevice.cpp#L527)

(undocumented)

### function `redefinition::Raytracing::OnRelease`

[line 535](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingDevice.cpp#L535)

(undocumented)

### function `redefinition::Raytracing::ReleaseLocked`

[line 587](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/RaytracingDevice.cpp#L587)

The device is going or changing: everything made on it goes. The meshes the
managed side handed over go too; it hands them over again when it sees the
service ready on a new device (Status). What it handed over and no frame took
yet goes as well: the managed side forgets it with the generation (RtScene.Update)
and gives meshes and materials new ids, so a mesh still pending would be built on
the new device under an id nobody releases, a material kept under one nobody
uses, and a layer's texture copied over the layer handed over anew.

