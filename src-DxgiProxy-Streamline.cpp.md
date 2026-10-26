# src/DxgiProxy/Streamline.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp)

### variable `redefinition::kFileVersionPrefix`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L23)

The version the headers in extern/Streamline declare (sl\_version.h),
as the DLL's version resource reads.

### variable `redefinition::kLogLines`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L28)

Streamline's own lines, into the proxy's log up to this many per start:
its warnings and errors, and fewer of its information lines, which at
start-up are mostly NGX listing its configuration.

### variable `redefinition::kInfoLines`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L29)

(with the comment of the run above)

### variable `redefinition::g_repeatLock`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L37)

A line that repeats what the one before said, behind its own time stamps,
is counted rather than logged, so that a burst of one message -- 180 of
RSYNC's "Flip queue is empty" as the main menu comes up -- does not use up
the lines for what follows.

### variable `redefinition::g_lastLine`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L38)

(with the comment of the run above)

### variable `redefinition::g_repeats`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L39)

(with the comment of the run above)

### function `redefinition::WithoutPrefix(const std string & text)`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L43)

The message after Streamline's prefix of bracketed fields, the last of them
the time since start in microseconds.

### function `redefinition::LogRepeatsLocked`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L50)

How often the last line repeated, logged and reset; g\_repeatLock held.

### function `redefinition::SubjectFor(bool frameGeneration)`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L58)

What the lines are about: what Acquire set Streamline up for.

### function `redefinition::InsteadFor(bool frameGeneration)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L64)

The tail of a line that says Streamline did not run: what runs instead.

### function `redefinition::ResultText(sl Result result)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L70)

A Streamline result for the log: its enumerator's name, with the cause in words for the common ones.

### function `redefinition::Streamline::Get`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L121)

(undocumented)

### function `redefinition::Streamline::SetState(const std string & text ,bool log)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L127)

(undocumented)

### function `redefinition::Streamline::Describe`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L137)

(undocumented)

### function `redefinition::Streamline::Check(sl Result result ,const char * call)`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L143)

(undocumented)

### function `redefinition::Streamline::Import(T * & target ,const char * name)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L156)

(undocumented)

### function `redefinition::Streamline::ImportFeature(T * & target ,sl Feature feature ,const char * name)`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L163)

(undocumented)

### function `redefinition::Streamline::OnLogMessage(sl LogType type ,const char * message)`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L174)

(undocumented)

### function `redefinition::Streamline::LoadModule`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L211)

(undocumented)

### function `redefinition::Streamline::Initialise`

[line 284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L284)

(undocumented)

### function `redefinition::Streamline::Instead`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L354)

(undocumented)

### function `redefinition::Streamline::Acquire(const void * newOwner ,bool forFrameGeneration)`

[line 359](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L359)

(undocumented)

### function `redefinition::Streamline::Release(const void * caller)`

[line 378](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L378)

(undocumented)

### function `redefinition::Streamline::Note(const std string & why)`

[line 386](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L386)

(undocumented)

### function `redefinition::Streamline::Shutdown`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L391)

(undocumented)

### function `redefinition::Streamline::Supported(const LUID & adapter)`

[line 428](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L428)

(undocumented)

### function `redefinition::Streamline::SetDevice(ID3D12Device * nativeDevice)`

[line 471](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L471)

(undocumented)

### function `redefinition::Streamline::ClearGameFrame`

[line 567](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L567)

The game's frame no longer in progress: a Present without it, or the
presenting thread beginning the frames again. Ray Reconstruction and the
ping then take no index already presented.

### function `redefinition::Streamline::RayReconstructionReady(std string & why)`

[line 573](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L573)

(undocumented)

### function `redefinition::Streamline::NoteFrameInProgress(uint32_t frameIndex)`

[line 580](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L580)

(undocumented)

### function `redefinition::Streamline::EvaluateRayReconstruction(const sl Constants & constants ,const sl DLSSDOptions & options ,const sl ResourceTag * tags ,uint32_t count ,ID3D12GraphicsCommandList * list)`

[line 585](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L585)

(undocumented)

### function `redefinition::Streamline::FreeRayReconstruction`

[line 611](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L611)

