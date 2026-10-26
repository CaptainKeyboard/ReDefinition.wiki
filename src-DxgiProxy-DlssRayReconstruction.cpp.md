# src/DxgiProxy/DlssRayReconstruction.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp)

### variable `redefinition::kNgxFeatureRayReconstruction`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L31)

NVSDK\_NGX\_Feature\_RayReconstruction (nvsdk\_ngx\_defs.h).

### variable `redefinition::kNgxDenoiseModeDlUnified`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L33)

nvsdk\_ngx\_defs\_dlssd.h.

### variable `redefinition::kNgxRoughnessModePacked`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L34)

(with the comment of the run above)

### variable `redefinition::kNgxDepthTypeHardware`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L35)

(with the comment of the run above)

### type `redefinition::InitProjectIdFn`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L39)

The driver's D3D12 exports (NVSDK\_NGX\_D3D12\_\* in nvsdk\_ngx.h), with
Init\_ProjectID's arguments in the order of D3D11's (Dlss.cpp).

### type `redefinition::CreateFeatureFn`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L42)

(with the comment of the run above)

### type `redefinition::EvaluateFeatureFn`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L44)

(with the comment of the run above)

### type `redefinition::ShutdownFn`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L60)

NVSDK\_NGX\_D3D12\_Shutdown, not Shutdown1: the driver's Shutdown1 export ends
the process with an access violation inside \_nvngx.dll once a feature was
created and released on the device -- with the device or nullptr, measured
with driver 597.16 in a program of its own (init, CreateFeature for Ray
Reconstruction or Super Resolution, ReleaseFeature, Shutdown1); Shutdown
returns success there, and an NGX instance on a Direct3D 11 device keeps
running past it (its capabilities and a new feature after it, and Super
Resolution's live feature went on evaluating: driver 597.16, RaytracingHarness,
"Super Resolution running after Ray Reconstruction's NGX shut down"). "Legacy
Shutdown() call does not have device pointer - so it will shut down NGX on
ALL devices" (DLSS Programming Guide 5.7): on Direct3D 12 the only other
caller is Streamline's sl.common, which is not set up while this runs
(ChooseRoute, RaytracingReconstruct.cpp); a Streamline of a second swapchain
made while the first still lives would lose NGX with this one's.

### struct `redefinition::NgxD3d12`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L63)

The driver's D3D12 exports the proxy calls.

### field `redefinition::NgxD3d12::initProjectId`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L66)

Init, the capability and parameter maps, the feature's creation, evaluation and release, shutdown.

### field `redefinition::NgxD3d12::getCapabilityParameters`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L67)

(with the comment of the run above)

### field `redefinition::NgxD3d12::getParameters`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L68)

(with the comment of the run above)

### field `redefinition::NgxD3d12::destroyParameters`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L69)

(with the comment of the run above)

### field `redefinition::NgxD3d12::createFeature`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L70)

(with the comment of the run above)

### field `redefinition::NgxD3d12::evaluateFeature`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L71)

(with the comment of the run above)

### field `redefinition::NgxD3d12::releaseFeature`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L72)

(with the comment of the run above)

### field `redefinition::NgxD3d12::shutdown`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L73)

(with the comment of the run above)

### variable `redefinition::g_ngx`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L77)

The exports, resolved once from the driver's core.

### function `redefinition::Folder(std wstring folder)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L80)

The folder without trailing separators.

### function `redefinition::SearchFolders`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L89)

Where NGX looks for nvngx\_dlssd.dll: where "NVIDIA DLSS files" puts it with
Streamline's DLLs, where nvngx\_dlss.dll lies, and next to KSP\_x64.exe.

### function `redefinition::Same(const NgxRrFrame & frame ,uint32_t renderWidth ,uint32_t renderHeight ,uint32_t outputWidth ,uint32_t outputHeight ,int32_t quality ,uint32_t preset)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L95)

Whether the frame asks for these sizes, quality and preset.

### function `redefinition::DlssRayReconstruction::Get`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L106)

Never destroyed, like Dlss: at process exit a static destructor would call into
NGX after the driver's core may already be gone.

### function `redefinition::DlssRayReconstruction::SearchSignature`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L112)

(undocumented)

### function `redefinition::DlssRayReconstruction::FailStable(const std string & why)`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L121)

(undocumented)

### function `redefinition::DlssRayReconstruction::Ready(std string & why)`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L131)

(undocumented)

### function `redefinition::DlssRayReconstruction::Evaluate(ID3D12Device * target ,ID3D12GraphicsCommandList * list ,const NgxRrFrame & frame ,const std function void & idle ,std string & problem)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L156)

(undocumented)

### function `redefinition::DlssRayReconstruction::EnsureInitialisedLocked(ID3D12Device * target ,std string & problem)`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L226)

(undocumented)

### function `redefinition::DlssRayReconstruction::EnsureFeatureLocked(ID3D12GraphicsCommandList * list ,const NgxRrFrame & frame ,const std function void & idle ,std string & problem)`

[line 340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L340)

(undocumented)

### function `redefinition::DlssRayReconstruction::ReleaseFeature`

[line 446](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L446)

(undocumented)

### function `redefinition::DlssRayReconstruction::ReleaseFeatureLocked`

[line 454](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L454)

(undocumented)

### function `redefinition::DlssRayReconstruction::Shutdown(ID3D12Device * going)`

[line 465](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L465)

(undocumented)

### function `redefinition::DlssRayReconstruction::ShutdownLocked`

[line 481](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DlssRayReconstruction.cpp#L481)

(undocumented)

