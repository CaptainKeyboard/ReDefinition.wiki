# src/DxgiProxy/SwapChain/SwapChainProxyXess.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyXess.cpp)

### function `redefinition::SwapChainProxy::CreateXessSwapChain(IDXGIFactory2 * factory ,HWND hwnd ,const DXGI_SWAP_CHAIN_DESC1 & desc ,const DXGI_SWAP_CHAIN_FULLSCREEN_DESC * fullscreenDesc)`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyXess.cpp#L20)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::TearDownXess`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyXess.cpp#L170)

"Release the proxy swap chain. ... xefgSwapChainDestroy(xefgContext);
xellDestroyContext(xellContext);" (xess\_fg\_developer\_guide\_english.md,
Shutdown), once every reference to it is gone: the proxy's own, and its
interfaces'. Nothing else keeps one -- the backbuffer is asked for and let go
within each Present.

### function `redefinition::SwapChainProxy::ReleaseOwnWaitable`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyXess.cpp#L192)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::FollowXellLimit(double refresh)`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyXess.cpp#L206)

XeLL's frame limit (fgHalfRefreshLimit) as the settings and the monitor's refresh rate have
it, the presented frames slightly below the refresh rate, as CreateXessSwapChain made it.
The guide says "The function call needs to be done only once after settings change"
(xell\_developer\_guide\_english.md, Enable Features). So the call comes only when the interval
differs from the one set. It comes once "any GPU activity is finished before xellSetSleepMode
is called" (Integration Checklist), which means the proxy's queue, which XeSS-FG's work is
on, has passed the last frame's Present. A refresh rate not yet known leaves the limit as it
stands.

### function `redefinition::SwapChainProxy::SetUpIntelXell`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyXess.cpp#L254)

XeLL on an Intel GPU without XeSS-FG. The guide says "Supported devices: Intel Arc A-Series or
later, any non-Intel GPU supporting XeSS-FG". On any other GPU "XeLL requires XeSS-FG to be
supported on the device in order to perform latency reduction"
(xell\_developer\_guide\_english.md, Requirements, Cross-vendor support). It is made only where
xell asks for it: "The application can disable XeLL when frame generation is disabled"
(xess\_fg\_developer\_guide\_english.md, Connect with XeLL). Its mode is as lowLatency says, set
before the first frame. It has no frame limit, which fgHalfRefreshLimit sets only while frames
are generated.

