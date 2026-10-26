# src/DxgiProxy/Upscalers/XessUpscaler.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp)

### variable `redefinition::kRuntimeName`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L18)

The DLL's file name, looked for in RuntimeFolder().

### function `redefinition::RuntimeFolder`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L21)

xessDirectory, or next to the executable.

### function `redefinition::RuntimeSignature`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L28)

The folder and the stamp of libxess.dll in it: a stop for -2 stands while this stays the same.

### function `redefinition::Transition(ID3D12GraphicsCommandList * commandList ,ID3D12Resource * resource ,D3D12_RESOURCE_STATES from ,D3D12_RESOURCE_STATES to)`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L35)

One barrier on the list for the resource from one state to the other.

### function `redefinition::TextureDesc(void * texture ,D3D11_TEXTURE2D_DESC & desc)`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L43)

The description of a D3D11 resource that is a 2D texture; false for anything else.

### function `redefinition::SameContext(const XessUpscalerPacket & a ,const XessUpscalerPacket & b)`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L54)

Whether a context made for a can take b: the same sizes and the same creation flags.

### function `redefinition::Match(SharedTexture & shared ,ID3D11Device * device11 ,ID3D12Device * device12 ,const D3D11_TEXTURE2D_DESC & desc)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L63)

The shared texture made again unless it already has the size and the typed format of desc.

### function `redefinition::Preset(const XessUpscalerPacket & packet)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L78)

The preset whose scale the frame's comes nearest. The scales are "ULTRA\_PERFORMANCE: 3.0,
PERFORMANCE: 2.0, BALANCED: 1.7, QUALITY: 1.5, ULTRA\_QUALITY: 1.3, AA: 1.0", the "legacy
(pre 1.3.0) scale factors" (xess.h, xessForceLegacyScaleFactors). They are FSR's, and the
context is set to them. The render size is the mod's, given with every frame. "XeSS
expects all the input buffers [...] to be in the returned resolution range"
(xessGetOptimalInputResolution).

### function `redefinition::ResultText(xess_result_t result)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L110)

A result code as the status and the log write it.

### function `redefinition::XessUpscaler::Get`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L116)

(documented at its other declaration)

### function `redefinition::XessUpscaler::SetStatus(int newState ,const std string & text)`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L122)

(documented at its other declaration)

### function `redefinition::XessUpscaler::Status(char * buffer ,int size)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L137)

(documented at its other declaration)

### function `redefinition::XessUpscaler::Version(char * buffer ,int size)`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L154)

(documented at its other declaration)

### function `redefinition::XessUpscaler::Attach(const void * newOwner ,ID3D11Device5 * newDevice11 ,ID3D11DeviceContext4 * newContext11 ,ID3D12Device * newDevice12 ,ID3D12CommandQueue * newQueue)`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L162)

(documented at its other declaration)

### function `redefinition::XessUpscaler::Detach(const void * detaching)`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L180)

(documented at its other declaration)

### function `redefinition::XessUpscaler::OnPacket(const void * data)`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L199)

(documented at its other declaration)

### function `redefinition::XessUpscaler::OnRelease`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L228)

(documented at its other declaration)

### function `redefinition::XessUpscaler::EnsureRuntimeLocked`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L238)

(documented at its other declaration)

### function `redefinition::XessUpscaler::EnsureFenceLocked`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L302)

(documented at its other declaration)

### function `redefinition::XessUpscaler::EnsureTexturesLocked(const XessUpscalerPacket & packet)`

[line 327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L327)

(documented at its other declaration)

### function `redefinition::XessUpscaler::EnsureContextLocked(const XessUpscalerPacket & packet)`

[line 356](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L356)

(documented at its other declaration)

### function `redefinition::XessUpscaler::UpscaleLocked(const XessUpscalerPacket & packet)`

[line 445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L445)

(documented at its other declaration)

### function `redefinition::XessUpscaler::WaitForListsLocked`

[line 535](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L535)

(documented at its other declaration)

### function `redefinition::XessUpscaler::ReleaseLocked`

[line 545](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.cpp#L545)

(documented at its other declaration)

