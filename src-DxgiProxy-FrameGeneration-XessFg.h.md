# src/DxgiProxy/FrameGeneration/XessFg.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h)

## struct `redefinition::xefg::Version`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L58)

The DLL's version, as xefgSwapChainGetVersion reports it.

### field `redefinition::xefg::Version::major`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L61)

Major, minor and patch number, then padding.

### field `redefinition::xefg::Version::minor`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L62)

(with the comment of the run above)

### field `redefinition::xefg::Version::patch`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L63)

(with the comment of the run above)

### field `redefinition::xefg::Version::reserved`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L64)

(with the comment of the run above)

## struct `redefinition::xefg::Point`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L68)

A position or size in pixels, for a tagged resource's region.

### field `redefinition::xefg::Point::x`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L71)

Horizontal first, then vertical.

### field `redefinition::xefg::Point::y`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L72)

(with the comment of the run above)

## struct `redefinition::xefg::FrameConstants`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L76)

A frame's camera, jitter, motion vector scale and reset, tagged with its present ID.

### field `redefinition::xefg::FrameConstants::viewMatrix`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L78)

"float4x4, row-major convention"

### field `redefinition::xefg::FrameConstants::projectionMatrix`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L79)

(with the comment of the run above)

### field `redefinition::xefg::FrameConstants::jitterOffsetX`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L80)

"in the range [-0.5, 0.5]"

### field `redefinition::xefg::FrameConstants::jitterOffsetY`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L81)

(with the comment of the run above)

### field `redefinition::xefg::FrameConstants::motionVectorScaleX`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L82)

(with the comment of the run above)

### field `redefinition::xefg::FrameConstants::motionVectorScaleY`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L83)

(with the comment of the run above)

### field `redefinition::xefg::FrameConstants::resetHistory`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L84)

(with the comment of the run above)

### field `redefinition::xefg::FrameConstants::frameRenderTime`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L85)

milliseconds

## struct `redefinition::xefg::D3d12InitParams`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L89)

What its swapchain is initialised with, and what xefgSwapChainD3D12GetInitializationParameters reads back.

### field `redefinition::xefg::D3d12InitParams::pApplicationSwapChain`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L93)

The SDK's fields in its order; the proxy sets the flags, the frames and the UI mode, null heaps let
the DLL allocate its own.

### field `redefinition::xefg::D3d12InitParams::initFlags`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L94)

(with the comment of the run above)

### field `redefinition::xefg::D3d12InitParams::maxInterpolatedFrames`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L95)

(with the comment of the run above)

### field `redefinition::xefg::D3d12InitParams::creationNodeMask`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L96)

(with the comment of the run above)

### field `redefinition::xefg::D3d12InitParams::visibleNodeMask`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L97)

(with the comment of the run above)

### field `redefinition::xefg::D3d12InitParams::pTempBufferHeap`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L98)

(with the comment of the run above)

### field `redefinition::xefg::D3d12InitParams::bufferHeapOffset`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L99)

(with the comment of the run above)

### field `redefinition::xefg::D3d12InitParams::pTempTextureHeap`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L100)

(with the comment of the run above)

### field `redefinition::xefg::D3d12InitParams::textureHeapOffset`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L101)

(with the comment of the run above)

### field `redefinition::xefg::D3d12InitParams::pPipelineLibrary`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L102)

(with the comment of the run above)

### field `redefinition::xefg::D3d12InitParams::uiMode`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L103)

(with the comment of the run above)

## struct `redefinition::xefg::D3d12ResourceData`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L108)

One input tagged for a present ID: which (kResource...), how long it stays valid, its region, the
texture and the state it is in.

### field `redefinition::xefg::D3d12ResourceData::type`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L111)

In the SDK's order.

### field `redefinition::xefg::D3d12ResourceData::validity`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L112)

(with the comment of the run above)

### field `redefinition::xefg::D3d12ResourceData::resourceBase`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L113)

(with the comment of the run above)

### field `redefinition::xefg::D3d12ResourceData::resourceSize`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L114)

(with the comment of the run above)

### field `redefinition::xefg::D3d12ResourceData::pResource`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L115)

(with the comment of the run above)

### field `redefinition::xefg::D3d12ResourceData::incomingState`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L116)

(with the comment of the run above)

## struct `redefinition::xefg::PresentStatus`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L120)

What the last Present did, read by FrameGeneration::ReadXessStateLocked.

### field `redefinition::xefg::PresentStatus::framesPresented`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L123)

The frames it queued, its interpolation's result, and whether frame generation is still on.

### field `redefinition::xefg::PresentStatus::frameGenResult`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L124)

(with the comment of the run above)

