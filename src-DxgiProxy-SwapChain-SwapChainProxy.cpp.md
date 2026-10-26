# src/DxgiProxy/SwapChain/SwapChainProxy.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxy.cpp)

### function `redefinition::FrameGenerationTechnique`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxy.cpp#L35)

(documented at its other declaration)

### function `redefinition::FrameGenerationTechniqueWanted`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxy.cpp#L44)

(documented at its other declaration)

### function `redefinition::FrameCounters(uint32_t & rendered ,uint32_t & presented)`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxy.cpp#L49)

(documented at its other declaration)

### function `redefinition::DeviceRemovedReason`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxy.cpp#L60)

(documented at its other declaration)

### function `redefinition::FrameGenerationSwapChainPresent`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxy.cpp#L65)

(documented at its other declaration)

### function `redefinition::PresentingWindow`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxy.cpp#L70)

(documented at its other declaration)

### function `redefinition::Describe(const DXGI_SWAP_CHAIN_DESC1 & desc)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxy.cpp#L78)

A swapchain description in one line for the log.

### function `redefinition::SwapChainProxy::Create(IDXGIFactory2 * factory ,IUnknown * device ,HWND hwnd ,const DXGI_SWAP_CHAIN_DESC1 & desc ,const DXGI_SWAP_CHAIN_FULLSCREEN_DESC * fullscreenDesc ,IDXGIOutput * restrictToOutput ,IDXGISwapChain1 * * result)`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxy.cpp#L94)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::CreateMeasuring(IUnknown * device ,HWND hwnd ,IDXGISwapChain1 * real ,const DXGI_SWAP_CHAIN_DESC1 & desc ,IDXGISwapChain1 * * result)`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxy.cpp#L131)

(documented at its other declaration)

### function `redefinition::~SwapChainProxy`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxy.cpp#L160)

The GPU idle first; then low latency, the upscalers, compute and frame generation detached, and the
swapchains and contexts of FidelityFX, XeSS-FG and Streamline torn down in the order their SDKs ask.

### function `redefinition::SwapChainProxy::Initialise(IDXGIFactory2 * factory ,ID3D11Device * device ,HWND hwnd ,const DXGI_SWAP_CHAIN_DESC1 & desc ,const DXGI_SWAP_CHAIN_FULLSCREEN_DESC * fullscreenDesc ,IDXGIOutput * restrictToOutput)`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxy.cpp#L248)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::CreatePresentationSwapChain(IDXGIFactory2 * factory ,HWND hwnd ,const DXGI_SWAP_CHAIN_DESC1 & desc ,const DXGI_SWAP_CHAIN_FULLSCREEN_DESC * fullscreenDesc ,IDXGIOutput * restrictToOutput)`

[line 478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxy.cpp#L478)

(documented at its other declaration)

