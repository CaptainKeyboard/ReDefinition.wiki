# src/DxgiProxy/SwapChainProxy.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h)

### class `redefinition::SwapChainProxy`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L44)

Stands in for the swapchain Unity asked for.

Unity renders into a shared D3D11 texture it believes is the backbuffer.
On Present that texture is copied into the backbuffer of a real D3D12
swapchain, and that swapchain presents. The D3D11 swapchain is never
created.

The D3D12 swapchain is Streamline's while DLSS frame generation can run,
Intel's XeSS-FG's while XeSS's can, FidelityFX's while FSR's can, and a plain
one otherwise. The inputs frame
generation reads are taken for it in Present too (FrameGeneration).

Everything that is not GetBuffer or Present is forwarded to the real D3D12
swapchain, which knows the right answers about outputs, statistics and
fullscreen state.

IDXGISwapChain4 rather than IDXGISwapChain1: KSP asks for the swapchain flag
FRAME\_LATENCY\_WAITABLE\_OBJECT, and the handle that goes with it is only
reachable through IDXGISwapChain2. Answering E\_NOINTERFACE there stops Unity
right after the swapchain is created.

### function `redefinition::SwapChainProxy::Create(IDXGIFactory2 * factory ,IUnknown * device ,HWND hwnd ,const DXGI_SWAP_CHAIN_DESC1 & desc ,const DXGI_SWAP_CHAIN_FULLSCREEN_DESC * fullscreenDesc ,IDXGIOutput * restrictToOutput ,IDXGISwapChain1 * * result)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L50)

Returns a failure HRESULT if anything at all goes wrong, so the caller
can fall back to creating the swapchain Unity asked for, and a failing
proxy leaves a game that starts.

### function `redefinition::SwapChainProxy::CreateMeasuring(IUnknown * device ,HWND hwnd ,IDXGISwapChain1 * real ,const DXGI_SWAP_CHAIN_DESC1 & desc ,IDXGISwapChain1 * * result)`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L62)

Measuring pass-through: wraps the swapchain the game actually asked
for and forwards everything, timing Present on the way. Gives the
D3D11 baseline from the same code that measures the D3D12 path.

### function `redefinition::SwapChainProxy::QueryInterface(REFIID riid ,void * * object)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L71)

IUnknown. The interfaces up to IDXGISwapChain1 always, the later ones only where the swapchain behind
has them; anything else goes to the real swapchain in measuring mode and is refused, logged, otherwise.

### function `redefinition::SwapChainProxy::AddRef`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L73)

One reference more on the proxy's own count.

### function `redefinition::SwapChainProxy::Release`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L75)

One reference fewer; the proxy deletes itself when none is left.

### function `redefinition::SwapChainProxy::SetPrivateData(REFGUID name ,UINT size ,const void * data)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L78)

IDXGIObject: private data and the parent are those of the swapchain behind (Target).

### function `redefinition::SwapChainProxy::SetPrivateDataInterface(REFGUID name ,const IUnknown * unknown)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L80)

Forwarded to the swapchain behind (Target).

### function `redefinition::SwapChainProxy::GetPrivateData(REFGUID name ,UINT * size ,void * data)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L82)

Forwarded to the swapchain behind (Target).

### function `redefinition::SwapChainProxy::GetParent(REFIID riid ,void * * parent)`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L84)

The factory of the swapchain behind (Target).

### function `redefinition::SwapChainProxy::GetDevice(REFIID riid ,void * * device)`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L87)

IDXGIDeviceSubObject: the D3D11 device the caller made the swapchain with, never the D3D12 one.

### function `redefinition::SwapChainProxy::Present(UINT syncInterval ,UINT flags)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L91)

IDXGISwapChain. The frame Unity rendered copied into the D3D12 swapchain and presented
(CopyAndPresent); DXGI\_PRESENT\_TEST only asks (PresentTest); timed in either mode.

