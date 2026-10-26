# src/DxgiProxy/Upscalers/AmdUpscaler.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp)

### variable `redefinition::kRuntimeName`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L25)

The DLL's file name, looked for in RuntimeFolder().

### function `redefinition::RuntimeFolder`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L28)

amdUpscalerDirectory, or next to the executable.

### function `redefinition::RuntimeSignature`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L35)

The folder, and the DLL in it.

### function `redefinition::Transition(ID3D12GraphicsCommandList * commandList ,ID3D12Resource * resource ,D3D12_RESOURCE_STATES from ,D3D12_RESOURCE_STATES to)`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L42)

One barrier on the list for the resource from one state to the other.

### function `redefinition::TextureDesc(void * texture ,D3D11_TEXTURE2D_DESC & desc)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L50)

The description of a D3D11 resource that is a 2D texture; false for anything else.

### function `redefinition::SameContext(const AmdUpscalerPacket & a ,const AmdUpscalerPacket & b)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L61)

Whether a context made for a can take b: the same sizes and the same creation flags.

### function `redefinition::Match(SharedTexture & shared ,ID3D11Device * device11 ,ID3D12Device * device12 ,const D3D11_TEXTURE2D_DESC & desc)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L71)

A shared texture of a Unity texture's size and typed format, made anew
when either differs.

### function `redefinition::AmdUpscaler::Get`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L82)

Never destroyed, like Dlss: at process exit the devices it holds may be gone.

### function `redefinition::AmdUpscaler::SetStatus(int newState ,const std string & text)`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L88)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::Provider(char * buffer ,int size)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L103)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::Status(char * buffer ,int size)`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L111)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::Attach(const void * newOwner ,ID3D11Device5 * newDevice11 ,ID3D11DeviceContext4 * newContext11 ,ID3D12Device * newDevice12 ,ID3D12CommandQueue * newQueue)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L132)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::Detach(const void * detaching)`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L150)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::OnPacket(const void * data)`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L169)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::OnRelease`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L199)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::EnsureRuntimeLocked`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L211)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::EnsureFenceLocked`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L261)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::EnsureTexturesLocked(const AmdUpscalerPacket & packet)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L290)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::EnsureMaskLocked(SharedTexture & shared ,void * texture)`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L324)

An optional mask's shared texture as the packet has it: made or matched for a
mask, released once the mask is gone.

### function `redefinition::AmdUpscaler::EnsureContextLocked(const AmdUpscalerPacket & packet)`

[line 353](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L353)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::UpscaleLocked(const AmdUpscalerPacket & packet)`

[line 471](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L471)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::WaitForListsLocked`

[line 598](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L598)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::ClearProviderLocked`

[line 608](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L608)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::ReleaseLocked`

[line 615](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.cpp#L615)

(documented at its other declaration)

