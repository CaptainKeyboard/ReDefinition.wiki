# src/DxgiProxy/LowLatency.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h)

### class `redefinition::LowLatency`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L64)

Lower latency for the game's frames where Streamline's Reflex does not run --
frame generation off, FSR's, DLSS Ray Reconstruction alone -- and a measure of
it on every GPU.

- NVIDIA Reflex through NVAPI on the proxy's Direct3D 12 device, which presents
(nvapi.h, NvAPI\_D3D\_SetSleepMode, NvAPI\_D3D\_Sleep, NvAPI\_D3D\_SetLatencyMarker;
GeForce GTX 900 and later, driver R455). lowLatency in the ini sets its mode.
- AMD Anti-Lag 2 (ffx\_antilag2\_dx12.h / ffx\_antilag2\_dx11.h, the Anti-Lag 2
SDK; Radeon RX 5000 and later), on the proxy's Direct3D 12 device or Unity's
Direct3D 11 device as antiLag2 asks (12, 11, 0 off). With it on, the brake is
off: "Any other forms of latency reduction ... should be disabled".
- Intel XeLL (xell.h, XessFg.h) on the proxy's Direct3D 12 device: always with
XeSS frame generation, which requires it -- "XeSS-FG requires a working XeLL
integration on all GPUs" -- and, where xell asks for it, on an Intel GPU where
no other frame generation's swapchain presents, its mode from lowLatency when
the swapchain is made. Nothing else lowers the latency while its low latency
mode is on: "Latency reduction solutions other than XeLL are not supported and
may cause unexpected behavior" (xess\_fg\_developer\_guide\_english.md,
Requirements), "application must disable other latency reduction solutions
when running XeLL on Intel or non-Intel GPUs" (xell\_developer\_guide\_english.md,
Integration Checklist). On a GPU other than Intel's it lowers the latency only
while XeSS-FG generates -- "application must ensure that XeSS-FG is enabled if
running in cross-vendor mode", "If the condition is not fulfilled then XeLL
will not perform Latency reduction" (Integration Checklist, Cross-vendor
support) -- and while XeSS-FG is held off the brake takes over; Reflex and
Anti-Lag 2 stay off under XeSS-FG's swapchain.
- The latency brake (Brake), on any GPU, where nothing above lowers the latency.
- The measure: from the frame's start on the main thread to the GPU's end of
its Present on the proxy's queue, through a fence of its own, logged every
reportSeconds -- the same on every GPU, so that what lowers it can be told
apart where the vendors' own reports are not there.

Streamline brings its own Reflex with DLSS frame generation (Streamline.h), and
this then stays out of the way. The frame's beginning, its simulation's end and
its first Direct3D call come through the same exports and render event as
Streamline's (ManagedBridge.cpp, KspReflexFrameStart; ReflexFrames.cs), its
Present from the swapchain proxy. As NVIDIA asks, Sleep and the markers go on
every frame whether low latency is on or not -- and as Intel does: "xellSleep
and xellAddMarkerData are always called". XeLL's markers are Reflex's, at the
same points and with the same values (XELL\_SIMULATION\_START 0 to
XELL\_PRESENT\_END 5, as NV\_LATENCY\_MARKER\_TYPE).

### function `redefinition::LowLatency::Get`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L67)

(undocumented)

### struct `redefinition::LowLatency::XellSetup`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L73)

The XeLL context a swapchain proxy made -- null for none -- whether XeSS
frame generation's swapchain is the proxy's, whether XeLL's low latency mode
was set on (always with XeSS-FG), and whether the GPU is Intel's, where XeLL
lowers the latency without XeSS-FG generating.

### field `redefinition::LowLatency::XellSetup::context`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L76)

In the order of the comment above.

### field `redefinition::LowLatency::XellSetup::frameGeneration`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L77)

(with the comment of the run above)

### field `redefinition::LowLatency::XellSetup::lowLatency`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L78)

(with the comment of the run above)

### field `redefinition::LowLatency::XellSetup::intelGpu`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L79)

(with the comment of the run above)