### function `redefinition::SwapChainProxy::GetBuffer(UINT buffer ,REFIID riid ,void * * surface)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L93)

The shared texture for every index: the backbuffer Unity renders into.

### function `redefinition::SwapChainProxy::SetFullscreenState(BOOL fullscreen ,IDXGIOutput * target)`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L94)

(undocumented)

### function `redefinition::SwapChainProxy::GetFullscreenState(BOOL * fullscreen ,IDXGIOutput * * target)`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L96)

Forwarded to the swapchain behind (Target).

### function `redefinition::SwapChainProxy::GetDesc(DXGI_SWAP_CHAIN_DESC * desc)`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L98)

The description of the swapchain behind (Target).

### function `redefinition::SwapChainProxy::ResizeBuffers(UINT bufferCount ,UINT width ,UINT height ,DXGI_FORMAT format ,UINT flags)`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L101)

The D3D12 swapchain resized and the shared texture made again for it, after frame generation has let go
of the old one; the tearing flag it was made with is kept.

### function `redefinition::SwapChainProxy::ResizeTarget(const DXGI_MODE_DESC * target)`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L104)

Forwarded with DLSS-G off first, and logged the first 20 times with SetFullscreenState.

### function `redefinition::SwapChainProxy::GetContainingOutput(IDXGIOutput * * output)`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L106)

Forwarded to the swapchain behind (Target).

### function `redefinition::SwapChainProxy::GetFrameStatistics(DXGI_FRAME_STATISTICS * stats)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L108)

DXGI's statistics of the swapchain behind (Target), which is what reaches the monitor.

### function `redefinition::SwapChainProxy::GetLastPresentCount(UINT * count)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L110)

The present count of the swapchain behind (Target), not the game's Presents through the proxy.

### function `redefinition::SwapChainProxy::GetDesc1(DXGI_SWAP_CHAIN_DESC1 * desc)`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L113)

IDXGISwapChain1: the description of the swapchain behind (Target).

### function `redefinition::SwapChainProxy::GetFullscreenDesc(DXGI_SWAP_CHAIN_FULLSCREEN_DESC * desc)`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L115)

Forwarded to the swapchain behind (Target).

### function `redefinition::SwapChainProxy::GetHwnd(HWND * hwnd)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L117)

The window the caller made the swapchain for.

### function `redefinition::SwapChainProxy::GetCoreWindow(REFIID riid ,void * * unk)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L119)

Forwarded to the swapchain behind (Target).

### function `redefinition::SwapChainProxy::Present1(UINT syncInterval ,UINT flags ,const DXGI_PRESENT_PARAMETERS * parameters)`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L122)

As Present; parameters (dirty rectangles, scroll) are dropped, the frame being copied whole, and passed
on in measuring mode only.

### function `redefinition::SwapChainProxy::IsTemporaryMonoSupported`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L125)

Forwarded to the swapchain behind (Target).

### function `redefinition::SwapChainProxy::GetRestrictToOutput(IDXGIOutput * * output)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L127)

Forwarded to the swapchain behind (Target).

### function `redefinition::SwapChainProxy::SetBackgroundColor(const DXGI_RGBA * colour)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L129)

Forwarded to the swapchain behind (Target).

### function `redefinition::SwapChainProxy::GetBackgroundColor(DXGI_RGBA * colour)`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L131)

Forwarded to the swapchain behind (Target).

### function `redefinition::SwapChainProxy::SetRotation(DXGI_MODE_ROTATION rotation)`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L133)

Forwarded to the swapchain behind (Target).

### function `redefinition::SwapChainProxy::GetRotation(DXGI_MODE_ROTATION * rotation)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L135)

Forwarded to the swapchain behind (Target).

### function `redefinition::SwapChainProxy::SetSourceSize(UINT width ,UINT height)`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L138)

IDXGISwapChain2 -- GetFrameLatencyWaitableObject is the one KSP needs.

