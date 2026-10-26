# src/DxgiProxy/Upscalers/Dlss.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp)

## struct `redefinition::NgxD3d11`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L43)

The driver's D3D11 exports the proxy calls.

### field `redefinition::NgxD3d11::initProjectId`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L46)

Init, the capability and parameter maps, the feature's creation, evaluation and release, shutdown.

### field `redefinition::NgxD3d11::getCapabilityParameters`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L47)

(with the comment of the run above)

### field `redefinition::NgxD3d11::getParameters`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L48)

(with the comment of the run above)

### field `redefinition::NgxD3d11::destroyParameters`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L49)

(with the comment of the run above)

### field `redefinition::NgxD3d11::createFeature`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L50)

(with the comment of the run above)

### field `redefinition::NgxD3d11::evaluateFeature`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L51)

(with the comment of the run above)

### field `redefinition::NgxD3d11::releaseFeature`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L52)

(with the comment of the run above)

### field `redefinition::NgxD3d11::shutdown`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L53)

(with the comment of the run above)

### variable `redefinition::kNgxFeatureSuperSampling`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L20)

NVSDK\_NGX\_Feature\_SuperSampling, and DLAA's quality value (DlssPacket::quality).

### variable `redefinition::kNgxQualityDlaa`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L21)

(with the comment of the run above)

### type `redefinition::InitProjectIdFn`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L27)

The driver's D3D11 exports (NgxCore.h for the types they share with
D3D12's). Init\_ProjectID takes the SDK version before the common info,
unlike the SDK's own Init\_with\_ProjectID -- the order OptiScaler's NGX
proxy calls the driver with.

### type `redefinition::CreateFeatureFn`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L30)

(with the comment of the run above)

### type `redefinition::EvaluateFeatureFn`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L32)

(with the comment of the run above)

### type `redefinition::ShutdownFn`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L40)

NVSDK\_NGX\_D3D11\_Shutdown, not Shutdown1, as for Ray Reconstruction (DlssRayReconstruction.cpp).
With no nvngx\_dlss.dll beside the game, Shutdown1 on the device ended the process with an
access violation right after the capability map said DLSS was not available. This happened
on driver 617.14 with an RTX 4090, and the same on an RTX A4500 (RaytracingHarness with the
file moved away, 2026-10-25). Shutdown returns. It shuts NGX down on every Direct3D 11
device, and this is the only one that starts it there.

### variable `redefinition::g_ngx`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L57)

The exports, resolved once from the driver's core.

### function `redefinition::AdapterName(ID3D11Device * device)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L60)

The GPU a device renders on, for messages.

### function `redefinition::Hex(uint32_t value)`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L72)

An NGX result as eight hexadecimal digits, for messages.

### function `redefinition::Size(unsigned int width ,unsigned int height)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L78)

A size as "1920x1080", for messages.

### function `redefinition::SearchSignature`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L85)

What NGX's search for nvngx\_dlss.dll comes down to: the folders it is
given, and the file in each.

### function `redefinition::SameFeature(const DlssPacket & a ,const DlssPacket & b)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L97)

Whether a feature made for a can take b: the same sizes, quality, preset and creation flags.

### function `redefinition::Map(void * parameters)`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L107)

The parameter map behind the pointer the class keeps.

### function `redefinition::Dlss::Get`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L115)

Never destroyed: at process exit a static destructor would release Unity's
D3D11 device after d3d11.dll may already be gone.

### function `redefinition::Dlss::SetStatus(int newState ,const std string & text)`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L121)

(documented at its other declaration)

### function `redefinition::Dlss::Status(char * buffer ,int size)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L136)

(documented at its other declaration)

### function `redefinition::Dlss::RenderSizes(uint32_t outputWidth ,uint32_t outputHeight ,int32_t quality ,uint32_t optimal ,uint32_t minimum ,uint32_t maximum)`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L158)

(documented at its other declaration)

### function `redefinition::Dlss::OnPacket(const void * data)`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L178)

(documented at its other declaration)

### function `redefinition::Dlss::OnRelease`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L209)

(documented at its other declaration)

### function `redefinition::Dlss::EnsureInitialised(ID3D11Device * textureDevice)`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L224)

(documented at its other declaration)

### function `redefinition::Dlss::OnSizeQuery(const void * data)`

[line 386](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L386)

Event 6: the render sizes of every mode at an output size, before the rig
that renders at one of them is built. NGX is started on the device of the
texture the query carries, as a frame would start it.

### function `redefinition::Dlss::QueryRenderSize(uint32_t outputWidth ,uint32_t outputHeight ,int32_t quality ,RenderSizeEntry & entry ,std string & error)`

[line 427](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L427)

The render size DLSS wants for an output size and quality value, and the range it accepts
(guide 5.2.8). Output size and quality go in, and the optimal render size comes out. The range
comes from the dynamic keys, or is the optimal size where a library has none. DLAA renders at
the output size.

### function `redefinition::Dlss::StoreRenderSize(const RenderSizeEntry & entry)`

[line 486](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L486)

Replaces the entry for the same output size and quality, or the oldest.

### function `redefinition::Dlss::EnsureFeature(ID3D11DeviceContext * context ,const DlssPacket & packet)`

[line 505](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L505)

(documented at its other declaration)

### function `redefinition::Dlss::Evaluate(ID3D11DeviceContext * context ,const DlssPacket & packet)`

[line 603](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L603)

(documented at its other declaration)

### function `redefinition::Dlss::ReleaseFeature`

[line 642](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L642)

(documented at its other declaration)

### function `redefinition::Dlss::Shutdown`

[line 652](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/Dlss.cpp#L652)

(documented at its other declaration)

