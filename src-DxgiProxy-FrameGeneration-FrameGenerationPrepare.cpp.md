# src/DxgiProxy/FrameGeneration/FrameGenerationPrepare.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationPrepare.cpp)

### function `redefinition::FrameGenerationDispatch(ffxDispatchDescFrameGeneration * params ,void * userContext)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationPrepare.cpp#L26)

The swapchain calls this when it wants an interpolated frame, and it
is forwarded to the frame generation context. Without it the context
exists and the prepare pass runs, but nothing asks for the work, and
no frame is generated.

### function `redefinition::FrameGeneration::LogInputsLocked`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationPrepare.cpp#L55)

Everything handed to FSR, in one line.

### function `redefinition::FrameGeneration::CancelPreparedLocked(void * swapChain ,const char * reason)`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationPrepare.cpp#L76)

(documented at its other declaration)

### function `redefinition::FrameGeneration::PrepareForPresentLocked(void * swapChain ,ID3D12GraphicsCommandList * commandList)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationPrepare.cpp#L93)

(documented at its other declaration)