### function `redefinition::LowLatency::Attach(const void * owner ,ID3D11Device * gameDevice ,ID3D12Device * device ,ID3D12CommandQueue * queue ,const LUID & adapter ,bool streamlineReflex ,const XellSetup & xell)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L85)

The swapchain proxy's devices and queue, once its presentation path is
ready, whether DLSS frame generation's Reflex runs on it, and its XeLL. The
context stays the proxy's, which destroys it after Detach.

### function `redefinition::LowLatency::Detach(const void * owner)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L89)

Lets go of the devices, XeLL's context and Anti-Lag 2's, where owner is the one attached; XeLL's
Sleep on the main thread is waited for first.

### function `redefinition::LowLatency::NoteXessGenerating(bool generating)`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L94)

From the present path under XeSS frame generation's swapchain, after each
Present: whether XeSS-FG generates, without which XeLL lowers no latency on
a GPU other than Intel's and the brake takes over.

### function `redefinition::LowLatency::BeginGameFrame(uint32_t streamlineIndex)`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L100)

On the game's main thread where its frame begins, before its input is read:
the brake or Anti-Lag 2's delay, Reflex's or XeLL's Sleep, then SIMULATION\_START, under
the given index -- Streamline's where it gives one -- or one of its own.
Returns the index the game's other calls take, 0 where nothing is tracked.

### function `redefinition::LowLatency::BrakeBeforeFrame`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L103)

Before Streamline's Reflex sleep and everything else of the frame's start: the
brake's sleep, so that Reflex sleeps, and sends its markers, after it.

### function `redefinition::LowLatency::EndGameSimulation(uint32_t frameIndex)`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L105)

On the game's main thread where its simulation ends: SIMULATION\_END and the measure's stamp.

### function `redefinition::LowLatency::OnGameFrameRendered(uint32_t frameIndex)`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L107)

On Unity's render thread before the frame's first Direct3D call.

### function `redefinition::LowLatency::TakeGameFrame`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L110)

On the presenting thread, around the swapchain's Present: the game's frame
rendered last, 0 for none.

### function `redefinition::LowLatency::BeforePresent(uint32_t frameIndex ,IDXGISwapChain * swapChain)`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L113)

Before it: Anti-Lag 2's end of rendering and its data in the swapchain's private data, then
RENDERSUBMIT\_END and PRESENT\_START.

### function `redefinition::LowLatency::AfterPresent(uint32_t frameIndex)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L116)

After it: PRESENT\_END, the measure's fence signalled on the queue for the meter thread, and the
report when it is due.

### function `redefinition::LowLatency::ApplyConfig`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L119)

The modes as the ini asks, again after it changed.

### function `redefinition::LowLatency::Describe(char * buffer ,int size)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L124)

What runs, for the settings row and the log: 1 NVIDIA Reflex through NVAPI,
2 Streamline's Reflex with DLSS frame generation, 3 AMD Anti-Lag 2, 4 Intel
XeLL, 0 none -- the text says why.

### function `redefinition::LowLatency::XellActive`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L130)

Whether XeLL's low latency mode is on, for the present path, which presents
with a sync interval of 1 at most then -- "when VSync is enabled, sync
interval for IDXGISwapChain::Present must always be 1 when Low Latency is
active" -- and for the mod's V-Sync row.

### function `redefinition::LowLatency::Measure(double * median ,double * percentile90)`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L134)

The measure's last report: its median and 90th percentile in milliseconds;
the frames it took, 0 before one.

### function `redefinition::LowLatency::LowLatency`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L138)

Only Get makes it.

### struct `redefinition::LowLatency::Stamps`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L143)

A game frame's times on the CPU, in performance counter ticks: its start on the
main thread, its simulation's end, the render thread's first call, the
Present's start and end.

### field `redefinition::LowLatency::Stamps::start`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L146)

In the order of the comment above.

### field `redefinition::LowLatency::Stamps::simulationEnd`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L147)

(with the comment of the run above)

### field `redefinition::LowLatency::Stamps::rendered`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L148)

(with the comment of the run above)

### field `redefinition::LowLatency::Stamps::presentStart`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L149)

(with the comment of the run above)

### field `redefinition::LowLatency::Stamps::presentEnd`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L150)

