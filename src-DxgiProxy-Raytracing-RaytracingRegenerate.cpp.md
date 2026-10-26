# src/DxgiProxy/Raytracing/RaytracingRegenerate.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingRegenerate.cpp)

### variable `redefinition::kRuntimeName`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingRegenerate.cpp#L34)

The file name of AMD's denoiser DLL.

### function `redefinition::RuntimePath`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingRegenerate.cpp#L38)

Next to the executable, where the package puts it; else in amdUpscalerDirectory,
the folder of the player's own AMD DLLs.

### function `redefinition::Matrix(const float * rows)`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingRegenerate.cpp#L48)

A packet's matrix, rows first, as FidelityFX's matrix, copied as it is.

### function `redefinition::AmdSignals(uint32_t signals)`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingRegenerate.cpp#L57)

The frame's signals AMD's denoiser takes, as its signal flags: the diffuse light and
the reflections.

### function `redefinition::Raytracing::RegenerationReadyLocked(const RtFramePacket & packet)`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingRegenerate.cpp#L65)

(documented at its other declaration)

### function `redefinition::Raytracing::RunRegenerationLocked(const RtFramePacket & packet ,UINT slotNumber ,Shared * const * outputs ,Shared * motionInput ,Slot & slot)`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingRegenerate.cpp#L148)

(documented at its other declaration)

### function `redefinition::Raytracing::ReleaseRegenerationLocked`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingRegenerate.cpp#L286)

(documented at its other declaration)

