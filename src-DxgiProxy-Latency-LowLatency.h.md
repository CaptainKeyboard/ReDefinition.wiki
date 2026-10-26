# src/DxgiProxy/Latency/LowLatency.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h)

## class `redefinition::LowLatency`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L39)

Lower latency for the game's frames where Streamline's Reflex does not run (frame generation
off, FSR's, DLSS Ray Reconstruction alone), and a measure of it on every GPU.

NVIDIA Reflex runs through NVAPI on the proxy's Direct3D 12 device (ReflexLocked). AMD Anti-Lag 2
is the second way (AntiLagLocked), and Intel XeLL the third (XellLocked, XellReducingLocked).
The latency brake (Brake) runs on any GPU, where nothing above lowers the latency.

The measure (MeterThread) runs from the frame's start on the main thread to the GPU's end of its
Present on the proxy's queue, through a fence of its own, logged every reportSeconds. It is the
same on every GPU, so that what lowers the latency can be told apart where the vendors' own
reports are not there.

Streamline brings its own Reflex with DLSS frame generation (Streamline.h), and this then stays
out of the way. The frame's beginning, its simulation's end and its first Direct3D call come
through the same exports and render event as Streamline's (ManagedBridge.cpp, KspReflexFrameStart;
ReflexFrames.cs). Its Present comes from the swapchain proxy.

### function `redefinition::LowLatency::Get`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L42)

(documented at its other declaration)

### field `redefinition::LowLatency::XellSetup::context`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L51)

In the order of the comment above.

### field `redefinition::LowLatency::XellSetup::frameGeneration`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L52)

(with the comment of the run above)

### field `redefinition::LowLatency::XellSetup::lowLatency`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L53)

(with the comment of the run above)

### field `redefinition::LowLatency::XellSetup::intelGpu`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L54)

(with the comment of the run above)

### function `redefinition::LowLatency::Attach(const void * owner ,ID3D11Device * gameDevice ,ID3D12Device * device ,ID3D12CommandQueue * queue ,const LUID & adapter ,bool streamlineReflex ,const XellSetup & xell)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L60)

The swapchain proxy's devices and queue, once its presentation path is
ready, whether DLSS frame generation's Reflex runs on it, and its XeLL. The
context stays the proxy's, which destroys it after Detach.

### function `redefinition::LowLatency::Detach(const void * owner)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L64)

Lets go of the devices, XeLL's context and Anti-Lag 2's, where owner is the one attached; XeLL's
Sleep on the main thread is waited for first.

### function `redefinition::LowLatency::NoteXessGenerating(bool generating)`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L72)

From the present path under XeSS frame generation's swapchain, after each
Present: whether XeSS-FG generates, without which XeLL lowers no latency on
a GPU other than Intel's and the brake takes over. The guide says "application must ensure
that XeSS-FG is enabled if running in cross-vendor mode" and "If the condition is not
fulfilled then XeLL will not perform Latency reduction" (Integration Checklist,
Cross-vendor support). Reflex and Anti-Lag 2 stay off under XeSS-FG's swapchain.

### function `redefinition::LowLatency::BeginGameFrame(uint32_t streamlineIndex)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L80)

On the game's main thread where its frame begins, before its input is read. It runs the
brake or Anti-Lag 2's delay, Reflex's or XeLL's Sleep, then SIMULATION\_START. The index is
the given one, Streamline's where it gives one, or one of its own. As NVIDIA asks, Sleep and
the markers go on every frame whether low latency is on or not. Intel does the same:
"xellSleep and xellAddMarkerData are always called". Returns the index the game's other
calls take, 0 where nothing is tracked.

### function `redefinition::LowLatency::BrakeBeforeFrame`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L83)

Before Streamline's Reflex sleep and everything else of the frame's start: the
brake's sleep, so that Reflex sleeps, and sends its markers, after it.

### function `redefinition::LowLatency::EndGameSimulation(uint32_t frameIndex)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L85)

On the game's main thread where its simulation ends: SIMULATION\_END and the measure's stamp.

### function `redefinition::LowLatency::OnGameFrameRendered(uint32_t frameIndex)`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L87)

On Unity's render thread before the frame's first Direct3D call.

### function `redefinition::LowLatency::TakeGameFrame`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L90)