### function `redefinition::SwapChainProxy::GetSourceSize(UINT * width ,UINT * height)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L140)

Forwarded to the swapchain behind; E\_NOINTERFACE where it has no IDXGISwapChain2.

### function `redefinition::SwapChainProxy::SetMaximumFrameLatency(UINT maxLatency)`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L142)

Forwarded to the swapchain behind; E\_NOINTERFACE where it has no IDXGISwapChain2.

### function `redefinition::SwapChainProxy::GetMaximumFrameLatency(UINT * maxLatency)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L144)

Forwarded to the swapchain behind; E\_NOINTERFACE where it has no IDXGISwapChain2.

### function `redefinition::SwapChainProxy::GetFrameLatencyWaitableObject`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L145)

(undocumented)

### function `redefinition::SwapChainProxy::SetMatrixTransform(const DXGI_MATRIX_3X2_F * matrix)`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L147)

Forwarded to the swapchain behind; E\_NOINTERFACE where it has no IDXGISwapChain2.

### function `redefinition::SwapChainProxy::GetMatrixTransform(DXGI_MATRIX_3X2_F * matrix)`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L149)

Forwarded to the swapchain behind; E\_NOINTERFACE where it has no IDXGISwapChain2.

### function `redefinition::SwapChainProxy::GetCurrentBackBufferIndex`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L153)

IDXGISwapChain3: the index of the swapchain behind, 0 where it has no IDXGISwapChain3. Unity's
backbuffer is the one shared texture whatever it says.

### function `redefinition::SwapChainProxy::CheckColorSpaceSupport(DXGI_COLOR_SPACE_TYPE space ,UINT * support)`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L155)

Forwarded to the swapchain behind; E\_NOINTERFACE where it has no IDXGISwapChain3.

### function `redefinition::SwapChainProxy::SetColorSpace1(DXGI_COLOR_SPACE_TYPE space)`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L158)

Forwarded to the swapchain behind; E\_NOINTERFACE where it has no IDXGISwapChain3.

### function `redefinition::SwapChainProxy::ResizeBuffers1(UINT bufferCount ,UINT width ,UINT height ,DXGI_FORMAT format ,UINT flags ,const UINT * nodeMask ,IUnknown * const * presentQueue)`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L161)

ResizeBuffers, the node mask and queues dropped: only the proxy owns a D3D12 queue. Forwarded as it is
in measuring mode.

### function `redefinition::SwapChainProxy::SetHDRMetaData(DXGI_HDR_METADATA_TYPE type ,UINT size ,void * metaData)`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L167)

IDXGISwapChain4: forwarded to the swapchain behind; E\_NOINTERFACE where it has no IDXGISwapChain4.

### function `redefinition::SwapChainProxy::SwapChainProxy`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L172)

Only Create and CreateMeasuring make one, with a reference count of 1.

### function `redefinition::SwapChainProxy::~SwapChainProxy`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L175)

The GPU idle first; then low latency, the upscalers, compute and frame generation detached, and
FidelityFX's, XeSS-FG's and Streamline's swapchains and contexts torn down in the order their SDKs ask.

### field `redefinition::SwapChainProxy::ComPtr`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L178)

WRL's ComPtr, short.

### field `redefinition::SwapChainProxy::kFrameCount`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L182)

The proxy's command allocators, one per frame in flight on its queue.

### function `redefinition::SwapChainProxy::Initialise(IDXGIFactory2 * factory ,ID3D11Device * device ,HWND hwnd ,const DXGI_SWAP_CHAIN_DESC1 & desc ,const DXGI_SWAP_CHAIN_FULLSCREEN_DESC * fullscreenDesc ,IDXGIOutput * restrictToOutput)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L187)

Proxy mode set up: the D3D12 device on the D3D11 device's adapter, Streamline where it is wanted, the queue,
the presentation swapchain, the shared fence and backbuffer, and the parts that run on both devices
attached. A failure leaves the caller to make the swapchain Unity asked for.