### field `redefinition::xefg::PresentStatus::isFrameGenEnabled`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L125)

(with the comment of the run above)

## struct `redefinition::xefg::Properties`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L129)

A context's needs and limits; the proxy reads only maxSupportedInterpolations.

### field `redefinition::xefg::Properties::requiredDescriptorCount`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L132)

The descriptors and heap sizes it would take from the caller, and the most generated frames.

### field `redefinition::xefg::Properties::tempBufferHeapSize`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L133)

(with the comment of the run above)

### field `redefinition::xefg::Properties::tempTextureHeapSize`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L134)

(with the comment of the run above)

### field `redefinition::xefg::Properties::constantBufferSize`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L135)

(with the comment of the run above)

### field `redefinition::xefg::Properties::maxSupportedInterpolations`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L136)

(with the comment of the run above)

## class `redefinition::XessFg`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L161)

Intel's XeSS frame generation (XeSS-FG) and Xe Low Latency (XeLL), from the
player's libxess\_fg.dll and libxell.dll next to KSP\_x64.exe or in
xessFgDirectory (Config.h), loaded when a swapchain is made.

XeSS-FG brings a swapchain of its own -- "XeSS-FG provides a proxy swap chain
to simplify integration" -- which the proxy presents through as it does
through FidelityFX's or Streamline's (SwapChainProxyXess.cpp). Its inputs are
the ones FSR and DLSS-G get (FrameGenerationXess.cpp). The guide says "XeSS-FG requires a
working XeLL integration on all GPUs" and, for XeLL, "the same frame ID value for XeLL
markers and the XeSS-FG present ID" (xess\_fg\_developer\_guide\_english.md, Connect with
XeLL). LowLatency.h runs XeLL at the marker points Reflex has.

This holds the two DLLs' functions only; the contexts belong to the swapchain
proxy that made them, which destroys XeSS-FG's before XeLL's: "XeLL context
must be destroyed after XeSS-FG context".

### function `redefinition::XessFg::Get`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L165)

The one instance, made on first use and never destroyed.

### function `redefinition::XessFg::LoadXell`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L170)

libxell.dll, then libxess\_fg.dll, which then finds it loaded. False, with
the reason in Why(), where one is missing or lacks a function; tried again
at the next swapchain.

### function `redefinition::XessFg::LoadFrameGeneration`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L172)

libxess\_fg.dll, after LoadXell; refused below 1.2.2 unless xessFgAllowOld is set.

### function `redefinition::XessFg::Why`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L174)

Why it does not run, or "runs" once a swapchain was made.

### function `redefinition::XessFg::Note(const std string & text)`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L176)

The reason it does not run, into Why() and the log.

### function `redefinition::XessFg::Versions`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L179)

"XeSS-FG 1.3.0, XeLL 1.3.0", what the DLLs report; empty before.

### function `redefinition::XessFg::CreateXell(ID3D12Device * device)`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L182)

---- XeLL (xell.h) ----

### function `redefinition::XessFg::DestroyXell(xell_context_handle_t context)`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L184)

Destroys a context CreateXell made; nothing for null.

### function `redefinition::XessFg::XellSetSleepMode(xell_context_handle_t context ,bool lowLatency ,uint32_t minimumIntervalUs ,bool boost)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L187)

Its mode: latency reduction, the frame limit as the shortest frame in
microseconds (0 none) and the boost.

### function `redefinition::XessFg::XellSleep(xell_context_handle_t context ,uint32_t frameId)`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L189)

xellSleep for the frame: waits as XeLL asks; XELL\_RESULT\_ERROR\_UNINITIALIZED without a context.

### function `redefinition::XessFg::XellMarker(xell_context_handle_t context ,uint32_t frameId ,xell_latency_marker_type_t marker)`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L191)

xellAddMarkerData: one latency marker for the frame; XELL\_RESULT\_ERROR\_UNINITIALIZED without a context.

### field `redefinition::XessFg::SwapChainOptions::invertedDepth`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L201)

In the order of the comment above.

### field `redefinition::XessFg::SwapChainOptions::frames`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L202)

(with the comment of the run above)

### field `redefinition::XessFg::SwapChainOptions::uiMode`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L203)

(with the comment of the run above)

### field `redefinition::XessFg::SwapChainOptions::intelGpu`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L204)

(with the comment of the run above)

### function `redefinition::XessFg::CreateSwapChain(ID3D12Device * device ,ID3D12CommandQueue * queue ,IDXGIFactory2 * factory ,HWND window ,const DXGI_SWAP_CHAIN_DESC1 & desc ,const DXGI_SWAP_CHAIN_FULLSCREEN_DESC * fullscreen ,xell_context_handle_t xell ,const SwapChainOptions & options ,xefg Handle & context ,Microsoft WRL ComPtr IDXGISwapChain3 & swapChain ,uint32_t & framesMost)`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L212)