On the presenting thread, around the swapchain's Present: the game's frame
rendered last, 0 for none.

### function `redefinition::LowLatency::BeforePresent(uint32_t frameIndex ,IDXGISwapChain * swapChain)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L93)

Before it: Anti-Lag 2's end of rendering and its data in the swapchain's private data, then
RENDERSUBMIT\_END and PRESENT\_START.

### function `redefinition::LowLatency::AfterPresent(uint32_t frameIndex)`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L96)

After it: PRESENT\_END, the measure's fence signalled on the queue for the meter thread, and the
report when it is due.

### function `redefinition::LowLatency::ApplyConfig`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L99)

The modes as the ini asks, again after it changed.

### function `redefinition::LowLatency::Describe(char * buffer ,int size)`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L104)

What runs, for the settings row and the log: 1 NVIDIA Reflex through NVAPI,
2 Streamline's Reflex with DLSS frame generation, 3 AMD Anti-Lag 2, 4 Intel
XeLL, 0 none -- the text says why.

### function `redefinition::LowLatency::XellActive`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L110)

Whether XeLL's low latency mode is on. The present path asks it, and presents with a sync
interval of 1 at most then: "when VSync is enabled, sync interval for
IDXGISwapChain::Present must always be 1 when Low Latency is active". The mod's V-Sync row
asks it too.

### function `redefinition::LowLatency::Measure(double * median ,double * percentile90)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L114)

The measure's last report: its median and 90th percentile in milliseconds;
the frames it took, 0 before one.

### function `redefinition::LowLatency::LowLatency`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L118)

Only Get makes it.

### field `redefinition::LowLatency::Stamps::start`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L126)

In the order of the comment above.

### field `redefinition::LowLatency::Stamps::simulationEnd`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L127)

(with the comment of the run above)

### field `redefinition::LowLatency::Stamps::rendered`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L128)

(with the comment of the run above)

### field `redefinition::LowLatency::Stamps::presentStart`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L129)

(with the comment of the run above)

### field `redefinition::LowLatency::Stamps::presentEnd`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L130)

(with the comment of the run above)

### field `redefinition::LowLatency::Pending::fenceValue`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L137)

The measure's fence value after it, the frame's start, and its stamps for the stages.

### field `redefinition::LowLatency::Pending::start`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L138)

(with the comment of the run above)

### field `redefinition::LowLatency::Pending::stamps`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L139)

(with the comment of the run above)

### function `redefinition::LowLatency::TrackingLocked`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L142)

(documented at its other declaration)

### function `redefinition::LowLatency::XellLocked`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L148)

Whether XeLL's context is attached, which then takes the markers instead of Reflex. XeLL
(xell.h, XessFg.h) runs on the proxy's Direct3D 12 device. It runs always with XeSS frame
generation, which requires it: "XeSS-FG requires a working XeLL integration on all GPUs".
Where xell asks for it, it also runs on an Intel GPU where no other frame generation's
swapchain presents. Its mode comes from lowLatency when the swapchain is made.

### function `redefinition::LowLatency::XellReducingLocked`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L156)

Whether XeLL lowers the latency now: its low latency mode on, and on a GPU other than
Intel's XeSS-FG generating. Nothing else lowers the latency while its mode is on: "Latency
reduction solutions other than XeLL are not supported and may cause unexpected behavior"
(xess\_fg\_developer\_guide\_english.md, Requirements). The other guide adds "application must
disable other latency reduction solutions when running XeLL on Intel or non-Intel GPUs"
(xell\_developer\_guide\_english.md, Integration Checklist). On a GPU other than Intel's it
needs XeSS-FG (NoteXessGenerating).

### function `redefinition::LowLatency::ReflexLocked`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L161)

Whether Reflex through NVAPI runs on the attached device, the proxy's Direct3D 12 device,
which presents. It uses NvAPI\_D3D\_SetSleepMode,
NvAPI\_D3D\_Sleep and NvAPI\_D3D\_SetLatencyMarker (nvapi.h) on GeForce GTX 900 and later with
driver R455. lowLatency in the ini sets its mode.

### function `redefinition::LowLatency::AntiLagLocked`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L167)

