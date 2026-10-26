# src/DxgiProxy/SwapChainProxyStreamline.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxyStreamline.cpp)

### function `redefinition::SwapChainProxy::SetUpStreamline(IDXGIAdapter * adapter ,bool frameGenerationWanted)`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxyStreamline.cpp#L22)

(undocumented)

### function `redefinition::SwapChainProxy::CreateStreamlineSwapChain(IDXGIFactory2 * factory ,HWND hwnd ,const DXGI_SWAP_CHAIN_DESC1 & desc ,const DXGI_SWAP_CHAIN_FULLSCREEN_DESC * fullscreenDesc ,IDXGIOutput * restrictToOutput)`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxyStreamline.cpp#L53)

(undocumented)

### function `redefinition::SwapChainProxy::TearDownStreamline`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxyStreamline.cpp#L118)

(undocumented)

### function `redefinition::SwapChainProxy::StreamlineFrameLimit(UINT syncInterval)`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxyStreamline.cpp#L151)

The most frames DLSS-G generates per rendered frame for this Present, 0 for
no limit beyond the GPU's. Without VSync none. With it, NVIDIA's own table:
"60Hz ... 4x", "75Hz ... 5x", above which "frames are generated faster than the
display can present them, causing frame queue backup" and latency grows
(ProgrammingGuideDLSS\_G.md 22.7) -- a multiplier of a fifteenth of the rate
frames are shown at: the refresh rate over the sync interval, down to the
table's row, with a hundredth of a row for rates such as 59.94 Hz -- 72 Hz
stays at 4x. A rate not known yet allows one generated frame, not the GPU's
most.

### function `redefinition::SwapChainProxy::NoteStreamlineFocus`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxyStreamline.cpp#L180)

DLSS-G generates nothing while the game's window is not in the foreground: Streamline
says "DLSS-G disabled: window not focused" (sl.dlss\_g, shouldInterpolate) and presents
the rendered frames alone, with its status still fine -- a benchmark started from
another program's window found its frame generation rows at 1.00 presented per
rendered frame that way. Said once per change, from the Present that asked it to
generate; the foreground window of this process counts as the game's.

### function `redefinition::SwapChainProxy::TakeFrameIndex(bool takeGameFrame)`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxyStreamline.cpp#L203)

"Ensure the frame index provided with the common constants matches the
presented frame (i.e., the frame index provided with Reflex markers
ReflexMarker::ePresentStart and ReflexMarker::ePresentEnd)"
(ProgrammingGuideDLSS\_G.md 17.0): the game's frame from its main thread
to this Present, as "Store a copy of the handle and use that in any async
tasks ... asyncPresentFrame(currentFrame)" (ProgrammingGuide.md 2.10).

### function `redefinition::SwapChainProxy::BeginStreamlineFrame`

[line 272](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxyStreamline.cpp#L272)

Without the game's frames, the next frame's index taken where the
presenting thread begins it, and Reflex's sleep under it: "Starting new
frame, grab handle from SL" and then slReflexSleep(\*currentFrame)
(ProgrammingGuideReflex.md 5.0) -- its wait "regardless of Reflex Low
Latency mode state" (8.0). The frame's constants, tags and markers go under
the same index when it is presented. With them, the game's main thread
sleeps instead (Streamline::BeginGameFrame).

### function `redefinition::SwapChainProxy::PresentWithStreamlineOff(const char * reason)`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxyStreamline.cpp#L294)

DLSS-G off before the swapchain's size or full screen state changes: "Turn
DLSS-G off ... before any window manipulation (resize, maximize/minimize,
full-screen transition, etc.) to avoid potential deadlocks or instability"
(ProgrammingGuideDLSS\_G.md 17.0) -- and options take effect "in the next
Present() call that executes after it" (6.0). So the shared colour is
presented once more with generation off: the last frame, or whatever Unity
drew into it since, flushed first. On the presenting thread
only, which then is not inside a Present. From any other thread, where the
lock the Present is taken under could hold both threads up, only a request
for the next Present is left, and the log says so.

### function `redefinition::SwapChainProxy::WaitForStreamlineInputs(UINT slot)`

[line 356](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxyStreamline.cpp#L356)

(undocumented)