### function `redefinition::SwapChainProxy::Target`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L194)

Whichever swapchain the forwarded methods belong to. In measuring
mode that is the one the game asked for; otherwise the proxy's on D3D12.

### function `redefinition::SwapChainProxy::ResolveTargetInterfaces`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L198)

The same object seen through the later interfaces, resolved once at
creation so the forwarders do not query per call.

### function `redefinition::SwapChainProxy::CreatePresentationSwapChain(IDXGIFactory2 * factory ,HWND hwnd ,const DXGI_SWAP_CHAIN_DESC1 & desc ,const DXGI_SWAP_CHAIN_FULLSCREEN_DESC * fullscreenDesc ,IDXGIOutput * restrictToOutput)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L205)

Creates the presentation swapchain: through Streamline where it was set
up (SetUpStreamline) -- for DLSS frame generation, or for DLSS Ray
Reconstruction with frame generation off -- through XeSS-FG where it is
wanted (xessWanted) and runs, through FidelityFX when frame generation is
wanted and AMD's runtime is there, otherwise straight from DXGI.

### function `redefinition::SwapChainProxy::SetUpStreamline(IDXGIAdapter * adapter ,bool frameGenerationWanted)`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L215)

Streamline (Streamline.h), for DLSS frame generation or Ray
Reconstruction alone: initialised for the adapter, the D3D12 device
handed to it and upgraded to its proxy -- before the queue, which is
made through that proxy. False, with Streamline shut down again,
wherever it does not run.

### function `redefinition::SwapChainProxy::CreateStreamlineSwapChain(IDXGIFactory2 * factory ,HWND hwnd ,const DXGI_SWAP_CHAIN_DESC1 & desc ,const DXGI_SWAP_CHAIN_FULLSCREEN_DESC * fullscreenDesc ,IDXGIOutput * restrictToOutput)`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L218)

The swapchain made on Streamline's queue proxy through its proxy of Unity's factory; the native swapchain
behind it kept for DXGI\_PRESENT\_TEST. Failures go into Streamline's state.

### function `redefinition::SwapChainProxy::TearDownStreamline`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L222)

Its proxies released and Streamline shut down, before the device goes.

### function `redefinition::SwapChainProxy::CreateXessSwapChain(IDXGIFactory2 * factory ,HWND hwnd ,const DXGI_SWAP_CHAIN_DESC1 & desc ,const DXGI_SWAP_CHAIN_FULLSCREEN_DESC * fullscreenDesc)`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L228)

XeSS-FG (XessFg.h, SwapChainProxyXess.cpp): XeLL's context made first, the
swapchain made through libxess\_fg.dll; false, with nothing left of it, where
it does not run or another swapchain's XeSS-FG lives. Torn down XeSS-FG
first, XeLL after.

### function `redefinition::SwapChainProxy::TearDownXess`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L230)

(undocumented)

### function `redefinition::SwapChainProxy::FollowXellLimit(double refresh)`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L235)

XeLL's frame limit as the settings and the monitor's refresh rate have it now
(xellLimitLive): xellSetSleepMode again when it differs from the one set, once
the GPU is idle. On the present path, under the context lock, before the frame's
work is recorded.

### function `redefinition::SwapChainProxy::ReleaseOwnWaitable`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L238)

The semaphore KSP's frame latency waitable object is (xessFgOwnWaitable): one
more released after each Present.

### function `redefinition::SwapChainProxy::SetUpIntelXell`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L242)

XeLL alone on an Intel GPU where no other frame generation's swapchain
presents (LowLatency.h), where xell asks for it, its mode as lowLatency says
now; returns whether that mode is on.

### function `redefinition::SwapChainProxy::QueryWindowRefreshRate`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L247)

