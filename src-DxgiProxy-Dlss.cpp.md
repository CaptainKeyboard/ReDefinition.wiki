# src/DxgiProxy/Dlss.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp)

### variable `redefinition::kNgxFeatureSuperSampling`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L20)

NVSDK\_NGX\_Feature\_SuperSampling, and DLAA's quality value (DlssPacket::quality).

### variable `redefinition::kNgxQualityDlaa`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L21)

(with the comment of the run above)

### type `redefinition::InitProjectIdFn`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L27)

The driver's D3D11 exports (NgxCore.h for the types they share with
D3D12's). Init\_ProjectID takes the SDK version before the common info,
unlike the SDK's own Init\_with\_ProjectID -- the order OptiScaler's NGX
proxy calls the driver with.

### type `redefinition::CreateFeatureFn`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L30)

(with the comment of the run above)

### type `redefinition::EvaluateFeatureFn`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L32)

(with the comment of the run above)

### type `redefinition::ShutdownFn`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L39)

NVSDK\_NGX\_D3D11\_Shutdown, not Shutdown1, as for Ray Reconstruction (DlssRayReconstruction.cpp): with
no nvngx\_dlss.dll beside the game, Shutdown1 on the device ended the process with an access
violation right after the capability map said DLSS was not available (driver 617.14, an RTX 4090;
an RTX A4500 the same, RaytracingHarness with the file moved away, 2026-10-25); Shutdown returns.
It shuts NGX down on every Direct3D 11 device, and this is the only one that starts it there.

### struct `redefinition::NgxD3d11`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L42)

The driver's D3D11 exports the proxy calls.

### field `redefinition::NgxD3d11::initProjectId`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L45)

Init, the capability and parameter maps, the feature's creation, evaluation and release, shutdown.

### field `redefinition::NgxD3d11::getCapabilityParameters`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L46)

(with the comment of the run above)

### field `redefinition::NgxD3d11::getParameters`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L47)

(with the comment of the run above)

### field `redefinition::NgxD3d11::destroyParameters`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L48)

(with the comment of the run above)

### field `redefinition::NgxD3d11::createFeature`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L49)

(with the comment of the run above)

### field `redefinition::NgxD3d11::evaluateFeature`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L50)

(with the comment of the run above)

### field `redefinition::NgxD3d11::releaseFeature`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L51)

(with the comment of the run above)

### field `redefinition::NgxD3d11::shutdown`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L52)

(with the comment of the run above)

### variable `redefinition::g_ngx`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L56)

The exports, resolved once from the driver's core.

### function `redefinition::AdapterName(ID3D11Device * device)`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L59)

The GPU a device renders on, for messages.

### function `redefinition::Hex(uint32_t value)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L71)

An NGX result as eight hexadecimal digits, for messages.

### function `redefinition::Size(unsigned int width ,unsigned int height)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L77)

A size as "1920x1080", for messages.

### function `redefinition::SearchSignature`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L84)

What NGX's search for nvngx\_dlss.dll comes down to: the folders it is
given, and the file in each.

### function `redefinition::SameFeature(const DlssPacket & a ,const DlssPacket & b)`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L96)

Whether a feature made for a can take b: the same sizes, quality, preset and creation flags.

### function `redefinition::Map(void * parameters)`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L106)

The parameter map behind the pointer the class keeps.

### function `redefinition::Dlss::Get`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L114)

Never destroyed: at process exit a static destructor would release Unity's
D3D11 device after d3d11.dll may already be gone.

### function `redefinition::Dlss::SetStatus(int newState ,const std string & text)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L120)

(undocumented)

### function `redefinition::Dlss::Status(char * buffer ,int size)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L135)

(undocumented)

### function `redefinition::Dlss::RenderSizes(uint32_t outputWidth ,uint32_t outputHeight ,int32_t quality ,uint32_t optimal ,uint32_t minimum ,uint32_t maximum)`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L157)

(undocumented)

### function `redefinition::Dlss::OnPacket(const void * data)`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L177)

(undocumented)

### function `redefinition::Dlss::OnRelease`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L208)

(undocumented)

### function `redefinition::Dlss::EnsureInitialised(ID3D11Device * textureDevice)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L223)

(undocumented)

### function `redefinition::Dlss::OnSizeQuery(const void * data)`

[line 385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L385)

Event 6: the render sizes of every mode at an output size, before the rig
that renders at one of them is built. NGX is started on the device of the
texture the query carries, as a frame would start it.

### function `redefinition::Dlss::QueryRenderSize(uint32_t outputWidth ,uint32_t outputHeight ,int32_t quality ,RenderSizeEntry & entry ,std string & error)`

[line 426](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L426)

The render size DLSS wants for an output size and quality value, and the
range it accepts (guide 5.2.8): output size and quality in, optimal render
size out; the range in the dynamic keys, the optimal size where a library
has none. DLAA renders at the output size.

### function `redefinition::Dlss::StoreRenderSize(const RenderSizeEntry & entry)`

[line 485](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L485)

Replaces the entry for the same output size and quality, or the oldest.

### function `redefinition::Dlss::EnsureFeature(ID3D11DeviceContext * context ,const DlssPacket & packet)`

[line 504](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L504)

(undocumented)

### function `redefinition::Dlss::Evaluate(ID3D11DeviceContext * context ,const DlssPacket & packet)`

[line 602](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L602)

(undocumented)

### function `redefinition::Dlss::ReleaseFeature`

[line 641](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L641)

(undocumented)

### function `redefinition::Dlss::Shutdown`

[line 651](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Dlss.cpp#L651)

(undocumented)