(with the comment of the run above)

### struct `redefinition::LowLatency::Pending`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L154)

A Present the meter thread waits for on the GPU.

### field `redefinition::LowLatency::Pending::fenceValue`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L157)

The measure's fence value after it, the frame's start, and its stamps for the stages.

### field `redefinition::LowLatency::Pending::start`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L158)

(with the comment of the run above)

### field `redefinition::LowLatency::Pending::stamps`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L159)

(with the comment of the run above)

### function `redefinition::LowLatency::TrackingLocked`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L162)

(undocumented)

### function `redefinition::LowLatency::XellLocked`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L164)

Whether XeLL's context is attached, which then takes the markers instead of Reflex.

### function `redefinition::LowLatency::XellReducingLocked`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L167)

Whether XeLL lowers the latency now: its low latency mode on, and on a GPU
other than Intel's XeSS-FG generating.

### function `redefinition::LowLatency::ReflexLocked`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L169)

Whether Reflex through NVAPI runs on the attached device.

### function `redefinition::LowLatency::AntiLagLocked`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L171)

Whether Anti-Lag 2 is on, on the device the ini asked for and it was initialised on.

### function `redefinition::LowLatency::MarkerLocked(uint32_t frameIndex ,int marker)`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L174)

One latency marker (NV\_LATENCY\_MARKER\_TYPE) for the frame: XeLL's where it is attached -- only for an
id its sleep was called for -- otherwise Reflex's; the first failure logged.

### function `redefinition::LowLatency::ReportLocked`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L175)

(undocumented)

### function `redefinition::LowLatency::IdLocked(uint32_t frameIndex)`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L177)

The id the frame's markers take: Streamline's index moved by the offset where the frame came with one.

### function `redefinition::LowLatency::Brake`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L178)

(undocumented)

### function `redefinition::LowLatency::NoteHandOverLocked(bool xellReduces)`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L181)

The hand-over between XeLL and the brake as XeSS-FG generates or is held
off on a GPU other than Intel's, in the log at most every kHandOverLogMs.

### function `redefinition::LowLatency::SetText(int kind ,const std string & text ,bool log true)`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L183)

What Describe reports: the kind and its text, logged where it changes and log is set.

### function `redefinition::LowLatency::MeterThread`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L185)

The measure's thread: waits for each pending Present's fence and takes the frame's latency and stages.

### field `redefinition::LowLatency::mutex`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L188)

Guards the state below, except what antiLagMutex, xellMutex and textLock guard.

### field `redefinition::LowLatency::antiLagMutex`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L191)

Anti-Lag 2's contexts, under a lock of their own: their Update sleeps, which
must not hold the others up; Attach and Detach take it inside `mutex`.

### field `redefinition::LowLatency::xellMutex`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L197)

XeLL's context, for the main thread's Sleep under a lock of its own as Anti-Lag
2's: the Sleep waits, and Detach takes it so that the context is not let go
under a call. xell is the same under `mutex`, for the markers.

### field `redefinition::LowLatency::xellSleeping`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L198)

(with the comment of the run above)

### field `redefinition::LowLatency::xell`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L199)

(with the comment of the run above)

### field `redefinition::LowLatency::xellFrameGeneration`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L200)

(with the comment of the run above)

### field `redefinition::LowLatency::xellLowLatency`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L201)

(with the comment of the run above)

### field `redefinition::LowLatency::xellIntel`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L202)

(with the comment of the run above)

### field `redefinition::LowLatency::handOverSeen`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L207)

The hand-over last seen and last logged (-1 none yet), when, and the changes
since.

### field `redefinition::LowLatency::handOverLogged`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L208)

(with the comment of the run above)

### field `redefinition::LowLatency::handOverLoggedAt`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L209)

(with the comment of the run above)

### field `redefinition::LowLatency::handOversUnlogged`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L210)

(with the comment of the run above)

### field `redefinition::LowLatency::kHandOverLogMs`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L211)

(with the comment of the run above)

### field `redefinition::LowLatency::xellSleepFailed`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L213)

Said once; the main thread's, under xellMutex.

