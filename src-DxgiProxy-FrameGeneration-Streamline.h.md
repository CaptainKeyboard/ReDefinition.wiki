# src/DxgiProxy/FrameGeneration/Streamline.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h)

## class `redefinition::Streamline`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L39)

NVIDIA's DLSS Frame Generation, through Streamline -- NVIDIA's DLLs next to
KSP\_x64.exe (or in streamlineDirectory), which the player downloads from
NVIDIA's release (NvidiaDownloader). Only what the headers in
extern/Streamline were taken from runs:
Streamline 2.14.16, signed by NVIDIA. NVIDIA documents no compatibility
between versions, and slInit is handed the version these headers declare.

"Manual hooking" (ProgrammingGuideManualHooking.md): nothing in the process
is interposed. The proxy upgrades its own D3D12 device and DXGI factory to
Streamline's proxies and creates the command queue and the swapchain through
them; everything else keeps the native device. DLSS-G does not run on
D3D11, which is why this lives on the proxy's D3D12 side.

Process-wide, like the DLLs, and one swapchain's at a time: the swapchain
that sets it up owns it until it goes, and the next one sets it up again. A
swapchain made while another owns it presents without it -- Streamline takes
one device ("Plugins already initialized" otherwise, sl.api), and its
shutdown would unload DLSS-G under the owner.

### function `redefinition::Streamline::Get`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L43)

The one instance, process-wide like the DLLs.

### function `redefinition::Streamline::Acquire(const void * owner ,bool forFrameGeneration)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L51)

Loads sl.interposer.dll and calls slInit with manual hooking, for this
owner: DLSS-G, Reflex, PCL and Ray Reconstruction for frame generation,
Ray Reconstruction alone otherwise. Not from DllMain: "slInit must NOT be
called within DLLMain entry point because that can cause a deadlock"
(ProgrammingGuide.md 2.2.1). False while another owner holds it, and on a
failure, which is logged with its reason and shows in Describe.

### function `redefinition::Streamline::Instead`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L55)

What runs instead where Streamline does not: FSR's frame generation, or,
set up for Ray Reconstruction alone, no Ray Reconstruction. For the notes.

### function `redefinition::Streamline::Release(const void * owner)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L60)

slShutdown, if this owner holds it -- before the D3D12 device goes: "Call
slShutdown() before destroying DXGI, D3D12, or Vulkan instances, devices,
and other components" (ProgrammingGuideDLSS\_G.md 2.0).

### function `redefinition::Streamline::Note(const std string & why)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L63)

Why DLSS frame generation does not run, where the proxy found out itself.

### function `redefinition::Streamline::Supported(const LUID & adapter)`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L68)

Whether Streamline is of use on the adapter with this LUID, for what Acquire
set it up for: DLSS-G, which needs Reflex with it, where frame generation
is wanted; DLSS Ray Reconstruction alone where it is not. Logs why not.

### function `redefinition::Streamline::FrameGenerationAvailable`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L72)

Whether the device set runs DLSS frame generation, not Ray Reconstruction
alone.

### function `redefinition::Streamline::SetDevice(ID3D12Device * nativeDevice)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L77)

The device every feature is initialised with. Only after it are the
feature functions reachable: "Must be called AFTER device is set"
(sl\_core\_api.h, slGetFeatureFunction).

### function `redefinition::Streamline::UpgradeInterface(void * * baseInterface ,const char * what)`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L81)

A native D3D12 device or DXGI factory replaced in place by Streamline's
proxy, and the native interface behind a proxy.

### function `redefinition::Streamline::NativeInterface(void * proxy ,void * * native)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L83)

The native interface behind one of Streamline's proxies, into native; false (and null) without one.

### function `redefinition::Streamline::SetConstants(const sl Constants & constants ,uint32_t frameIndex)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L91)

Per frame, by frame index: the constants and tags, the options, and the
Reflex and PCL calls. False on a failure, which is logged a limited
number of times. The token for an index is fetched right before each
call that takes it: Streamline hands out slots of a ring of
MAX\_FRAMES\_IN\_FLIGHT (6, sl\_consts.h), which other threads asking for
other indices move on.

### function `redefinition::Streamline::SetTags(uint32_t frameIndex ,const sl ResourceTag * tags ,uint32_t count)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L93)

Frame generation's tags for the frame, all valid until Present, so without a command list.

### function `redefinition::Streamline::SetOptions(const sl DLSSGOptions & options)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L95)

DLSS-G's options on frame generation's viewport; false before its functions are fetched.

### function `redefinition::Streamline::GetState(sl DLSSGState & frameGenerationState)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L97)

DLSS-G's state on frame generation's viewport; false before its functions are fetched.

