# src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp)

### function `redefinition::SwapChainProxy::QueryInterface(REFIID riid ,void * * object)`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L14)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::AddRef`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L69)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::Release`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L74)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::SetSourceSize(UINT width ,UINT height)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L85)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetSourceSize(UINT * width ,UINT * height)`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L90)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::SetMaximumFrameLatency(UINT maxLatency)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L95)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetMaximumFrameLatency(UINT * maxLatency)`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L100)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetFrameLatencyWaitableObject`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L110)

KSP creates the swapchain with FRAME\_LATENCY\_WAITABLE\_OBJECT and waits on
this handle every frame; without it Unity stops right after creation. Under XeSS-FG
it is the swapchain's own, or the proxy's semaphore (xessFgOwnWaitable), each
call a handle of its own to close: "When you are done with the handle, use
CloseHandle to close the handle" (Microsoft, GetFrameLatencyWaitableObject).

### function `redefinition::SwapChainProxy::SetMatrixTransform(const DXGI_MATRIX_3X2_F * matrix)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L123)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetMatrixTransform(DXGI_MATRIX_3X2_F * matrix)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L128)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetCurrentBackBufferIndex`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L133)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::CheckColorSpaceSupport(DXGI_COLOR_SPACE_TYPE space ,UINT * support)`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L138)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::SetColorSpace1(DXGI_COLOR_SPACE_TYPE space)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L144)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::ResizeBuffers1(UINT bufferCount ,UINT width ,UINT height ,DXGI_FORMAT format ,UINT flags ,const UINT * nodeMask ,IUnknown * const * presentQueue)`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L149)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::SetHDRMetaData(DXGI_HDR_METADATA_TYPE type ,UINT size ,void * metaData)`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L165)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::Target`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L171)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::ResolveTargetInterfaces`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L176)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::SetPrivateData(REFGUID name ,UINT size ,const void * data)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L200)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::SetPrivateDataInterface(REFGUID name ,const IUnknown * unknown)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L205)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetPrivateData(REFGUID name ,UINT * size ,void * data)`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L210)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetParent(REFIID riid ,void * * parent)`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L215)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetDevice(REFIID riid ,void * * device)`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L220)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::SetFullscreenState(BOOL fullscreenState ,IDXGIOutput * target)`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L233)

Logged: whether KSP switches to exclusive full screen through the proxy, and
what FSR's swapchain answers. AMD: "VRR and tearing are only available in
fullscreen mode" (frame-interpolation-swap-chain.md).

### function `redefinition::SwapChainProxy::GetFullscreenState(BOOL * fullscreenState ,IDXGIOutput * * target)`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L246)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetDesc(DXGI_SWAP_CHAIN_DESC * desc)`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L251)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::ResizeTarget(const DXGI_MODE_DESC * target)`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L256)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetContainingOutput(IDXGIOutput * * output)`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L270)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetFrameStatistics(DXGI_FRAME_STATISTICS * stats)`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L275)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetLastPresentCount(UINT * count)`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L280)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetDesc1(DXGI_SWAP_CHAIN_DESC1 * desc)`

[line 285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L285)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetFullscreenDesc(DXGI_SWAP_CHAIN_FULLSCREEN_DESC * desc)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L290)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetHwnd(HWND * hwnd)`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L295)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetCoreWindow(REFIID riid ,void * * unk)`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L304)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::IsTemporaryMonoSupported`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L309)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetRestrictToOutput(IDXGIOutput * * output)`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L314)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::SetBackgroundColor(const DXGI_RGBA * colour)`

[line 319](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L319)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetBackgroundColor(DXGI_RGBA * colour)`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L324)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::SetRotation(DXGI_MODE_ROTATION rotation)`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L329)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::GetRotation(DXGI_MODE_ROTATION * rotation)`

[line 334](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyForwarding.cpp#L334)

(documented at its other declaration)

