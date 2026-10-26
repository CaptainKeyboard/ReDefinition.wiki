# src/Bridges/FrameGenerationBridge.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs)

### class `ReDefinition.Bridges.FrameGenerationBridge`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L19)

The managed half of frame generation.

The native side lives in the dxgi.dll proxy next to KSP\_x64.exe, which is
already loaded in this process, so it is reachable through a plain
DllImport. Where the proxy is not installed the entry points do not exist,
the first call throws, and everything here goes quiet for the rest of the
session; the upscaler works without the proxy.

Frame generation gets the engine's own per-pixel motion vectors and depth.

### constant `ReDefinition.Bridges.FrameGenerationBridge.Proxy`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L22)

The proxy's file name, as the DllImports below resolve it in this process.

### struct `ReDefinition.Bridges.FrameGenerationBridge.FramePacket`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L33)

Everything about one frame besides the textures. Field order and
types match FramePacket in FrameGeneration.h; size and magic are
checked on both sides so a mismatch is a log line, not a silent
misread.

It is sent through the render thread (IssuePluginEventAndData) and
not by a call from the main thread: with multithreaded rendering the
main thread runs ahead, and a value set here and read at Present time
could belong to the frame after the one being presented.

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.Size`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L37)

The packet's size in bytes and PacketMagic, set by SubmitFrame and checked by the proxy.

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.Magic`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.FrameIndex`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L40)

Unity's frame count of the frame the packet describes.

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.RenderWidth`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L42)

The size depth and motion vectors are rendered at.

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.RenderHeight`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.Reset`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L45)

1 where the history must not be used: the upscaler's reset or a camera cut.

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.JitterX`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L47)

The frame's subpixel jitter, as the upscaler's dispatch has it.

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.JitterY`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.MotionVectorScaleX`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L50)

What turns the motion vectors into pixels: minus the render size.

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.MotionVectorScaleY`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.NearPlane`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L53)

The camera's clip planes and vertical field of view.

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.FarPlane`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.VerticalFovRadians`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.FrameTimeDeltaMs`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L57)

The time since the last frame, in milliseconds.

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.PositionX, PositionY, PositionZ`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L59)

The camera's position, without the render interpolation's shift, and its up, right and forward.

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.UpX, UpY, UpZ`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.RightX, RightY, RightZ`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L61)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.ForwardX, ForwardY, ForwardZ`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.ViewToClip`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L66)

For DLSS frame generation (StreamlineCamera): row-major, without
jitter, view space down +z, Direct3D clip space.

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.ClipToView`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.ClipToPrevClip`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.PrevClipToClip`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L69)

(with the comment of the run above)

### method `ReDefinition.Bridges.FrameGenerationBridge.FramePacket.CopyFrom(FramePacket)`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L72)

Into the ring's boxed copy, so a frame's packet is marshalled without a new box.

### constant `ReDefinition.Bridges.FrameGenerationBridge.PacketMagic`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L79)

The proxy's kFramePacketMagic; the render event the proxy reads the packet in; the ring of its slots.

### constant `ReDefinition.Bridges.FrameGenerationBridge.PacketEvent`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L80)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.packetRing`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L81)

(with the comment of the run above)

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgRegisterInputs3(IntPtr,IntPtr,IntPtr)`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L84)

The three input textures (RegisterInputs); renamed with every change of its arguments.

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgSetEnabled(int)`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L88)

Whether the mod wants frames generated now (SetEnabled).

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgPacketSize`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L92)

The native FramePacket's size in bytes, checked against this one's.

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgGetRenderEventFunc`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L96)

The proxy's render event callback, for IssuePluginEventAndData.

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgStatus(StringBuilder,int)`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L100)

What the native side sees, as text into the buffer (Describe).

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgConfigured`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L104)

1 where the proxy's ini has frame generation switched on (Available).

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgCanGenerate`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L108)

1 where a swapchain that generates exists (CanGenerate).

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgContextFailing`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L112)