The refresh rate of the window's monitor, asked now: for what is set once,
when the swapchain is made (XeLL's frame limit); never on the present path,
which has MonitorRefreshRate.

### function `redefinition::SwapChainProxy::PresentWithStreamlineOff(const char * reason)`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L251)

DLSS-G off, with the last frame presented again for it to take effect,
before a resize or a full screen switch.

### function `redefinition::SwapChainProxy::StreamlineFrameLimit(UINT syncInterval)`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L254)

The most frames DLSS-G may generate for a Present with this sync interval.

### function `redefinition::SwapChainProxy::NoteStreamlineFocus`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L258)

Says in the log when the game's window is not in the foreground while DLSS-G is
asked to generate (SwapChainProxyStreamline.cpp).

### function `redefinition::SwapChainProxy::TakeFrameIndex(bool takeGameFrame)`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L270)

The index of the frame about to be presented, 0 for none: the game's,
where its main thread began one and Unity's render thread received it
since the last Present (Streamline::TakeGameFrame); otherwise the
swapchain's own, begun after the last Present with Reflex's sleep under
it (BeginStreamlineFrame). While the game's frames are presented, a
Present without one -- or one that is no frame of the game's,
takeGameFrame false -- gets none: an index once given its constants
takes no others ("eErrorDuplicatedConstants", sl.common), and a new one
would run ahead of the game's next. After kPresentsWithoutGameFrame of
them in a row the swapchain begins its own frames again.

### function `redefinition::SwapChainProxy::BeginStreamlineFrame`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L271)

(undocumented)

### function `redefinition::SwapChainProxy::WaitForStreamlineInputs(UINT slot)`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L275)

Before D3D11 writes an input slot again: DLSS-G done with what it read
of it, as far as its fence says, at most kInputsWaitMs.

### function `redefinition::SwapChainProxy::ApplyPacingTuning`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L279)

Frame pacing lives on the swapchain context, not the frame generation
one, so it is configured from here.

### function `redefinition::SwapChainProxy::CreateSharedColour(UINT width ,UINT height ,DXGI_FORMAT format)`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L281)

(undocumented)

### function `redefinition::SwapChainProxy::ReleaseSharedColour`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L283)

Both sides of the shared backbuffer released, the D3D12 one first.

### function `redefinition::SwapChainProxy::CopyAndPresent(UINT syncInterval ,UINT flags)`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L286)

Present in proxy mode: frame generation's inputs taken, Unity's frame copied into the D3D12 backbuffer, and
the Present through whichever swapchain this is, paced as the settings ask.

### function `redefinition::SwapChainProxy::PresentTest(UINT syncInterval ,UINT flags)`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L292)

DXGI\_PRESENT\_TEST: the swapchain's state asked of DXGI -- occluded or
not -- with nothing presented: of the native swapchain behind
Streamline's, of FidelityFX's, which answers it from its own, or of the
plain one.

### function `redefinition::SwapChainProxy::CountPresent(uint32_t framesPresented)`

[line 297](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L297)

The running totals behind KspFgCounters after a Present of the game's
frame: one more rendered, and as many presented as the swapchain says --
DLSS-G's or XeSS-FG's own count where it gives one.

### function `redefinition::SwapChainProxy::PresentUncopied(UINT syncInterval ,UINT flags ,const char * why ,uint32_t lowLatencyFrame)`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L304)

The frame presented as it stands where it could not be copied, so the
picture never goes away: counted, and said now and then. lowLatencyFrame:
the game's frame taken for this Present (LowLatency::TakeGameFrame), whose
markers then wrap it; 0 where none was taken, and the frame stays for the
next Present.

### field `redefinition::SwapChainProxy::uncopiedPresents`

[line 306](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L306)

Presents that went out uncopied so far, for the log.

### function `redefinition::SwapChainProxy::ResetCommandList`

[line 312](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L312)

The two halves of a Present's command list, shared by CopyAndPresent and
PresentWithStreamlineOff: this allocator's list reset once its last frame
is done, and -- after whatever else is recorded into it -- the shared
colour copied into the backbuffer, the list closed and executed. The list
is closed on every way out of the second.

### function `redefinition::SwapChainProxy::CopySharedColourAndExecute`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L314)

The second half: Unity's texture copied into the current backbuffer, the list closed and executed.

### function `redefinition::SwapChainProxy::HasSharedColour`

[line 316](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L316)

Whether Unity's backbuffer exists, said once while it does not.

### function `redefinition::SwapChainProxy::WaitForUnityWork`

[line 320](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L320)

Also shared by the two: the queue waits for what Unity has submitted to
D3D11 so far; and a frame's end on the queue, its fence signalled for
this allocator and whatever waits for the frame, which it returns.

### function `redefinition::SwapChainProxy::SignalFrameDone`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L322)

The frame's end on the queue: the frame fence signalled for this allocator, the next allocator taken.

### function `redefinition::SwapChainProxy::WaitForFrame(UINT64 value)`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L324)

Blocks until the frame fence has reached value, timed as a wait for a frame in flight (WaitStats.h).

### function `redefinition::SwapChainProxy::NoteDeviceRemoved`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L325)

(undocumented)

### function `redefinition::SwapChainProxy::LimitToHalfRefresh(UINT syncInterval)`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L329)

fgHalfRefreshLimit (Config.h): the wait after a Present, and the
refresh rate of the monitor the window is on.

### function `redefinition::SwapChainProxy::ReleaseLimitTimer`

[line 330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L330)

(undocumented)

### function `redefinition::SwapChainProxy::MonitorRefreshRate`

[line 331](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L331)

(undocumented)

### function `redefinition::SwapChainProxy::PauseRefreshMonitor`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L332)

(undocumented)

### function `redefinition::SwapChainProxy::StopRefreshMonitor`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L333)

(undocumented)

### function `redefinition::SwapChainProxy::RecordFrameTime`

[line 336](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L336)

Frame times, recorded for the log's report.

### function `redefinition::SwapChainProxy::ReportFrameTimes`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L339)

The frame times since the last report into the log -- mean, percentiles, presented per rendered, what
DXGI says reached the monitor -- and the render thread's waits per frame; the times start again after.

### field `redefinition::SwapChainProxy::measureOnly`

[line 342](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L342)

Measuring mode, and the swapchain the game asked for, which it then wraps and forwards to.

### field `redefinition::SwapChainProxy::realSwapChain`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L343)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::target2`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L346)

The swapchain behind seen as IDXGISwapChain2, 3 and 4, null where it lacks one (ResolveTargetInterfaces).

### field `redefinition::SwapChainProxy::target3`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L347)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::target4`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L348)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::loggedTargets`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L350)

The interfaces last logged, as bits; -1 before the first.

### field `redefinition::SwapChainProxy::frameTimesMs`

[line 352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L352)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::lastPresentCount`

[line 353](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L353)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::lastTicks`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L354)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::ticksPerSecond`

[line 355](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L355)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::lastReportTicks`