The context checked on the device and connected to XeLL, the swapchain made
for the window on the queue: "Initialization from a swap chain description
... Creates new swap chain for the provided window" (Initialization). On
failure nothing is left, and the log says why. framesMost: the generated
frames per rendered it was made for, the most it can be set to later.

### function `redefinition::XessFg::Destroy(xefg Handle context)`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L217)

After every reference to its swapchain is released.

### function `redefinition::XessFg::SetEnabled(xefg Handle context ,bool enabled)`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L220)

Frame generation on or off on the context (xefgSwapChainSetEnabled).

### function `redefinition::XessFg::SetPresentId(xefg Handle context ,uint32_t presentId)`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L222)

The ID the next Present carries, the one its inputs and XeLL's markers are tagged with.

### function `redefinition::XessFg::TagResource(xefg Handle context ,uint32_t presentId ,const xefg D3d12ResourceData & data)`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L224)

One input for the present ID, valid until the next Present, so without a command list.

### function `redefinition::XessFg::TagConstants(xefg Handle context ,uint32_t presentId ,const xefg FrameConstants & constants)`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L226)

The frame's constants for the present ID.

### function `redefinition::XessFg::LastPresentStatus(xefg Handle context ,xefg PresentStatus & status)`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L228)

What the last Present did; status is cleared first.

### function `redefinition::XessFg::SetUiComposition(xefg Handle context ,bool enabled)`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L231)

The UI composed by XeSS-FG or interpolated with the frame; XEFG\_SWAPCHAIN\_RESULT\_ERROR\_NOT\_IMPLEMENTED
where the DLL lacks the function.

### function `redefinition::XessFg::DebugFeature(xefg Handle context ,int32_t feature ,bool enabled)`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L233)

XEFG\_SWAPCHAIN\_RESULT\_ERROR\_NOT\_IMPLEMENTED where the DLL lacks the function.

### function `redefinition::XessFg::SetFrames(xefg Handle context ,uint32_t frames)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L236)

The generated frames per rendered, at most the framesMost the swapchain was made for;
XEFG\_SWAPCHAIN\_RESULT\_ERROR\_NOT\_IMPLEMENTED where the DLL lacks the function.

### function `redefinition::XessFg::SetSceneChangeThreshold(xefg Handle context ,float threshold)`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L239)

How different two frames must be to count as a scene change;
XEFG\_SWAPCHAIN\_RESULT\_ERROR\_NOT\_IMPLEMENTED where the DLL lacks the function.

### function `redefinition::XessFg::XessFg`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L243)

Only Get makes it.

### function `redefinition::XessFg::NoteLocked(const std string & text)`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L246)

Note with the mutex already held.

### field `redefinition::XessFg::mutex`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L250)

The mutex for loading (the per-frame calls do not take it), the reason Why() gives, the versions and the
two modules once loaded.

### field `redefinition::XessFg::why`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L251)

(with the comment of the run above)

### field `redefinition::XessFg::versions`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L252)

(with the comment of the run above)

### field `redefinition::XessFg::xellModule`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L253)

(with the comment of the run above)

### field `redefinition::XessFg::fgModule`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L254)

(with the comment of the run above)

### function `redefinition::XessFg::xell_result_t(* xellCreate)`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L257)

libxell.dll's functions, resolved by LoadXell; xellSetLoggingCallback may stay null.

### function `redefinition::XessFg::xell_result_t(* xellDestroy)`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L258)

(documented at its other declaration)

### function `redefinition::XessFg::xell_result_t(* xellSetSleepMode)`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L259)

(documented at its other declaration)

### function `redefinition::XessFg::xell_result_t(* xellSleep)`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L260)

(documented at its other declaration)

### function `redefinition::XessFg::xell_result_t(* xellAddMarkerData)`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L261)

(documented at its other declaration)

### function `redefinition::XessFg::xell_result_t(* xellGetVersion)`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L262)

(documented at its other declaration)

### function `redefinition::XessFg::xell_result_t(* xellSetLoggingCallback)`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L263)

(documented at its other declaration)

### type `redefinition::XessFg::LogCallback`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L266)

The callback libxess\_fg.dll hands its messages to: text, level, user data.

### function `redefinition::XessFg::xefg::Result(* fgGetVersion)`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L269)

libxess\_fg.dll's functions, resolved by LoadFrameGeneration; the logging callback, the initialisation
parameters and those from fgSetUiCompositionState on are optional and may stay null.

