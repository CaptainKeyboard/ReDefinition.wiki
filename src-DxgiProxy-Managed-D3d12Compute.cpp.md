# src/DxgiProxy/Managed/D3d12Compute.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp)

## struct `redefinition::Compiler`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L62)

The two functions of d3dcompiler\_47.dll the proxy calls.

### field `redefinition::Compiler::compile`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L65)

D3DCompile and D3DCompileFromFile, null where the DLL could not be loaded.

### field `redefinition::Compiler::ID3DBlob`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L66)

(with the comment of the run above)

### variable `redefinition::kUnusedMs`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L19)

A shared copy not used for this long is released.

### variable `redefinition::kDescriptors`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L21)

(with the comment of the run above)

### variable `redefinition::kConstantBufferSize`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L23)

Constant buffers are sized in multiples of 256 bytes.

### function `redefinition::HighestFeatureLevel(ID3D12Device * device)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L26)

The highest feature level the device supports, from 12\_2 down to 11\_0; 0 where it cannot say.

### function `redefinition::HighestShaderModel(ID3D12Device * device)`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L43)

"If the shader model version requested is higher than the version the
runtime understands, CheckFeatureSupport returns E\_INVALIDARG": asked from
the highest down.

### function `redefinition::LoadCompiler`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L71)

Loaded once, from System32 only, and never freed.

### function `redefinition::CopyText(ID3DBlob * blob ,char * buffer ,int size)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L89)

The blob's text into buffer, cut to fit; empty without one.

### function `redefinition::CompileComputeShader(const char * source ,int sourceLength ,const wchar_t * path ,const char * entry ,uint8_t * bytecode ,int capacity ,int & written ,char * messages ,int messagesSize)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L102)

(documented at its other declaration)

### function `redefinition::D3d12Compute::Get`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L150)

Never destroyed, like AmdUpscaler: at process exit the devices it holds may be
gone.

### function `redefinition::D3d12Compute::Attach(const void * newOwner ,ID3D11Device5 * newDevice11 ,ID3D11DeviceContext4 * newContext11 ,ID3D12Device * newDevice12 ,ID3D12CommandQueue * newQueue)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L156)

(documented at its other declaration)

### function `redefinition::D3d12Compute::Detach(const void * detaching)`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L198)

(documented at its other declaration)

### function `redefinition::D3d12Compute::Available(Capabilities & out)`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L212)

(documented at its other declaration)

### function `redefinition::D3d12Compute::OnCreatePass(const void * data)`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L219)

(documented at its other declaration)

### function `redefinition::D3d12Compute::OnDestroyPass(const void * data)`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L258)

(documented at its other declaration)

### function `redefinition::D3d12Compute::OnReleaseTexture(const void * data)`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L276)

(documented at its other declaration)

### function `redefinition::D3d12Compute::OnDispatch(const void * data)`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L295)

(documented at its other declaration)

### function `redefinition::D3d12Compute::PassStatus(int pass ,char * buffer ,int size)`

[line 517](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L517)

(documented at its other declaration)

### function `redefinition::D3d12Compute::Status(char * buffer ,int size)`

[line 529](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L529)

(documented at its other declaration)

### function `redefinition::D3d12Compute::EnsureRootSignatureLocked`

[line 545](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L545)

The root signature every pass is built against: t0-t7, u0-u7, b0, s0 and s1.

### function `redefinition::D3d12Compute::BuildLocked(Pass & pass)`

[line 610](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L610)

(documented at its other declaration)

### function `redefinition::D3d12Compute::EnsureQueueLocked`

[line 639](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L639)

(documented at its other declaration)

### function `redefinition::D3d12Compute::SharedForLocked(void * unityTexture ,bool write ,std string & problem)`

[line 709](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L709)

(documented at its other declaration)

### function `redefinition::D3d12Compute::CompletePendingLocked(Pass & pass)`

[line 751](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L751)

(documented at its other declaration)

### function `redefinition::D3d12Compute::WaitForSlotLocked(Slot & slot)`

[line 762](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L762)

(documented at its other declaration)

### function `redefinition::D3d12Compute::WaitForAllLocked`

[line 772](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L772)

(documented at its other declaration)

### function `redefinition::D3d12Compute::EvictLocked`

[line 782](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L782)

(documented at its other declaration)

### function `redefinition::D3d12Compute::ReleaseLocked`

[line 799](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L799)

The device is going or changing: what was made on it goes, the passes keep
their bytecode and are built again on the next device.

### function `redefinition::D3d12Compute::SetPassStatus(int pass ,int state ,const std string & text)`

[line 826](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L826)

(documented at its other declaration)

### function `redefinition::D3d12Compute::SetProblem(const std string & text)`

[line 840](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.cpp#L840)

(documented at its other declaration)