### function `redefinition::Streamline::Marker(sl PCLMarker marker ,uint32_t frameIndex)`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L99)

One PCL marker for the frame, under callMutex shared.

### function `redefinition::Streamline::ReflexSleep(uint32_t frameIndex)`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L101)

Reflex's sleep for the frame, under callMutex shared: returns once Reflex lets the frame begin.

### function `redefinition::Streamline::DeviceSet`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L104)

Whether Streamline has its device, without which every call above fails.

### function `redefinition::Streamline::NextFrameIndex`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L110)

Frame indices for every token: one count for the game's frames and the
presenting thread's own, so that they only rise, as NVAPI asks:
"Requires calling NvAPI\_D3D\_SetLatencyMarker with incrementing
frameID" (nvapi.h, NvAPI\_D3D\_GetLatency). Never 0.

### function `redefinition::Streamline::BeginGameFrame`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L117)

The game's frames (ManagedBridge.cpp, KspReflex\*). The main thread begins one with
Reflex's sleep, then eSimulationStart under a new index. It returns that index, 0 without
Streamline's device, and later ends the simulation. Unity's render thread receives the
index before the frame's first Direct3D call, marks eRenderSubmitStart and notes it as
the frame in progress. The presenting thread takes it for the frame's Present.

### function `redefinition::Streamline::EndGameSimulation(uint32_t frameIndex)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L119)

eSimulationEnd for the game's frame, on its main thread; nothing for index 0.

### function `redefinition::Streamline::OnGameFrameRendered(uint32_t frameIndex)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L120)

(documented at its other declaration)

### function `redefinition::Streamline::TakeGameFrame(uint32_t & frameIndex)`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L122)

The frame Unity's render thread last received, into frameIndex and cleared; false where none waits.

### function `redefinition::Streamline::NoteGameFramesPresented(bool game)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L126)

Whether the swapchain presents the game's frames (TakeGameFrame) rather
than its own, for the status line. Set by the presenting swapchain.

### function `redefinition::Streamline::GameFramesPresented`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L128)

What NoteGameFramesPresented last set, read for the status line.

### field `redefinition::Streamline::kViewport`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L131)

The viewport of frame generation: the scene.

### field `redefinition::Streamline::kRayReconstructionViewport`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L134)

DLSS Ray Reconstruction's own viewport (ProgrammingGuideDLSS\_RR.md 8.0), so
that its constants and tags stay apart from frame generation's.

### function `redefinition::Streamline::RayReconstructionReady(std string & why)`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L138)

DLSS Ray Reconstruction (sl.dlss\_d.dll and nvngx\_dlssd.dll beside the other
plugins): whether it runs on the device Streamline was given, and why not.

### function `redefinition::Streamline::NoteFrameInProgress(uint32_t frameIndex)`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L142)

The frame the swapchain has begun, whose token DLSS Ray Reconstruction
evaluates under. Set by the presenting swapchain.

### function `redefinition::Streamline::ClearGameFrame`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L143)

(documented at its other declaration)

### function `redefinition::Streamline::FrameInProgressIndex`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L147)

The index of the frame in progress (NoteFrameInProgress); without one, a
new index each time, from the same count as every other (NextFrameIndex).

### function `redefinition::Streamline::EvaluateRayReconstruction(const sl Constants & constants ,const sl DLSSDOptions & options ,const sl ResourceTag * tags ,uint32_t count ,ID3D12GraphicsCommandList * list)`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L152)

Ray Reconstruction for this frame, recorded into list: constants, options and
tags under its viewport, then the evaluation. The caller restores the list's
state afterwards, as NVIDIA's guide says (7.0).

### function `redefinition::Streamline::FreeRayReconstruction`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L157)

Ray Reconstruction's resources under its viewport freed, once no list that
evaluated it is pending on the GPU.

### function `redefinition::Streamline::Describe`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L160)

What the last attempt came to, for the status line.

### function `redefinition::Streamline::Streamline`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L164)

Only Get makes it.

### function `redefinition::Streamline::Initialise`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L167)

sl.interposer.dll loaded and slInit called with the features Acquire asked for; true once done.

### function `redefinition::Streamline::Shutdown`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L169)

slShutdown with no Reflex or PCL call inside the plugins, and every feature function forgotten.

### function `redefinition::Streamline::InstallPingHook`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L172)

The PC latency ping, picked up where the game's main thread takes its
messages (OnGetMessage in Streamline.cpp).

### function `redefinition::Streamline::OnGetMessage(int code ,WPARAM wParam ,LPARAM lParam)`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L174)

The WH\_GETMESSAGE hook on the game's main thread: a removed message that is PCL's ping becomes Ping.

### function `redefinition::Streamline::Ping`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L175)