[line 356](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L356)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::refCount`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L358)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::window`

[line 360](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L360)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::description`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L361)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::d3d11Device`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L364)

What Unity sees and renders into.

### field `redefinition::SwapChainProxy::d3d11Context`

[line 365](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L365)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::sharedColour`

[line 366](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L366)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::sharedFence11`

[line 367](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L367)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::d3d12Device`

[line 370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L370)

What actually reaches the screen.

### field `redefinition::SwapChainProxy::queue`

[line 371](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L371)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::swapChain`

[line 372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L372)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::fgSwapChainContext`

[line 376](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L376)

Non-null when the swapchain came from FidelityFX and therefore has to
be given back to it rather than simply released.

### field `redefinition::SwapChainProxy::streamlineDevice`

[line 383](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L383)

DLSS frame generation: Streamline's proxies of the device and of the
queue made through it -- the swapchain above is its proxy too -- and
the frame indices its tokens are asked for with (TakeFrameIndex). The
queue above is the native one behind the queue proxy, which everything
else uses.

### field `redefinition::SwapChainProxy::streamlineQueue`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L384)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::streamlineNativeSwapChain`

[line 385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L385)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::streamlineSwapChain`

[line 386](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L386)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::streamlineGenerates`

[line 388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L388)

Whether it generates frames, not only presents for Ray Reconstruction.

