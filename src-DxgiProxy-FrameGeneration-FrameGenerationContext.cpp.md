# src/DxgiProxy/FrameGeneration/FrameGenerationContext.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationContext.cpp)

### function `redefinition::FrameGeneration::RebuildContextLocked(void * swapChain)`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationContext.cpp#L21)

(documented at its other declaration)

### function `redefinition::FrameGeneration::ForgetContextFailuresLocked`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationContext.cpp#L27)

(documented at its other declaration)

### function `redefinition::FrameGeneration::AttemptWaitingLocked(ULONGLONG now)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationContext.cpp#L34)

(documented at its other declaration)

### function `redefinition::FrameGeneration::RetryContext`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationContext.cpp#L39)

(documented at its other declaration)

### function `redefinition::FrameGeneration::EnsureContextLocked`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationContext.cpp#L46)

(documented at its other declaration)

### function `redefinition::FrameGeneration::DestroyContextLocked(void * swapChain)`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationContext.cpp#L185)

AMD's shutdown order: "Disable frame generation and UI composition on the
proxy swap chain via ffx::Configure. This configure call waits for the
proxy swap chain to complete GPU work ... that references Frame
Generation resources." Only then does the context go.

### function `redefinition::FrameGeneration::ConfigureOffLocked(void * swapChain ,const char * reason)`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationContext.cpp#L207)

A frame without generation: switched off in the mod, no inputs this
frame, or on the way out. Configure runs all the same -- "This must be
called once per frame" -- with frameGenerationEnabled false, as AMD's
sample sets it every frame, and without the callback. Logged when the
state changes, not every frame.