"To turn off DLSS-RR set sl::DLSSDOptions.mode to sl::DLSSDMode::eOff, note
that this does NOT release any resources, for that please use slFreeResources"
(ProgrammingGuideDLSS\_RR.md 5.0); "If slEvaluateFeature is pending on a command
list, that command list must be flushed before calling this method"
(sl\_core\_api.h) -- the caller's to see to.

### function `redefinition::Streamline::UpgradeInterface(void * * baseInterface ,const char * what)`

[line 619](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L619)

(undocumented)

### function `redefinition::Streamline::NativeInterface(void * proxy ,void * * native)`

[line 624](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L624)

(undocumented)

### function `redefinition::Streamline::FrameInProgressIndex`

[line 630](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L630)

(undocumented)

### function `redefinition::Streamline::WithToken(uint32_t frameIndex ,const char * what ,Call & & call)`

[line 636](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L636)

(undocumented)

### function `redefinition::Streamline::SetConstants(const sl Constants & constants ,uint32_t frameIndex)`

[line 647](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L647)

(undocumented)

### function `redefinition::Streamline::SetTags(uint32_t frameIndex ,const sl ResourceTag * tags ,uint32_t count)`

[line 653](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L653)

(undocumented)

### function `redefinition::Streamline::SetOptions(const sl DLSSGOptions & options)`

[line 662](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L662)

(undocumented)

### function `redefinition::Streamline::GetState(sl DLSSGState & frameGenerationState)`

[line 668](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L668)

(undocumented)

### function `redefinition::Streamline::Marker(sl PCLMarker marker ,uint32_t frameIndex)`

[line 675](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L675)

(undocumented)

### function `redefinition::Streamline::ReflexSleep(uint32_t frameIndex)`

[line 681](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L681)

(undocumented)

### function `redefinition::Streamline::MarkerLocked(sl PCLMarker marker ,uint32_t frameIndex)`

[line 688](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L688)

"This method is thread safe" (sl\_pcl.h, slPCLSetMarker).

### function `redefinition::Streamline::ReflexSleepLocked(uint32_t frameIndex)`

[line 698](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L698)

"This method is thread safe" (sl\_reflex.h, slReflexSleep). The token is
fetched under tokenMutex, the sleep is not: it lasts until Reflex lets the
frame begin.

### function `redefinition::Streamline::NextFrameIndex`

[line 712](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L712)

(undocumented)

### function `redefinition::Streamline::BeginGameFrame`

[line 725](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L725)

Where the game's frame begins, on its main thread, before its messages are
taken: "Starting new frame, grab handle from SL", then slReflexSleep
(ProgrammingGuideReflex.md 5.0); "SIMULATION\_START must be the first marker
sent in a frame, after the previous frame's Sleep call (if used)" (nvapi.h,
NvAPI\_D3D\_SetLatencyMarker).

### function `redefinition::Streamline::EndGameSimulation(uint32_t frameIndex)`

[line 738](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L738)

(undocumented)

### function `redefinition::Streamline::OnGameFrameRendered(uint32_t frameIndex)`

[line 748](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L748)

"RENDERSUBMIT\_START should come before any Direct3D calls are made for the
given frame" (nvapi.h, NvAPI\_D3D\_SetLatencyMarker): Unity's render thread
runs this before the frame's first one.

### function `redefinition::Streamline::TakeGameFrame(uint32_t & frameIndex)`

[line 757](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L757)

(undocumented)

### function `redefinition::Streamline::InstallPingHook`

[line 770](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L770)

Installed once, on the thread that begins the game's frames, whose queue
the game window's messages arrive in -- the ping among them, which PCL
Stats posts to the foreground window (PCLStatsPingThreadProc, pclstats.h).
"The hMod parameter must be set to NULL if the dwThreadId parameter
specifies a thread created by the current process and the hook procedure
is within the code associated with the current process" (Microsoft,
SetWindowsHookExW).

### function `redefinition::Streamline::OnGetMessage(int code ,WPARAM wParam ,LPARAM lParam)`

[line 782](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L782)

(undocumented)

### function `redefinition::Streamline::Ping`

[line 796](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Streamline.cpp#L796)

Taken while the game's frame runs, after its eSimulationStart: "First
scenario, using current frame" (ProgrammingGuidePCL.md 3.0).