How the last attempt to make the context went: 0 fine, 1 retrying, 2 the failure stands.

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgRetryContext`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L116)

Another try at a context the proxy could not make (RetryContext).

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgRequestCheck`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L120)

The HUD-less and motion vector check at once (RequestCheck).

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgCounters(uint,uint)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L124)

The running totals of rendered and presented frames; 0 while none was counted.

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgTechnique(int)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L128)

The technique that presents (3 XeSS, 2 DLSS, 1 FSR, 0 none) and its frames per rendered frame.

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgSetMultiplier(int,int)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L132)

The multiplier the settings row chose, and whether DLSS-G's dynamic mode is asked for.

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgLimits(int,int)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L136)

The technique that runs, the most frames per rendered frame it allows, and its dynamic support.

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgDynamic`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L140)

1 while DLSS-G generates in its dynamic mode.

### method `ReDefinition.Bridges.FrameGenerationBridge.KspFgDlssVsync`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L144)

0 where DLSS-G's build said it cannot present with V-Sync, 1 otherwise.

### method `ReDefinition.Bridges.FrameGenerationBridge.KspXellEveryRefresh`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L148)

1 where Intel's XeLL holds the proxy to one present per refresh at most.

### method `ReDefinition.Bridges.FrameGenerationBridge.KspNvidiaGpu(uint,uint)`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L152)

NVAPI's architecture and implementation of the adapter's NVIDIA GPU; 0 where there is none known.

### method `ReDefinition.Bridges.FrameGenerationBridge.KspNvidiaDirectories(StringBuilder,StringBuilder,int)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L156)

The ini's dlssDirectory and streamlineDirectory, UTF-16, cut to size characters.

### method `ReDefinition.Bridges.FrameGenerationBridge.KspPerfRegisterMainThread`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L160)

Tells the proxy's load monitor which thread is the main thread; called from it.

### method `ReDefinition.Bridges.FrameGenerationBridge.KspPerfLoad(float,float,float,float)`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L164)

The last second's load in percent: 1 with figures, 0 before one, -1 switched off in the ini.

### field `ReDefinition.Bridges.FrameGenerationBridge.unavailable`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L171)

Set once, on the first failure of any kind, or when the proxy says
frame generation is switched off in its ini, so a missing native DLL does
not throw every frame.

### field `ReDefinition.Bridges.FrameGenerationBridge.unavailableReason`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L172)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.renderEvent`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L173)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.renderEventResolved`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L174)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.probed`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L182)

Asked once, on first use, rather than learnt from the first call that
fails: a settings dialog has to know whether to offer the switch
before anything has been called. And the proxy is asked whether frame
generation is on in its ini -- with frameGeneration=0 it exports
everything and generates nothing, and a switch offered then would do
nothing.

### property `ReDefinition.Bridges.FrameGenerationBridge.Available`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L186)

Whether frame generation can be offered at all: the proxy is there and its ini allows it. False for
the rest of the session after the first failure.

### property `ReDefinition.Bridges.FrameGenerationBridge.CanGenerate`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L211)

Whether a swapchain proxy presents through a swapchain that generates,
Streamline's or FidelityFX's. The ini allowing it (Available) is not
enough: without NVIDIA's or AMD's runtime, with measureOnly=1, or after a
failed setup nothing generates. A proxy without the export is one older than the
mod, and frame generation goes off with that reason.

### method `ReDefinition.Bridges.FrameGenerationBridge.TechniqueName`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L225)

Which frame generation the proxy's swapchain presents with, for the
settings row: DLSS where NVIDIA's Streamline runs, XeSS where Intel's
XeSS-FG does, each with the frames shown per rendered frame while it
generates, FSR 3 otherwise; null while none does. A proxy without the
export is older than the mod.

### method `ReDefinition.Bridges.FrameGenerationBridge.Dynamic`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L234)

Whether DLSS-G generates in its dynamic mode now. A proxy without the export is older
than the mod: no.