Whether Anti-Lag 2 is on, on the device the ini asked for and it was initialised on. It is
the Anti-Lag 2 SDK (ffx\_antilag2\_dx12.h / ffx\_antilag2\_dx11.h) on Radeon RX 5000 and
later. It runs on the proxy's Direct3D 12 device or Unity's Direct3D 11 device as antiLag2
asks (12, 11, 0 off). With it on, the brake is off: "Any other forms of latency
reduction ... should be disabled".

### function `redefinition::LowLatency::MarkerLocked(uint32_t frameIndex ,int marker)`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L172)

One latency marker (NV\_LATENCY\_MARKER\_TYPE) for the frame: XeLL's where it is attached
(only for an id its sleep was called for), otherwise Reflex's. The first failure is logged.
XeLL's markers are Reflex's, at the same points and with the same values
(XELL\_SIMULATION\_START 0 to XELL\_PRESENT\_END 5, as NV\_LATENCY\_MARKER\_TYPE).

### function `redefinition::LowLatency::ReportLocked`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L173)

(documented at its other declaration)

### function `redefinition::LowLatency::IdLocked(uint32_t frameIndex)`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L175)

The id the frame's markers take: Streamline's index moved by the offset where the frame came with one.

### function `redefinition::LowLatency::Brake`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L176)

(documented at its other declaration)

### function `redefinition::LowLatency::NoteHandOverLocked(bool xellReduces)`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L180)

The hand-over between XeLL and the brake as XeSS-FG generates or is held off on a GPU other
than Intel's, in the log at most every kHandOverLogMs. While XeSS-FG is held off the brake
takes over.

### function `redefinition::LowLatency::SetText(int kind ,const std string & text ,bool log true)`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L182)

What Describe reports: the kind and its text, logged where it changes and log is set.

### function `redefinition::LowLatency::MeterThread`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L186)

The measure's thread: waits for each pending Present's fence and takes the frame's latency and stages.
The measure is the time from the frame's start on the main thread to the GPU's end of its
Present on the proxy's queue, through a fence of its own, logged every reportSeconds.

### field `redefinition::LowLatency::mutex`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L189)

Guards the state below, except what antiLagMutex, xellMutex and textLock guard.

### field `redefinition::LowLatency::antiLagMutex`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L192)

Anti-Lag 2's contexts, under a lock of their own: their Update sleeps, which
must not hold the others up; Attach and Detach take it inside `mutex`.

### field `redefinition::LowLatency::xellMutex`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L198)

XeLL's context, for the main thread's Sleep under a lock of its own as Anti-Lag 2's. The
Sleep waits, and Detach takes the lock so that the context is not let go under a call.
xell is the same under `mutex`, for the markers.

### field `redefinition::LowLatency::xellSleeping`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L199)

(with the comment of the run above)

### field `redefinition::LowLatency::xell`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L200)

(with the comment of the run above)

### field `redefinition::LowLatency::xellFrameGeneration`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L201)

(with the comment of the run above)

### field `redefinition::LowLatency::xellLowLatency`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L202)

(with the comment of the run above)

### field `redefinition::LowLatency::xellIntel`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L203)

(with the comment of the run above)

### field `redefinition::LowLatency::handOverSeen`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L208)

The hand-over last seen and last logged (-1 none yet), when, and the changes
since.

### field `redefinition::LowLatency::handOverLogged`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L209)

(with the comment of the run above)

### field `redefinition::LowLatency::handOverLoggedAt`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L210)

(with the comment of the run above)

### field `redefinition::LowLatency::handOversUnlogged`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L211)

(with the comment of the run above)

### field `redefinition::LowLatency::kHandOverLogMs`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L212)

(with the comment of the run above)

### field `redefinition::LowLatency::xellSleepFailed`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L214)

Said once; the main thread's, under xellMutex.

### field `redefinition::LowLatency::xellSlept`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L219)

The frame ids XeLL's sleep was called for, by id modulo 64. The guide says "xellSleep must be
the first XeLL API function called with a newly assigned frame\_id value". So a marker for
an id without a sleep is not sent (MarkerLocked). Such ids are the frames in flight when
the context was made and those after a sleep that failed. Said once.

### field `redefinition::LowLatency::xellMarkerDropLogged`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L220)

(with the comment of the run above)

### field `redefinition::LowLatency::owner`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L221)

(with the comment of the run above)

