# src/DxgiProxy/SwapChain/SwapChainProxyPresent.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPresent.cpp)

### function `redefinition::SwapChainProxy::WaitForUnityWork`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPresent.cpp#L25)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::SignalFrameDone`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPresent.cpp#L39)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::ResetCommandList`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPresent.cpp#L48)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::CopySharedColourAndExecute`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPresent.cpp#L61)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::WaitForFrame(UINT64 value)`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPresent.cpp#L107)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::NoteDeviceRemoved`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPresent.cpp#L121)

Said once, with the reason: every Present after a removal reaches
nothing, and FSR's swapchain goes on returning success.

### function `redefinition::SwapChainProxy::PresentUncopied(UINT syncInterval ,UINT flags ,const char * why ,uint32_t lowLatencyFrame)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPresent.cpp#L145)

Every way out of the copy below leaves the frame unpresented: the display
keeps what it has, Unity is told the Present failed, and the picture is
black or frozen until something else puts it right. A frame that cannot be
copied is better shown as the one before it, so the swapchain is presented
as it stands and Unity is told the frame went out. The context lock is the
copy path's, because Present is where interpolation is requested.

### function `redefinition::SwapChainProxy::PresentTest(UINT syncInterval ,UINT flags)`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPresent.cpp#L178)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::CountPresent(uint32_t framesPresented)`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPresent.cpp#L192)

For the mod's window (KspFgCounters): one more frame rendered, and as
many presented as the swapchain counted since the last one -- FSR's
own count, generated frames included, trailing a little as its
presenter thread presents them. Outside the lock, on the thread that
presents.

### function `redefinition::SwapChainProxy::CopyAndPresent(UINT syncInterval ,UINT flags)`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPresent.cpp#L221)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::Present(UINT syncInterval ,UINT flags)`

[line 530](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPresent.cpp#L530)

(documented at its other declaration)

### function `redefinition::SwapChainProxy::Present1(UINT syncInterval ,UINT flags ,const DXGI_PRESENT_PARAMETERS * parameters)`

[line 549](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/SwapChainProxyPresent.cpp#L549)

(documented at its other declaration)

