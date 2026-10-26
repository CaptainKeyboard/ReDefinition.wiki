# src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp)

## struct `redefinition::NgxD3d12`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L56)

The driver's D3D12 exports the proxy calls.

### field `redefinition::NgxD3d12::initProjectId`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L59)

Init, the capability and parameter maps, the feature's creation, evaluation and release, shutdown.

### field `redefinition::NgxD3d12::getCapabilityParameters`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L60)

(with the comment of the run above)

### field `redefinition::NgxD3d12::getParameters`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L61)

(with the comment of the run above)

### field `redefinition::NgxD3d12::destroyParameters`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L62)

(with the comment of the run above)

### field `redefinition::NgxD3d12::createFeature`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L63)

(with the comment of the run above)

### field `redefinition::NgxD3d12::evaluateFeature`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L64)

(with the comment of the run above)

### field `redefinition::NgxD3d12::releaseFeature`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L65)

(with the comment of the run above)

### field `redefinition::NgxD3d12::shutdown`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L66)

(with the comment of the run above)

### variable `redefinition::kNgxFeatureRayReconstruction`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L31)

NVSDK\_NGX\_Feature\_RayReconstruction (nvsdk\_ngx\_defs.h).

### variable `redefinition::kNgxDenoiseModeDlUnified`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L33)

nvsdk\_ngx\_defs\_dlssd.h.

### variable `redefinition::kNgxRoughnessModePacked`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L34)

(with the comment of the run above)

### variable `redefinition::kNgxDepthTypeHardware`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L35)

(with the comment of the run above)

### type `redefinition::InitProjectIdFn`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L39)

The driver's D3D12 exports (NVSDK\_NGX\_D3D12\_\* in nvsdk\_ngx.h), with
Init\_ProjectID's arguments in the order of D3D11's (Dlss.cpp).

### type `redefinition::CreateFeatureFn`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L42)

(with the comment of the run above)

### type `redefinition::EvaluateFeatureFn`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L44)

(with the comment of the run above)

### type `redefinition::ShutdownFn`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L53)

NVSDK\_NGX\_D3D12\_Shutdown, not Shutdown1. The driver's Shutdown1 export ends the process with
an access violation inside \_nvngx.dll once a feature was created and released on the
device, with the device or nullptr. This was measured with driver 597.16 in a program of
its own (init, CreateFeature for Ray Reconstruction or Super Resolution, ReleaseFeature,
Shutdown1). Shutdown returns success there. The legacy call "does not have device pointer
- so it will shut down NGX on ALL devices" (DLSS Programming Guide 5.7).
DlssRayReconstruction.h says what it leaves running and which other callers it affects.

### variable `redefinition::g_ngx`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L70)

The exports, resolved once from the driver's core.

### function `redefinition::Folder(std wstring folder)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L73)

The folder without trailing separators.

### function `redefinition::SearchFolders`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L82)

Where NGX looks for nvngx\_dlssd.dll: where "NVIDIA DLSS files" puts it with
Streamline's DLLs, where nvngx\_dlss.dll lies, and next to KSP\_x64.exe.

### function `redefinition::Same(const NgxRrFrame & frame ,uint32_t renderWidth ,uint32_t renderHeight ,uint32_t outputWidth ,uint32_t outputHeight ,int32_t quality ,uint32_t preset)`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L88)

Whether the frame asks for these sizes, quality and preset.

### function `redefinition::DlssRayReconstruction::Get`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L99)

Never destroyed, like Dlss: at process exit a static destructor would call into
NGX after the driver's core may already be gone.

### function `redefinition::DlssRayReconstruction::SearchSignature`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L105)

(documented at its other declaration)

### function `redefinition::DlssRayReconstruction::FailStable(const std string & why)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L114)

(documented at its other declaration)

### function `redefinition::DlssRayReconstruction::Ready(std string & why)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L124)

(documented at its other declaration)

### function `redefinition::DlssRayReconstruction::Evaluate(ID3D12Device * target ,ID3D12GraphicsCommandList * list ,const NgxRrFrame & frame ,const std function void & idle ,std string & problem)`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L149)

(documented at its other declaration)

### function `redefinition::DlssRayReconstruction::EnsureInitialisedLocked(ID3D12Device * target ,std string & problem)`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L219)

(documented at its other declaration)

### function `redefinition::DlssRayReconstruction::EnsureFeatureLocked(ID3D12GraphicsCommandList * list ,const NgxRrFrame & frame ,const std function void & idle ,std string & problem)`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L333)

(documented at its other declaration)

### function `redefinition::DlssRayReconstruction::ReleaseFeature`

[line 439](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L439)

(documented at its other declaration)

### function `redefinition::DlssRayReconstruction::ReleaseFeatureLocked`

[line 447](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L447)

(documented at its other declaration)

### function `redefinition::DlssRayReconstruction::Shutdown(ID3D12Device * going)`

[line 458](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L458)

(documented at its other declaration)

### function `redefinition::DlssRayReconstruction::ShutdownLocked`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/DlssRayReconstruction.cpp#L474)

(documented at its other declaration)

