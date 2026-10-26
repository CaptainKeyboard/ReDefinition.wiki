# src/DxgiProxy/FrameGeneration/FrameGenerationXess.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationXess.cpp)

### variable `redefinition::kRetryMs`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationXess.cpp#L29)

How long XeSS-FG stays off after it switched itself off or refused to come on,
before it is asked again.

### variable `redefinition::kResultsLogged`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationXess.cpp#L31)

Its results logged, at most: one a frame would fill the log.

### function `redefinition::ResultText(xefg Result result)`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationXess.cpp#L33)

(documented at its other declaration)

### function `redefinition::Positive(float value)`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationXess.cpp#L39)

Whether a value is finite and above 0.

### function `redefinition::Scale(float value)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationXess.cpp#L45)

Whether a motion vector scale is finite and not 0.

### function `redefinition::RefusedConstants(const FramePacket & packet ,bool scaleFixed)`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationXess.cpp#L57)

Why XeSS-FG cannot use the packet's constants, nullptr where it can. A motion vector scale
of 0 gives XEFG\_SWAPCHAIN\_RESULT\_ERROR\_INVALID\_ARGUMENT in OptiScaler's fork ("so 0.0f
inputs safely default to 1.0f"). Intel's header names no range, and libxess\_fg 1.3.1 took
it in the harness. But it turns every vector to none. A projection from no near plane,
far plane or field of view is none: "View/Projection matrices required"
(xess\_fg\_developer\_guide\_english.md, Inputs). The scale is left out where it is made 1
instead.

### function `redefinition::ViewMatrix(const FramePacket & packet ,float view)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationXess.cpp#L82)

The view matrix, world to view, for row vectors and row by row, as the projection beside
it is. The guide says "viewMatrix - scene view matrix in a row-major order without applied
jitter" (Frame Constants), and its example stores DirectXMath's matrices, which are for
row vectors. The view space is the one the packet's viewToClip takes: down +z along
forward, x right, y up (FrameGeneration.h, FramePacket; StreamlineCamera.cs). The camera
is at the packet's position.

### function `redefinition::FrameGeneration::UseXess(const void * caller ,xefg Handle newContext ,uint32_t framesMost)`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationXess.cpp#L98)

(documented at its other declaration)

### function `redefinition::FrameGeneration::PrepareXessLocked(uint32_t presentId ,const char * holdOff ,IDXGISwapChain * chain ,UINT presentSync)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationXess.cpp#L139)

(documented at its other declaration)

### function `redefinition::FrameGeneration::XessOffLocked(const char * reason)`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationXess.cpp#L441)

(documented at its other declaration)

### function `redefinition::FrameGeneration::NoteExclusiveFullScreen(IDXGISwapChain * chain)`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationXess.cpp#L466)

Said once: "Frame generation cannot be enabled while the application is in the
fullscreen exclusive mode. If the application enters fullscreen exclusive mode
while XeSS-FG is enabled, frame generation will be disabled and the swap chain
will switch to a passthrough mode" (Enabling Frame Generation). Asked of the
swapchain only where switching on failed or it switched itself off.

### function `redefinition::FrameGeneration::ReadXessStateLocked(IDXGISwapChain * chain)`

[line 483](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationXess.cpp#L483)

"It populates the provided xefg\_swapchain\_present\_status\_t structure with the
last interpolation result, number of frames queued for the presentation, and an
indicator of whether XeSS-FG was enabled" (Present Status).