(documented at its other declaration)

### function `redefinition::Streamline::MarkerLocked(sl PCLMarker marker ,uint32_t frameIndex)`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L177)

Marker and ReflexSleep, for a caller that holds callMutex.

### function `redefinition::Streamline::ReflexSleepLocked(uint32_t frameIndex)`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L178)

(documented at its other declaration)

### function `redefinition::Streamline::WithToken(uint32_t frameIndex ,const char * what ,Call & & call)`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L181)

The token for frameIndex handed to call, under tokenMutex: "This method
is NOT thread safe" (sl\_core\_api.h, slGetNewFrameToken).

### function `redefinition::Streamline::LoadModule`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L185)

sl.interposer.dll from streamlineDirectory or beside the executable, only as version 2.14.16 and
signed by NVIDIA, with every function this build calls.

### function `redefinition::Streamline::SetState(const std string & text ,bool log)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L187)

What Describe reports, logged where log is set.

### function `redefinition::Streamline::Check(sl Result result ,const char * call)`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L189)

Whether the call succeeded; a failure is logged, the first 20 per start.

### function `redefinition::Streamline::Import(T * & target ,const char * name)`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L192)

An export of sl.interposer.dll into target; false where it lacks it.

### function `redefinition::Streamline::ImportFeature(T * & target ,sl Feature feature ,const char * name)`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L195)

A feature's function from slGetFeatureFunction into target; false (and null) where it has none.

### function `redefinition::Streamline::OnLogMessage(sl LogType type ,const char * message)`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L199)

Streamline's log callback: its lines into the proxy's log, repeats counted, information capped.

### field `redefinition::Streamline::stateMutex`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L202)

What Describe reports, under its own mutex.

### field `redefinition::Streamline::state`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L203)

(with the comment of the run above)

### field `redefinition::Streamline::module`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L206)

sl.interposer.dll once loaded; below it the owner, whether slInit and the device ran, and the failures logged.

### field `redefinition::Streamline::pluginFolder`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L208)

The folder sl.interposer.dll came from, where its plugins are looked for.

### field `redefinition::Streamline::owner`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L209)

(with the comment of the run above)

### field `redefinition::Streamline::initialised`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L210)

(with the comment of the run above)

### field `redefinition::Streamline::callMutex`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L217)

Held shared by the Reflex and PCL calls, which come from the game's main
thread too, and exclusively by Shutdown, which unloads the plugins they
run in.

### field `redefinition::Streamline::tokenMutex`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L218)

(with the comment of the run above)

### field `redefinition::Streamline::slInit`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L220)

(with the comment of the run above)

### field `redefinition::Streamline::slShutdown`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L221)

(with the comment of the run above)

### field `redefinition::Streamline::slIsFeatureSupported`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L222)

(with the comment of the run above)

### field `redefinition::Streamline::slSetD3DDevice`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L223)

(with the comment of the run above)

### field `redefinition::Streamline::slUpgradeInterface`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L224)

(with the comment of the run above)

### field `redefinition::Streamline::slGetNativeInterface`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L225)

(with the comment of the run above)

### field `redefinition::Streamline::slGetFeatureFunction`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L226)

(with the comment of the run above)

### field `redefinition::Streamline::slGetNewFrameToken`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L227)

(with the comment of the run above)

### field `redefinition::Streamline::slSetConstants`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L228)

(with the comment of the run above)

### field `redefinition::Streamline::slSetTagForFrame`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L229)

(with the comment of the run above)

### field `redefinition::Streamline::slGetFeatureVersion`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L230)

(with the comment of the run above)

### field `redefinition::Streamline::slFreeResources`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L231)

(with the comment of the run above)

### field `redefinition::Streamline::slDLSSGSetOptions`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L233)

(with the comment of the run above)

### field `redefinition::Streamline::slDLSSGGetState`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L234)

(with the comment of the run above)

### field `redefinition::Streamline::slReflexSetOptions`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L235)

(with the comment of the run above)

### field `redefinition::Streamline::slReflexSleep`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L236)

(with the comment of the run above)

### field `redefinition::Streamline::slPCLSetMarker`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L237)

(with the comment of the run above)

### field `redefinition::Streamline::slPCLGetState`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L238)

(with the comment of the run above)

### field `redefinition::Streamline::slEvaluateFeature`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L239)

(with the comment of the run above)

### field `redefinition::Streamline::slDLSSDSetOptions`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L240)

(with the comment of the run above)

### field `redefinition::Streamline::frameGenerationWanted`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L244)

What the owner set Streamline up for (Acquire).

### field `redefinition::Streamline::rayReconstructionWhy`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/Streamline.h#L245)

(with the comment of the run above)