### field `redefinition::LowLatency::xellSlept`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L218)

The frame ids XeLL's sleep was called for, by id modulo 64: "xellSleep must be
the first XeLL API function called with a newly assigned frame\_id value", so a
marker for an id without one -- the frames in flight when the context was made,
or after a sleep that failed -- is not sent (MarkerLocked). Said once.

### field `redefinition::LowLatency::xellMarkerDropLogged`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L219)

(with the comment of the run above)

### field `redefinition::LowLatency::owner`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L220)

(with the comment of the run above)

### field `redefinition::LowLatency::device`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L221)

(with the comment of the run above)

### field `redefinition::LowLatency::gameDevice`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L222)

(with the comment of the run above)

### field `redefinition::LowLatency::queue`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L223)

(with the comment of the run above)

### field `redefinition::LowLatency::streamline`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L224)

(with the comment of the run above)

### field `redefinition::LowLatency::reflex`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L225)

(with the comment of the run above)

### field `redefinition::LowLatency::amd`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L226)

(with the comment of the run above)

### field `redefinition::LowLatency::loggedFailure`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L227)

(with the comment of the run above)

### field `redefinition::LowLatency::appliedMode`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L228)

(with the comment of the run above)

### field `redefinition::LowLatency::appliedAntiLag`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L229)

(with the comment of the run above)

### field `redefinition::LowLatency::lastBegun`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L230)

(with the comment of the run above)

### field `redefinition::LowLatency::offset`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L233)

Streamline's index to the id given, and whether the frame begun last came
with one.

### field `redefinition::LowLatency::mapped`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L234)

(with the comment of the run above)

### field `redefinition::LowLatency::presented`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L236)

(with the comment of the run above)

### field `redefinition::LowLatency::lastReport`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L237)

(with the comment of the run above)

### field `redefinition::LowLatency::stamps`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L239)

Each frame's start, by id, for the measure.

### field `redefinition::LowLatency::kLatencyStages`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L243)

The measure's stages of the frames it took, in milliseconds, since the last
report: the simulation, from its end to the Present's start, the Present, the
Present's end to the GPU's, and the render thread's first call to the Present.

### field `redefinition::LowLatency::kLatencyStages(#2)`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L244)

(with the comment of the run above)

### field `redefinition::LowLatency::fence`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L247)

The measure's fence, its waiting thread, and what it measured.

### field `redefinition::LowLatency::fenceValue`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L248)

(with the comment of the run above)

### field `redefinition::LowLatency::pending`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L249)

(with the comment of the run above)

### field `redefinition::LowLatency::measured`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L250)

(with the comment of the run above)

### field `redefinition::LowLatency::lastMedian`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L251)

(with the comment of the run above)

### field `redefinition::LowLatency::lastPercentile90`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L252)

(with the comment of the run above)

### field `redefinition::LowLatency::lastCount`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L253)

(with the comment of the run above)

### field `redefinition::LowLatency::wake`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L254)

(with the comment of the run above)

### field `redefinition::LowLatency::meter`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L255)

(with the comment of the run above)

### field `redefinition::LowLatency::meterStarted`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L256)

(with the comment of the run above)

### field `redefinition::LowLatency::meterEvent`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L257)

(with the comment of the run above)

### field `redefinition::LowLatency::brakeWaitsBefore`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L260)

The brake's state, on the main thread.

### field `redefinition::LowLatency::brakeFrameStart`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L261)

(with the comment of the run above)

### field `redefinition::LowLatency::brake`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L262)

(with the comment of the run above)

### field `redefinition::LowLatency::brakeWaitsKind`

[line 264](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L264)

The waits it counts, as latencyBrakeWaits had them.

### field `redefinition::LowLatency::brakeReport`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L265)

(with the comment of the run above)

### field `redefinition::LowLatency::brakeTimer`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L266)

(with the comment of the run above)

### field `redefinition::LowLatency::textLock`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L270)

(with the comment of the run above)

### field `redefinition::LowLatency::kind`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L271)

(with the comment of the run above)

### field `redefinition::LowLatency::text`

[line 272](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/LowLatency.h#L272)

(with the comment of the run above)