### field `ReDefinition.Bridges.FrameGenerationBridge.DynamicCall`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L241)

Dynamic's call, made once.

### method `ReDefinition.Bridges.FrameGenerationBridge.SetMultiplier(string)`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L247)

The multiplier the settings row chose, live: Off is the switch's, so this takes
2x to 6x or Dynamic (FrameGenerationChoice) and nothing for Off. A proxy without
the export is older than the mod and keeps asking for as many frames as the GPU
allows.

### method `ReDefinition.Bridges.FrameGenerationBridge.Limits`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L257)

What the technique that runs allows (KspFgLimits). Technique 0 and most 0 until the
proxy has a swapchain that says.

### method `ReDefinition.Bridges.FrameGenerationBridge.TechniqueLabel(int,int,bool)`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L275)

KspFgTechnique's answer as the row shows it: 1 FSR, 2 DLSS, 3 XeSS, with
the multiplier while DLSS or XeSS generates; null for none or an answer
this build does not know.
DLSS-G in its dynamic mode, where Streamline chooses the frames: "DLSS dynamic".

### method `ReDefinition.Bridges.FrameGenerationBridge.NvidiaGpu(uint,uint)`

[line 289](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L289)

The NVIDIA GPU of the adapter KSP renders on (KspNvidiaGpu): NVAPI's
architecture and implementation, what NVIDIA's DLLs are offered for
download by (NvidiaFiles). False where it is not NVIDIA's, where NVAPI does
not answer, or without the proxy -- quietly, whatever the proxy's ini says
about frame generation.

### field `ReDefinition.Bridges.FrameGenerationBridge.gpuArchitecture`

[line 301](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L301)

NvidiaGpu's answer, filled by the call below it.

### field `ReDefinition.Bridges.FrameGenerationBridge.gpuImplementation`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L302)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.NvidiaGpuCall`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L303)

(with the comment of the run above)

### method `ReDefinition.Bridges.FrameGenerationBridge.NvidiaDirectories(string,string)`

[line 307](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L307)

Where the proxy's ini says NVIDIA's DLLs lie, dlssDirectory and
streamlineDirectory; empty where unset or without the proxy.

### property `ReDefinition.Bridges.FrameGenerationBridge.DlssFrameGenerationRuns`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L318)

Whether the proxy's swapchain presents with DLSS frame generation
(KspFgTechnique), for what only it needs.

### property `ReDefinition.Bridges.FrameGenerationBridge.CameraMatricesNeeded`

[line 330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L330)

Whether the frame packet carries the camera's matrices (FramePacket,
ViewToClip and the rest): DLSS-G and XeSS-FG read them, FSR does not
(KspFgTechnique).

### property `ReDefinition.Bridges.FrameGenerationBridge.DlssFrameGenerationVsync`

[line 342](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L342)

Whether DLSS frame generation presents with V-Sync where KSP asks for it
(KspFgDlssVsync): false only where its build said it does not support it.
True without the proxy, or with one older than the mod, which cannot say.

### field `ReDefinition.Bridges.FrameGenerationBridge.DlssVsyncCall`

[line 352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L352)

DlssFrameGenerationVsync's call, made once.

### property `ReDefinition.Bridges.FrameGenerationBridge.XellEveryRefresh`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L361)

Whether the proxy presents every refresh at most because Intel's XeLL lowers
the latency (KspXellEveryRefresh): with XeSS frame generation, or alone on an
Intel GPU in its low latency mode -- "when VSync is enabled, sync interval for
IDXGISwapChain::Present must always be 1 when Low Latency is active"
(xell\_developer\_guide\_english.md). Asked whatever the ini says about frame
generation: XeLL runs without it on an Intel GPU. False without the proxy, or
with one older than the mod.

### field `ReDefinition.Bridges.FrameGenerationBridge.XellEveryRefreshCall`

[line 371](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L371)

XellEveryRefresh's call, made once.

