# src/DxgiProxy/XessFg.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp)

### variable `redefinition::kXellName`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L19)

The two DLLs' file names, looked for in RuntimeFolder().

### variable `redefinition::kFgName`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L20)

(with the comment of the run above)

### variable `redefinition::kOldestMajor`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L23)

The oldest libxess\_fg.dll the proxy's tags suit (XeSS SDK 2.1.1).

### variable `redefinition::kOldestMinor`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L24)

(with the comment of the run above)

### variable `redefinition::kOldestPatch`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L25)

(with the comment of the run above)

### function `redefinition::RuntimeFolder`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L28)

xessFgDirectory, or next to the executable.

### variable `redefinition::kLogLines`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L36)

Their messages into the log, "called from other threads" too, at most
kLogLines of them: a warning a frame would fill it.

### function `redefinition::TakeLogLine`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L40)

Whether one more DLL message may go into the log; says so once when the limit is reached.

### function `redefinition::LevelName(int level)`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L49)

The name of a logging level, the same numbers for both DLLs (debug 0 to error 3).

### function `redefinition::OnFgMessage(const char * message ,int32_t level ,void *)`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L55)

libxess\_fg.dll's logging callback, into the log under the shared line limit.

### function `redefinition::OnXellMessage(const char * message ,xell_logging_level_t level)`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L62)

libxell.dll's logging callback, into the log under the shared line limit.

### function `redefinition::Resolve(HMODULE module ,const char * name ,T & function)`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L69)

The DLL's export of that name into the function pointer; false where it lacks it.

### function `redefinition::ResultText(int result)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L77)

A result code as the log writes it.

### function `redefinition::XessFg::Get`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L83)

(undocumented)

### function `redefinition::XessFg::NoteLocked(const std string & text)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L89)

(undocumented)

### function `redefinition::XessFg::Note(const std string & text)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L95)

(undocumented)

### function `redefinition::XessFg::Why`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L101)

(undocumented)

### function `redefinition::XessFg::Versions`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L107)

(undocumented)

### function `redefinition::XessFg::LoadXell`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L118)

Loaded by path from the folder, as the XeSS upscaler's libxess.dll is
(XessUpscaler.cpp): libxess\_fg.dll looks for XeLL's functions itself
("XeLL library does not contains required functions",
XEFG\_SWAPCHAIN\_RESULT\_ERROR\_LATENCY\_REDUCTION\_FUNCTION\_MISSING), and a module
already loaded under its name is the one it finds.

### function `redefinition::XessFg::LoadFrameGeneration`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L162)

(undocumented)

### function `redefinition::XessFg::CreateXell(ID3D12Device * device)`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L246)

"The function will return XELL\_RESULT\_ERROR\_UNSUPPORTED\_DEVICE if the device is
not supported or XELL\_RESULT\_ERROR\_UNSUPPORTED\_DRIVER if the installed driver is
not supported. No context will get created in such cases. The application should
validate if the context is not a null pointer and if the return value is
XELL\_RESULT\_SUCCESS" (xell\_developer\_guide\_english.md, Initialization).

### function `redefinition::XessFg::DestroyXell(xell_context_handle_t context)`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L267)

(undocumented)

### function `redefinition::XessFg::XellSetSleepMode(xell_context_handle_t context ,bool lowLatency ,uint32_t minimumIntervalUs ,bool boost)`

[line 285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L285)

"The function call needs to be done only once after settings change", and
"application must ensure any GPU activity is finished before xellSetSleepMode
is called" (xell\_developer\_guide\_english.md, Enable Features, Integration
Checklist). The frame limit is XeLL's where one is asked for: "FPS Cap is
controlled via xellSetSleepMode API when Low Latency mode is active", and
"Having both, application frame limiter and XeLL active at the same time is
discouraged" -- the proxy's own then stays off (CopyAndPresent).

### function `redefinition::XessFg::XellSleep(xell_context_handle_t context ,uint32_t frameId)`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L304)

(undocumented)

### function `redefinition::XessFg::XellMarker(xell_context_handle_t context ,uint32_t frameId ,xell_latency_marker_type_t marker)`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L309)

(undocumented)

### function `redefinition::XessFg::CreateSwapChain(ID3D12Device * device ,ID3D12CommandQueue * queue ,IDXGIFactory2 * factory ,HWND window ,const DXGI_SWAP_CHAIN_DESC1 & desc ,const DXGI_SWAP_CHAIN_FULLSCREEN_DESC * fullscreen ,xell_context_handle_t xell ,const SwapChainOptions & options ,xefg Handle & context ,ComPtr IDXGISwapChain3 & swapChain ,uint32_t & framesMost)`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L315)

(undocumented)

### function `redefinition::XessFg::Destroy(xefg Handle context)`

[line 420](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L420)

"Calling xefgSwapChainDestroy will release all resources owned by the frame
generation context. The function will return an error if the application has
any outstanding references to the proxy swap chain object" (Shutdown).

### function `redefinition::XessFg::SetEnabled(xefg Handle context ,bool enabled)`

[line 431](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L431)

(undocumented)

### function `redefinition::XessFg::SetPresentId(xefg Handle context ,uint32_t presentId)`

[line 436](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L436)

(undocumented)

### function `redefinition::XessFg::TagResource(xefg Handle context ,uint32_t presentId ,const xefg D3d12ResourceData & data)`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L441)

(undocumented)

### function `redefinition::XessFg::TagConstants(xefg Handle context ,uint32_t presentId ,const xefg FrameConstants & constants)`

[line 448](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L448)

(undocumented)

### function `redefinition::XessFg::LastPresentStatus(xefg Handle context ,xefg PresentStatus & status)`

[line 453](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L453)

(undocumented)

### function `redefinition::XessFg::SetUiComposition(xefg Handle context ,bool enabled)`

[line 459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L459)

(undocumented)

### function `redefinition::XessFg::DebugFeature(xefg Handle context ,int32_t feature ,bool enabled)`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L466)

(undocumented)

### function `redefinition::XessFg::SetFrames(xefg Handle context ,uint32_t frames)`

[line 473](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L473)

(undocumented)

### function `redefinition::XessFg::SetSceneChangeThreshold(xefg Handle context ,float threshold)`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/XessFg.cpp#L480)

(undocumented)

