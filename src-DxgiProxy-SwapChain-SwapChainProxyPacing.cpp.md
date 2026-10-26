# src/DxgiProxy/SwapChain/SwapChainProxyPacing.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPacing.cpp)

### function `redefinition::SwapChainProxy::ApplyPacingTuning`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPacing.cpp#L33)

How evenly generated frames are spaced. FSR's swapchain owns two worker
threads for this, and these are the settings it exposes, at AMD's defaults.
Hybrid spin -- "Less precise, but power saving" in AMD's header -- is a
setting (fgPacingHybridSpin).

### function `redefinition::ExactRefreshRate(const wchar_t * gdiDeviceName)`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPacing.cpp#L65)

The refresh rate of the display a GDI device name belongs to, as
Windows keeps it: a fraction, so 59.94 and 143.98 Hz stay what they
are. 0 where it is not found.

### function `redefinition::QueryRefreshRate(HWND window)`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPacing.cpp#L100)

The refresh rate of the window's monitor: the exact one from the display configuration, otherwise
DEVMODE's whole hertz; 0 where neither knows.

### function `redefinition::SwapChainProxy::QueryWindowRefreshRate`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPacing.cpp#L122)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::MonitorRefreshRate`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPacing.cpp#L133)

The refresh rate the window's monitor runs at, as a thread of its own last found it. The
thread asks every two seconds and after a resize, so a window moved to another monitor or a
mode changed in Windows follows. It never asks on the present path, where the query, a round
trip to the display driver, would land in a frame. It asks only while the limit asks for the
rate (PauseRefreshMonitor). The result is 0 until the first answer. After a pause it is the
last one, until the query that resuming asks for returns.

### function `redefinition::SwapChainProxy::LimitToHalfRefresh(UINT syncInterval)`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPacing.cpp#L185)

fgHalfRefreshLimit, after a Present without VSync whose frame frame generation generated from.
The wait comes before the game starts its next frame, so it delays
reading input rather than a finished frame on its way to the GPU.

The limit is 2 % below half the refresh rate. AMD says "The application
should ensure that the rendered frame rate is slightly below half the desired output frame
rate". That also keeps real and generated frames inside a VRR window. A frame more than half a
millisecond late starts the schedule anew from now. Catching up would bunch real frames
together, and FSR paces the generated ones from their spacing.

### function `redefinition::SwapChainProxy::ReleaseLimitTimer`

[line 278](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPacing.cpp#L278)

The timer, the raised system timer resolution and the refresh rate's
queries, once the limit is off.

### function `redefinition::SwapChainProxy::PauseRefreshMonitor`

[line 298](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPacing.cpp#L298)

From the present path: the thread stops asking, and nothing here waits for
it -- it may be inside a query.

### function `redefinition::SwapChainProxy::StopRefreshMonitor`

[line 306](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPacing.cpp#L306)

On the way out: wakes the thread and waits for it, at most the one query
it may be in.

### function `redefinition::SwapChainProxy::RecordFrameTime`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPacing.cpp#L318)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::ReportFrameTimes`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPacing.cpp#L345)

(documented at its other declaration)