### field `ReDefinition.Bridges.FrameGenerationBridge.techniqueMultiplier`

[line 374](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L374)

The multiplier KspFgTechnique last answered with, and the call that fills it.

### field `ReDefinition.Bridges.FrameGenerationBridge.TechniqueCall`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L375)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.DlssNames`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L377)

The settings row's names for DLSS-G by frames per rendered frame; 0 and 1 stand for none known.

### field `ReDefinition.Bridges.FrameGenerationBridge.XessNames`

[line 380](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L380)

XeSS-FG generates xessFgFrames per rendered frame here, more than one only on
an Intel GPU (XessFg.cpp).

### field `ReDefinition.Bridges.FrameGenerationBridge.CanGenerateCall`

[line 383](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L383)

The calls of the exports asked often, made once rather than a new delegate with every ask.

### field `ReDefinition.Bridges.FrameGenerationBridge.ContextFailingCall`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L384)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.RetryContextCall`

[line 385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L385)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.RequestCheckCall`

[line 386](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L386)

(with the comment of the run above)

### method `ReDefinition.Bridges.FrameGenerationBridge.TryExport(Func<int>,string,int)`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L391)

An export this build of the mod needs, called. A proxy without it is
older than the mod, and frame generation goes off with that reason --
once, not with every call.

### method `ReDefinition.Bridges.FrameGenerationBridge.TryExport(Action,string)`

[line 399](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L399)

TryExport, for an export that answers with nothing.

### method `ReDefinition.Bridges.FrameGenerationBridge.ProxyOlderThanMod(string)`

[line 407](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L407)

Switches frame generation off for good, with the export the proxy lacks as the reason.

### property `ReDefinition.Bridges.FrameGenerationBridge.ContextFailing`

[line 420](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L420)

Whether the proxy's last attempt to make frame generation's context
failed, and whether for a reason that stands (KspFgContextFailing, see
FrameGeneration::kContextStands); ReDefinitionProxy.log says why.

### property `ReDefinition.Bridges.FrameGenerationBridge.ContextFailureStands`

[line 426](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L426)

Whether the last failure to make the context stands, so the proxy does not try again before RetryContext.

### property `ReDefinition.Bridges.FrameGenerationBridge.InputsUsable`

[line 435](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L435)

Whether the rig's inputs are of use to the proxy: it can generate, and
no failure to make the context stands. The rig and its capture follow
this; the switch follows CanGenerate, so a player can still switch
frame generation on to try again.

### constant `ReDefinition.Bridges.FrameGenerationBridge.ContextFine`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L441)

FrameGeneration::kContextFine and kContextStands.

### constant `ReDefinition.Bridges.FrameGenerationBridge.ContextStands`

[line 442](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L442)

(with the comment of the run above)

### method `ReDefinition.Bridges.FrameGenerationBridge.RetryContext`

[line 446](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L446)

The player switched frame generation on, or a new scene began: a
context the proxy could not make gets another try (KspFgRetryContext).

### method `ReDefinition.Bridges.FrameGenerationBridge.RequestCheck`

[line 455](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L455)

The proxy's HUD-less and motion vector check at once, rather than on its
own rhythm (KspFgRequestCheck). A diagnostic: a proxy without the export
goes quiet here rather than switching frame generation off.

### method `ReDefinition.Bridges.FrameGenerationBridge.ContextState`

[line 462](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L462)

KspFgContextFailing's answer; 0, fine, where frame generation is unavailable.

### method `ReDefinition.Bridges.FrameGenerationBridge.RegisterInputs(RenderTexture,RenderTexture,RenderTexture)`

[line 472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L472)

Depth and motion vectors at render size, and the HUD-less texture:
the backbuffer as copied by the rig at the end of the last scene
camera. All three are copied into shared textures by the proxy at
Present time.

### method `ReDefinition.Bridges.FrameGenerationBridge.SubmitFrame(CommandBuffer,FramePacket)`

[line 487](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L487)

Recorded into the upscaler's own CommandBuffer each frame, after the
dispatch, so the packet reaches the native side on the render thread
in the order of the frame it belongs to.

### method `ReDefinition.Bridges.FrameGenerationBridge.EnsureRenderEvent`

[line 499](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L499)

Asks the proxy once for its packet size and render event; a size that differs from this build's
switches frame generation off. True with a render event to send packets to.

### method `ReDefinition.Bridges.FrameGenerationBridge.SetEnabled(bool)`

[line 524](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L524)

Every frame from the rig: the calls made once.

### field `ReDefinition.Bridges.FrameGenerationBridge.EnableCall`

[line 531](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L531)

SetEnabled's calls, made once rather than a new delegate every frame.

### field `ReDefinition.Bridges.FrameGenerationBridge.DisableCall`

[line 532](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L532)

(with the comment of the run above)

### field `ReDefinition.Bridges.FrameGenerationBridge.countersMissing`

[line 537](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L537)

Set when the proxy lacks KspFgCounters -- a dxgi.dll older than the
mod. Only the window's bracket goes without it; frame generation stays
on (unlike TryCall).

### field `ReDefinition.Bridges.FrameGenerationBridge.perfMissing`

[line 540](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L540)

The same for the load exports: without them the load stays unknown.

### method `ReDefinition.Bridges.FrameGenerationBridge.TryGetCounters(uint,uint)`

[line 547](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L547)

The proxy's running totals: frames the game presented through it, and
frames the swapchain presented, generated ones included. Both wrap at
2^32; the caller differences two readings. False without a proxy that
has counted a frame.

### method `ReDefinition.Bridges.FrameGenerationBridge.RegisterMainThread`

[line 573](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L573)

The proxy measures where a frame's time goes (LoadMonitor.h) and has
to be told which thread is the game's main thread. Called once, from
it. Without a proxy, or with one older than the mod, the load simply
stays unknown.

### enum `ReDefinition.Bridges.FrameGenerationBridge.LoadState`

[line 579](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L579)

What ReadLoad found about the proxy's load figures.

### enum member `ReDefinition.Bridges.FrameGenerationBridge.LoadState.Missing`

[line 582](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L582)

No proxy, or one older than the mod without the load exports.

### enum member `ReDefinition.Bridges.FrameGenerationBridge.LoadState.SwitchedOff`

[line 584](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L584)

The proxy measures no load: switched off in its ini.

### enum member `ReDefinition.Bridges.FrameGenerationBridge.LoadState.NotYet`

[line 586](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L586)

No second of load has completed yet.

### enum member `ReDefinition.Bridges.FrameGenerationBridge.LoadState.Measured`

[line 588](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L588)

The figures are those of the last completed second.

### method `ReDefinition.Bridges.FrameGenerationBridge.ReadLoad(float,float,float,float)`

[line 595](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L595)

The last completed second of load, each in percent, -1 where unknown:
the main thread's and the render thread's CPU time as a share of one
core, the busiest 3D engine of the game's adapter, and the game's
share of it.

### method `ReDefinition.Bridges.FrameGenerationBridge.Describe`

[line 620](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L620)

What the native side reports, for the mod's own diagnostics.

### method `ReDefinition.Bridges.FrameGenerationBridge.TryCall(Action)`

[line 634](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L634)

DllImport resolution failures surface as exceptions on first use, and
there is more than one shape of them: no file, no export, a 32 bit
library. All mean the same thing here.

### method `ReDefinition.Bridges.FrameGenerationBridge.TryNative(Func<int>,int)`

[line 645](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L645)

TryNative, for an export that answers with a number.

### method `ReDefinition.Bridges.FrameGenerationBridge.TryNative(Action)`

[line 663](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/FrameGenerationBridge.cs#L663)

True when the call went through; false when the native side is not
there in the form this build expects. What that means is the
caller's business: TryCall switches frame generation off, the
counters and the load only go quiet.