### field `redefinition::SwapChainProxy::nextFrameIndex`

[line 389](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L389)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::presentedFrameIndex`

[line 390](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L390)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::presentingGameFrames`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L391)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::freshGameFrame`

[line 392](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L392)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::presentsWithoutGameFrame`

[line 393](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L393)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::kPresentsWithoutGameFrame`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L394)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::loggedPresentWithoutGameFrame`

[line 395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L395)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::loggedLateGameFrame`

[line 396](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L396)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::streamlineIdlePresents`

[line 397](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L397)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::streamlineFocused`

[line 400](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L400)

Whether the game's window was in the foreground at the last Present DLSS-G generated
for: 1 yes, 0 no, -1 not looked at yet. For the log line that says when it is not.

### field `redefinition::SwapChainProxy::xessContext`

[line 408](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L408)

XeSS-FG: its context, the XeLL context it needs -- or the one an Intel GPU's
low latency runs on without it -- whether the swapchain is its, and whether
it was asked for at creation (Config.h, frameGenerationTechnique).
The generated frames per rendered its swapchain was made for, the most it
can be set to (xessFgFrames), and the presented frames a second XeLL's frame
limit holds it to, 0 for none (fgHalfRefreshLimit).

### field `redefinition::SwapChainProxy::xellContext`

[line 409](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L409)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::xessSwapChain`

[line 410](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L410)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::xessWanted`

[line 411](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L411)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::intelAdapter`

[line 412](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L412)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::xessFramesMost`

[line 413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L413)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::xellLimitFps`

[line 414](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L414)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::xellIntervalUs`

[line 417](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L417)

XeLL's frame limit as set, in microseconds a frame, 0 for none, and the
refresh rate it was made from (FollowXellLimit).

### field `redefinition::SwapChainProxy::xellLimitRefresh`

[line 418](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L418)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::xellBoost`

[line 419](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L419)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::ownWaitable`

[line 422](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L422)

The proxy's frame latency waitable object, a semaphore, where KSP is not given
XeSS-FG's swapchain's (xessFgOwnWaitable); null otherwise.

### field `redefinition::SwapChainProxy::loggedXessSyncClamp`

[line 423](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L423)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::loggedXessNoFrame`

[line 424](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L424)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::inputsFence`

[line 428](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L428)

DLSS-G's fence and value for its work on each input slot, from the
Present that last read the slot, and the event its wait uses.

### field `redefinition::SwapChainProxy::inputsFenceValue`

[line 429](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L429)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::inputsEvent`

[line 430](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L430)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::loggedInputsWait`

[line 431](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L431)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::inputsStatusOk`

[line 435](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L435)

Whether DLSS-G's status was fine at the Present that stored each slot's
fence; and a wait ran out: fences from Presents whose status failed are
not waited for again until it is fine.

### field `redefinition::SwapChainProxy::inputsWaitRanOut`

[line 436](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L436)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::sharedColour12`

[line 442](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L442)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::sharedFence12`

[line 443](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L443)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::frameFence`

[line 444](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L444)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::frameEvent`

