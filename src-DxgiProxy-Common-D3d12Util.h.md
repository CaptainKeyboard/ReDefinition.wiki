# src/DxgiProxy/Common/D3d12Util.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/D3d12Util.h)

### function `redefinition::TypedFormat(DXGI_FORMAT format)`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/D3d12Util.h#L15)

FrameGenerationInputs.cpp: the typed format of a typeless one.

### function `redefinition::TransitionBarrier(ID3D12Resource * resource ,D3D12_RESOURCE_STATES from ,D3D12_RESOURCE_STATES to)`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/D3d12Util.h#L19)

A transition of every subresource of a D3D12 resource, as the copies into
the backbuffer and the upscaler's dispatch record them.

### function `redefinition::UavBarrier(ID3D12Resource * resource)`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/D3d12Util.h#L33)

An unordered-access barrier on one resource, or on all of them for null.

### function `redefinition::SrvDesc(DXGI_FORMAT format)`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/D3d12Util.h#L42)

A 2D texture's shader resource view of its one mip.

### function `redefinition::UavDesc(DXGI_FORMAT format)`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/D3d12Util.h#L53)

A 2D texture's unordered access view of its first mip.

### function `redefinition::ShareFormat(DXGI_FORMAT format)`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/D3d12Util.h#L65)

The format of a shared copy: the typed format of a typeless one, and the
linear twin of an sRGB one, which can be bound for unordered access.
CopyResource copies between formats of one group, so the bytes arrive as
they are.

### function `redefinition::SharedFence(ID3D11Device5 * device11 ,ID3D12Device * device12 ,Microsoft WRL ComPtr ID3D12Fence & fence12 ,Microsoft WRL ComPtr ID3D11Fence & fence11 ,const char * * failedCall nullptr)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/D3d12Util.h#L78)

A fence made on Direct3D 12 and opened on Direct3D 11. Where it fails and
failedCall is given, it names the call that failed.

### function `redefinition::StagingDesc(D3D11_TEXTURE2D_DESC desc)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/D3d12Util.h#L102)

The description of a texture the CPU reads back, made from the texture's own.

### function `redefinition::HalfToFloat(uint16_t half)`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/D3d12Util.h#L112)

A half float's value, infinities and NaN included.

### function `redefinition::FloatToHalf(float value)`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/D3d12Util.h#L146)

A float as a half, rounded towards zero: subnormal where it is that small, zero
below the smallest subnormal, infinity beyond the largest half.