### function `redefinition::XessFg::xefg::Result(* fgCreateContext)`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L270)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgSetLoggingCallback)`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L271)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgSetLatencyReduction)`

[line 272](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L272)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgInitFromSwapChainDesc)`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L273)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgGetSwapChainPtr)`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L276)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgGetInitializationParameters)`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L277)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgDestroy)`

[line 278](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L278)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgSetEnabled)`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L279)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgSetPresentId)`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L280)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgTagFrameResource)`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L281)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgTagFrameConstants)`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L283)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgGetLastPresentStatus)`

[line 284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L284)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgSetUiCompositionState)`

[line 285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L285)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgEnableDebugFeature)`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L286)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgGetProperties)`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L287)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgSetNumInterpolatedFrames)`

[line 288](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L288)

(documented at its other declaration)

### function `redefinition::XessFg::xefg::Result(* fgSetSceneChangeThreshold)`

[line 289](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L289)

(documented at its other declaration)

## struct `redefinition::XessFg::SwapChainOptions`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L198)

What the swapchain is made with: the depth's direction, the generated frames
asked for (xessFgFrames), the UI mode (xessFgUiMode), and whether the GPU is
Intel's, where more than one may be generated.

### variable `redefinition::xefg::Context`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L25)

The DLL's context, opaque: only pointers to it are handed back and forth.

### type `redefinition::xefg::Handle`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L26)

xefg\_swapchain\_handle\_t

### type `redefinition::xefg::Result`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L27)

xefg\_swapchain\_result\_t: "Warnings: positive values - not a failure"

### variable `redefinition::xefg::kSuccess`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L31)

The results the proxy tells apart: XEFG\_SWAPCHAIN\_RESULT\_SUCCESS, \_ERROR\_POINTER\_STILL\_IN\_USE and
\_ERROR\_MISMATCH\_INPUT\_RESOURCES.

### variable `redefinition::xefg::kErrorPointerStillInUse`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L32)

(with the comment of the run above)

### variable `redefinition::xefg::kErrorMismatchInputResources`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L33)

(with the comment of the run above)

### variable `redefinition::xefg::kInitInvertedDepth`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L36)

XEFG\_SWAPCHAIN\_INIT\_FLAG\_INVERTED\_DEPTH, set from fgDepthInverted when the swapchain is made.

### variable `redefinition::xefg::kResourceHudLessColour`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L38)

XEFG\_SWAPCHAIN\_RES\_HUDLESS\_COLOR

### variable `redefinition::xefg::kResourceDepth`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L39)

XEFG\_SWAPCHAIN\_RES\_DEPTH

### variable `redefinition::xefg::kResourceMotionVectors`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L40)

XEFG\_SWAPCHAIN\_RES\_MOTION\_VECTOR

### variable `redefinition::xefg::kValidUntilNextPresent`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L42)

XEFG\_SWAPCHAIN\_RV\_UNTIL\_NEXT\_PRESENT

### variable `redefinition::xefg::kUiModeAuto`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L44)

XEFG\_SWAPCHAIN\_UI\_MODE\_AUTO

### variable `redefinition::xefg::kUiCompositionDisabled`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L45)

XEFG\_SWAPCHAIN\_UI\_COMPOSITION\_STATE\_DISABLED

### variable `redefinition::xefg::kUiCompositionEnabled`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L46)

XEFG\_SWAPCHAIN\_UI\_COMPOSITION\_STATE\_ENABLED

### variable `redefinition::xefg::kLogDebug`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L48)

XEFG\_SWAPCHAIN\_LOGGING\_LEVEL\_DEBUG

### variable `redefinition::xefg::kLogWarning`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L49)

XEFG\_SWAPCHAIN\_LOGGING\_LEVEL\_WARNING

### variable `redefinition::xefg::kDebugShowOnlyInterpolation`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L51)

XEFG\_SWAPCHAIN\_DEBUG\_FEATURE\_SHOW\_ONLY\_INTERPOLATION

### variable `redefinition::xefg::kDebugTagInterpolatedFrames`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L52)

XEFG\_SWAPCHAIN\_DEBUG\_FEATURE\_TAG\_INTERPOLATED\_FRAMES

### variable `redefinition::xefg::kDebugPresentFailedInterpolation`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L53)

XEFG\_SWAPCHAIN\_DEBUG\_FEATURE\_PRESENT\_FAILED\_INTERPOLATION

### variable `redefinition::xefg::kErrorNotImplemented`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/XessFg.h#L55)

XEFG\_SWAPCHAIN\_RESULT\_ERROR\_NOT\_IMPLEMENTED