[line 445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L445)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::kFrameCount(#2)`

[line 447](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L447)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::commandList`

[line 448](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L448)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::kFrameCount(#3)`

[line 449](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L449)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::sharedFenceValue`

[line 451](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L451)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::frameFenceValue`

[line 452](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L452)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::afterPresentFence`

[line 456](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L456)

The shared fence value signalled after the Present that last read
each input slot. D3D11 waits for it before writing that slot again.

### field `redefinition::SwapChainProxy::lastStats`

[line 459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L459)

DXGI's own account of what reached the monitor, for the report.

### field `redefinition::SwapChainProxy::countedPresents`

[line 463](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L463)

FSR's present count at the last Present, for the running totals
behind KspFgCounters.

### field `redefinition::SwapChainProxy::haveCountedPresents`

[line 464](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L464)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::loggedDeviceRemoved`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L466)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::loggedNoSharedColour`

[line 467](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L467)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::removedReason`

[line 468](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L468)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::allocatorIndex`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L474)

Which of the proxy's command allocators is in use. Not the back buffer
index: with frame generation the swapchain presents generated frames, so
its index advances between the game's presents and is stale by the next
one.

### field `redefinition::SwapChainProxy::presentCount`

[line 476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L476)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::lastSyncInterval`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L480)

The sync interval actually used for the last Present, for the report:
the game's own, or 1 while frame generation paces by VSync.

### field `redefinition::SwapChainProxy::loggedVSyncPacing`

[line 481](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L481)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::loggedStreamlineSyncClamp`

[line 482](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L482)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::fullscreenLogs`

[line 485](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L485)

SetFullscreenState and ResizeTarget calls logged so far.

### field `redefinition::SwapChainProxy::limitDue`

[line 491](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L491)

The frame limit's state: when the next frame is due, the timer it
waits on and what kind it is, whether it raised the system timer
resolution, how many Presents went by without a generated frame, and
the refresh rate, which a thread of its own keeps asking for.

### field `redefinition::SwapChainProxy::limitTimer`

[line 492](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L492)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::limitTimerTried`

[line 493](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L493)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::limitTimerHighResolution`

[line 494](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L494)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::limitTimePeriod`

[line 495](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L495)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::limitIdlePresents`

[line 496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L496)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::loggedLimit`

[line 497](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L497)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::refreshThread`

[line 498](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L498)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::refreshMutex`

[line 499](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L499)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::refreshWake`

[line 500](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L500)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::refreshStop`

[line 501](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L501)

(with the comment of the run above)

### field `redefinition::SwapChainProxy::refreshNow`

[line 502](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L502)

(with the comment of the run above)

### function `redefinition::FrameCounters(uint32_t & rendered ,uint32_t & presented)`

[line 511](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L511)

Running totals for the mod's window (KspFgCounters): frames the game
presented through the proxy, and frames the swapchain presented -- FSR's
own count, generated frames included. Both wrap at 2^32; a reader
differences two readings. False while no frame has been counted.

### function `redefinition::DeviceRemovedReason`

[line 514](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L514)

Why the proxy's D3D12 device was removed, or S\_OK while it was not.

### function `redefinition::FrameGenerationSwapChainPresent`

[line 518](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L518)

Whether a swapchain made through FidelityFX, Streamline or XeSS-FG exists: without
one nothing generates, whatever the ini allows.

### function `redefinition::FrameGenerationTechnique`

[line 522](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L522)

Which frame generation the swapchains present with: 3 XeSS, 2 DLSS, 1 FSR, 0
none.

### function `redefinition::FrameGenerationTechniqueWanted`

[line 529](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L529)

Which frame generation the last swapchain made was made for, as
frameGenerationTechnique and the GPU decided it then: kFgTechniqueXess where
XeSS-FG was wanted -- asked for, or auto on an Intel GPU -- kFgTechniqueDlss
where DLSS-G was, kFgTechniqueFsr where FSR's alone was, -1 with frame
generation off, -2 before the first swapchain.

### function `redefinition::PresentingWindow`

[line 532](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChainProxy.h#L532)

The window the last swapchain made through the proxy presents to, or null.