### field `redefinition::LowLatency::device`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L222)

(with the comment of the run above)

### field `redefinition::LowLatency::gameDevice`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L223)

(with the comment of the run above)

### field `redefinition::LowLatency::queue`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L224)

(with the comment of the run above)

### field `redefinition::LowLatency::streamline`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L225)

(with the comment of the run above)

### field `redefinition::LowLatency::reflex`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L226)

(with the comment of the run above)

### field `redefinition::LowLatency::amd`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L227)

(with the comment of the run above)

### field `redefinition::LowLatency::loggedFailure`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L228)

(with the comment of the run above)

### field `redefinition::LowLatency::appliedMode`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L229)

(with the comment of the run above)

### field `redefinition::LowLatency::appliedAntiLag`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L230)

(with the comment of the run above)

### field `redefinition::LowLatency::lastBegun`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L231)

(with the comment of the run above)

### field `redefinition::LowLatency::offset`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L234)

Streamline's index to the id given, and whether the frame begun last came
with one.

### field `redefinition::LowLatency::mapped`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L235)

(with the comment of the run above)

### field `redefinition::LowLatency::presented`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L237)

(with the comment of the run above)

### field `redefinition::LowLatency::lastReport`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L238)

(with the comment of the run above)

### field `redefinition::LowLatency::stamps`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L240)

Each frame's start, by id, for the measure.

### field `redefinition::LowLatency::kLatencyStages`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L244)

The measure's stages of the frames it took, in milliseconds, since the last report. The
five are the simulation, from its end to the Present's start, the Present, the Present's
end to the GPU's, and the render thread's first call to the Present.

### field `redefinition::LowLatency::kLatencyStages(#2)`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L245)

(with the comment of the run above)

### field `redefinition::LowLatency::fence`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L248)

The measure's fence, its waiting thread, and what it measured.

### field `redefinition::LowLatency::fenceValue`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L249)

(with the comment of the run above)

### field `redefinition::LowLatency::pending`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L250)

(with the comment of the run above)

### field `redefinition::LowLatency::measured`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L251)

(with the comment of the run above)

### field `redefinition::LowLatency::lastMedian`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L252)

(with the comment of the run above)

### field `redefinition::LowLatency::lastPercentile90`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L253)

(with the comment of the run above)

### field `redefinition::LowLatency::lastCount`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L254)

(with the comment of the run above)

### field `redefinition::LowLatency::wake`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L255)

(with the comment of the run above)

### field `redefinition::LowLatency::meter`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L256)

(with the comment of the run above)

### field `redefinition::LowLatency::meterStarted`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L257)

(with the comment of the run above)

### field `redefinition::LowLatency::meterEvent`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L258)

(with the comment of the run above)

### field `redefinition::LowLatency::brakeWaitsBefore`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L261)

The brake's state, on the main thread.

### field `redefinition::LowLatency::brakeFrameStart`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L262)

(with the comment of the run above)

### field `redefinition::LowLatency::brake`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L263)

(with the comment of the run above)

### field `redefinition::LowLatency::brakeWaitsKind`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L265)

The waits it counts, as latencyBrakeWaits had them.

### field `redefinition::LowLatency::brakeReport`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L266)

(with the comment of the run above)

### field `redefinition::LowLatency::brakeTimer`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L267)

(with the comment of the run above)

### field `redefinition::LowLatency::textLock`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L271)

(with the comment of the run above)

### field `redefinition::LowLatency::kind`

[line 272](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L272)

(with the comment of the run above)

### field `redefinition::LowLatency::text`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L273)

(with the comment of the run above)

## struct `redefinition::LowLatency::XellSetup`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L48)

What a swapchain proxy tells about XeLL. It holds the XeLL context the proxy made (null for
none), whether XeSS frame generation's swapchain is the proxy's, and whether XeLL's low
latency mode was set on (always with XeSS-FG). It also holds whether the GPU is Intel's,
where XeLL lowers the latency without XeSS-FG generating.

## struct `redefinition::LowLatency::Stamps`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L123)

A game frame's times on the CPU, in performance counter ticks: its start on the
main thread, its simulation's end, the render thread's first call, the
Present's start and end.

## struct `redefinition::LowLatency::Pending`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.h#L134)

A Present the meter thread waits for on the GPU.

