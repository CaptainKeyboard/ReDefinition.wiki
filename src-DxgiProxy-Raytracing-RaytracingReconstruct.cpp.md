# src/DxgiProxy/Raytracing/RaytracingReconstruct.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingReconstruct.cpp)

## enum `redefinition::Route`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingReconstruct.cpp#L34)

How a frame reaches DLSS Ray Reconstruction (ChooseRoute).

### enum member `redefinition::Route::None`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingReconstruct.cpp#L36)

not at all: the reason goes to the status

### enum member `redefinition::Route::Streamline`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingReconstruct.cpp#L37)

Streamline's sl.dlss\_d

### enum member `redefinition::Route::Ngx`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingReconstruct.cpp#L38)

NGX directly (DlssRayReconstruction.h)

### function `redefinition::Matrix(const float * rows)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingReconstruct.cpp#L26)

A packet's matrix, rows first, as Streamline's float4x4, copied as it is.

### function `redefinition::ChooseRoute(int path ,std string & why)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingReconstruct.cpp#L45)

Chooses Streamline's sl.dlss\_d where Streamline has the device, which it has where
its swapchain presents, and NGX directly where Streamline is not set up on it. One
of the two starts NGX on a device (DlssRayReconstruction.h). rrPath narrows the
choice to one of them.

### function `redefinition::Raytracing::ReconstructionAvailable(char * buffer ,int size)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingReconstruct.cpp#L70)

(documented at its other declaration)

### function `redefinition::Raytracing::ReconstructedFrames`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingReconstruct.cpp#L79)

(documented at its other declaration)

### function `redefinition::Raytracing::EnsureGuidesLocked(std vector ComPtr ID3D12Resource & held ,UINT width ,UINT height)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingReconstruct.cpp#L85)

(documented at its other declaration)

### function `redefinition::Raytracing::OnReconstruct(const void * data)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingReconstruct.cpp#L108)

(documented at its other declaration)

### function `redefinition::Raytracing::OnReconstructRelease`

[line 462](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Raytracing/RaytracingReconstruct.cpp#L462)

The mod stopped sending Ray Reconstruction frames (UpscalerRig.Reconstruction).
The lists that evaluated it finish first, as slFreeResources asks for pending
evaluations (Streamline::FreeRayReconstruction) and as a handle NGX releases is
gone ("after this call, it is invalid to use the provided handle", nvsdk\_ngx.h,
NVSDK\_NGX\_ReleaseFeature). It runs on the render thread, after the last of its frames.

