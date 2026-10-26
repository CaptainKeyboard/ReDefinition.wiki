# src/DxgiProxy/SwapChain/SwapChainProxyStreamline.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyStreamline.cpp)

### function `redefinition::SwapChainProxy::SetUpStreamline(IDXGIAdapter * adapter ,bool frameGenerationWanted)`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyStreamline.cpp#L22)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::CreateStreamlineSwapChain(IDXGIFactory2 * factory ,HWND hwnd ,const DXGI_SWAP_CHAIN_DESC1 & desc ,const DXGI_SWAP_CHAIN_FULLSCREEN_DESC * fullscreenDesc ,IDXGIOutput * restrictToOutput)`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyStreamline.cpp#L53)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::TearDownStreamline`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyStreamline.cpp#L118)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::StreamlineFrameLimit(UINT syncInterval)`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyStreamline.cpp#L149)

The most frames DLSS-G generates per rendered frame for this Present, 0 for no limit beyond
the GPU's. Without VSync it is 0. With VSync it follows NVIDIA's own table: "60Hz ... 4x",
"75Hz ... 5x". Above that "frames are generated faster than the display can present them,
causing frame queue backup" and latency grows (ProgrammingGuideDLSS\_G.md 22.7). It is a
fifteenth of the refresh rate over the sync interval, down to the table's row with a
hundredth of a row for rates such as 59.94 Hz, so 72 Hz stays at 4x. An unknown rate allows
one generated frame, not the GPU's most.

### function `redefinition::SwapChainProxy::NoteStreamlineFocus`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyStreamline.cpp#L178)

DLSS-G generates nothing while the game's window is not in the foreground. Streamline says
"DLSS-G disabled: window not focused" (sl.dlss\_g, shouldInterpolate) and presents the rendered
frames alone, with its status still fine. A benchmark started from another program's window
found its frame generation rows at 1.00 presented per rendered frame that way. The note is
said once per change, from the Present that asked it to generate. The foreground window of
this process counts as the game's.

### function `redefinition::SwapChainProxy::TakeFrameIndex(bool takeGameFrame)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyStreamline.cpp#L200)

The guide says "Ensure the frame index provided with the common constants matches the
presented frame (i.e., the frame index provided with Reflex markers ReflexMarker::ePresentStart
and ReflexMarker::ePresentEnd)" (ProgrammingGuideDLSS\_G.md 17.0). So the game's frame goes from
its main thread to this Present, as "Store a copy of the handle and use that in any async tasks
... asyncPresentFrame(currentFrame)" (ProgrammingGuide.md 2.10).

### function `redefinition::SwapChainProxy::BeginStreamlineFrame`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyStreamline.cpp#L268)

Without the game's frames, the presenting thread begins the next frame. It takes the index and
sleeps under it with Reflex: "Starting new frame, grab handle from SL" and then
slReflexSleep(\*currentFrame) (ProgrammingGuideReflex.md 5.0). Its wait comes "regardless of
Reflex Low Latency mode state" (8.0). The frame's constants, tags and markers go under the
same index when it is presented. With the game's frames, the game's main thread sleeps
instead (Streamline::BeginGameFrame).

### function `redefinition::SwapChainProxy::PresentWithStreamlineOff(const char * reason)`

[line 288](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyStreamline.cpp#L288)

DLSS-G off before the swapchain's size or full screen state changes: "Turn DLSS-G off ...
before any window manipulation (resize, maximize/minimize, full-screen transition, etc.) to
avoid potential deadlocks or instability" (ProgrammingGuideDLSS\_G.md 17.0). Options take effect
"in the next Present() call that executes after it" (6.0). So the shared colour is presented
once more with generation off: the last frame, or whatever Unity drew into it since, flushed
first. This runs on the presenting thread only, outside a Present. Another thread only
requests the next Present, because the lock the Present is taken under could hold both
threads up. The log says so.

### function `redefinition::SwapChainProxy::WaitForStreamlineInputs(UINT slot)`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyStreamline.cpp#L350)

(documented at its other declaration)

