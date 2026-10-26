# src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp)

### function `redefinition::TypedFormat(DXGI_FORMAT format)`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L25)

(documented at its other declaration)

### function `redefinition::FlipVariant(DXGI_FORMAT typed)`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L48)

Which flip shader variant a format needs, or -1 for none.

### variable `redefinition::kFlipShader`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L69)

Row y of the destination is row height-1-y of the source. That is
the whole flip.

### variable `redefinition::kFlipChannelTypes`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L81)

(with the comment of the run above)

### function `redefinition::SharedTexture::Create(ID3D11Device * device11 ,ID3D12Device * device12 ,UINT newWidth ,UINT newHeight ,DXGI_FORMAT newFormat)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L86)

(documented at its other declaration)

### function `redefinition::SharedTexture::Reset`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L155)

(documented at its other declaration)

### function `redefinition::SharedTexture::AsFfx(uint32_t usage ,uint32_t state)`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L168)

The helper's order is resource, state, additional usages
(ffx\_api\_dx12.h: "ffxApiGetResourceDX12(ID3D12Resource\* pRes, uint32\_t
state, uint32\_t additionalUsages)"), and it ORs the usages into those it
reads from the resource's description.

### function `redefinition::FrameGeneration::CreateInputLocked(Input & input ,ID3D11Resource * unity ,DXGI_FORMAT sharedFormat)`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L175)

(documented at its other declaration)

### function `redefinition::FrameGeneration::RetireLocked(SharedTexture & texture)`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L230)

Not released here: frames still on the GPU may read them. A texture
released while one does is a GPU fault: the proxy's D3D12 device is removed,
and nothing reaches the screen any more. In D3D12 "all resource
and description memory lifetimes are the sole responsibly of the app to
maintain for the proper duration" (Microsoft, Important Changes from
Direct3D 11 to Direct3D 12).

### function `redefinition::FrameGeneration::ReleaseRetiredLocked(uint64_t lastSignalled ,uint64_t completedAtStart ,uint64_t completedNow ,ffxContext * swapChainContext)`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L241)

(documented at its other declaration)

### function `redefinition::FrameGeneration::RetiredCount`

[line 298](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L298)

(documented at its other declaration)

### function `redefinition::FrameGeneration::CheckMotionSize(UINT & width ,UINT & height)`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L304)

(documented at its other declaration)

### function `redefinition::FrameGeneration::RegisterInputs(ID3D11Resource * newDepth ,ID3D11Resource * newMotion ,ID3D11Resource * newHudLess)`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L318)

(documented at its other declaration)

### function `redefinition::FrameGeneration::ShareInputsLocked(ID3D11Resource * newDepth ,ID3D11Resource * newMotion ,ID3D11Resource * newHudLess)`

[line 335](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L335)

(documented at its other declaration)

### function `redefinition::FrameGeneration::OnFramePacket(const void * data)`

[line 367](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L367)

(documented at its other declaration)

### function `redefinition::FrameGeneration::EnsureFlipLocked`

[line 392](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L392)

(documented at its other declaration)

### function `redefinition::FrameGeneration::CanFlipLocked(Input & input)`

[line 443](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L443)

(documented at its other declaration)

### function `redefinition::FrameGeneration::FlipLocked(Input & input)`

[line 449](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L449)

(documented at its other declaration)

### function `redefinition::FrameGeneration::CopyInputLocked(Input & input ,bool flip)`

[line 472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L472)

(documented at its other declaration)

### function `redefinition::FrameGeneration::CaptureForPresent(unsigned int newSlot)`

[line 487](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L487)

Everything Unity drew this frame is submitted by the time it presents,
so copies made here are of this frame.

### function `redefinition::FrameGeneration::RegisterBackBuffer(const void * caller ,ID3D11Texture2D * backBuffer)`

[line 544](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L544)

(documented at its other declaration)

### function `redefinition::FrameGeneration::ReleaseBackBuffer(const void * caller ,void * swapChain)`

[line 583](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationInputs.cpp#L583)

(documented at its other declaration)

