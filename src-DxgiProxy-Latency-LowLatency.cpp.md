# src/DxgiProxy/Latency/LowLatency.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp)

## struct `redefinition::SleepModeParams`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L32)

Reflex's mode, for NvAPI\_D3D\_SetSleepMode.

### field `redefinition::SleepModeParams::version`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L36)

The version, low latency mode and boost, the frame limit as the shortest frame in microseconds (0
none), and options the proxy leaves at 0.

### field `redefinition::SleepModeParams::lowLatencyMode`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L37)

(with the comment of the run above)

### field `redefinition::SleepModeParams::lowLatencyBoost`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L38)

(with the comment of the run above)

### field `redefinition::SleepModeParams::minimumIntervalUs`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L39)

(with the comment of the run above)

### field `redefinition::SleepModeParams::useMarkersToOptimize`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L40)

(with the comment of the run above)

### field `redefinition::SleepModeParams::useMinQueueTime`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L41)

(with the comment of the run above)

### field `redefinition::SleepModeParams::reserved`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L42)

(with the comment of the run above)

## struct `redefinition::LatencyMarkerParams`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L46)

A latency marker for a frame, for NvAPI\_D3D\_SetLatencyMarker.

### field `redefinition::LatencyMarkerParams::version`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L49)

The version, and the frame id the marker is for.

### field `redefinition::LatencyMarkerParams::frameId`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L50)

(with the comment of the run above)

### field `redefinition::LatencyMarkerParams::markerType`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L51)

NV\_LATENCY\_MARKER\_TYPE

### field `redefinition::LatencyMarkerParams::reserved0`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L52)

(with the comment of the run above)

### field `redefinition::LatencyMarkerParams::reserved`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L53)

(with the comment of the run above)

## struct `redefinition::FrameReport`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L57)

One frame in NVIDIA's latency report.

### field `redefinition::FrameReport::frameId`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L61)

The frame's id, then its stages' times in the driver's units -- which ReportLocked derives from
gpuFrameTimeUs -- and the GPU's times in microseconds.

### field `redefinition::FrameReport::inputSampleTime`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L62)

(with the comment of the run above)

### field `redefinition::FrameReport::simStartTime`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L63)

(with the comment of the run above)

### field `redefinition::FrameReport::simEndTime`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L64)

(with the comment of the run above)

### field `redefinition::FrameReport::renderSubmitStartTime`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L65)

(with the comment of the run above)

### field `redefinition::FrameReport::renderSubmitEndTime`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L66)

(with the comment of the run above)

### field `redefinition::FrameReport::presentStartTime`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L67)

(with the comment of the run above)

### field `redefinition::FrameReport::presentEndTime`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L68)

(with the comment of the run above)

### field `redefinition::FrameReport::driverStartTime`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L69)

(with the comment of the run above)

### field `redefinition::FrameReport::driverEndTime`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L70)

(with the comment of the run above)

### field `redefinition::FrameReport::osRenderQueueStartTime`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L71)

(with the comment of the run above)

### field `redefinition::FrameReport::osRenderQueueEndTime`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L72)

(with the comment of the run above)

### field `redefinition::FrameReport::gpuRenderStartTime`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L73)

(with the comment of the run above)

### field `redefinition::FrameReport::gpuRenderEndTime`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L74)

(with the comment of the run above)

### field `redefinition::FrameReport::gpuActiveRenderTimeUs`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L75)

(with the comment of the run above)

### field `redefinition::FrameReport::gpuFrameTimeUs`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L76)

(with the comment of the run above)

### field `redefinition::FrameReport::cameraConstructedTime`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L77)

(with the comment of the run above)

### field `redefinition::FrameReport::crossAdapterCopyTimeUs`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L78)

(with the comment of the run above)

### field `redefinition::FrameReport::aiFrameTimeUs`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L79)

(with the comment of the run above)

### field `redefinition::FrameReport::reserved`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L80)

(with the comment of the run above)

## struct `redefinition::LatencyResultParams`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L84)

What NvAPI\_D3D\_GetLatency fills: the reports of the last 64 frames.

### field `redefinition::LatencyResultParams::version`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L87)

The version, then the last 64 frames' reports.

### field `redefinition::LatencyResultParams::frameReport`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L88)

(with the comment of the run above)

### field `redefinition::LatencyResultParams::reserved`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L89)

(with the comment of the run above)

## struct `redefinition::AntiLag2Data`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L155)

The private data's layout under kAntiLag2Data.

### field `redefinition::AntiLag2Data::context`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L158)

Anti-Lag 2's Direct3D 12 context, and whether it is on there.

### field `redefinition::AntiLag2Data::enabled`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L159)

(with the comment of the run above)

### variable `redefinition::kSetSleepMode`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L26)

Declared from NVIDIA's NVAPI headers (MIT; nvapi.h and nvapi\_interface.h,
github.com/NVIDIA/nvapi): the functions' ids for nvapi\_QueryInterface and
the structures. NvBool is NvU8.

### variable `redefinition::kSleep`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L27)

(with the comment of the run above)

### variable `redefinition::kSetLatencyMarker`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L28)

(with the comment of the run above)

### variable `redefinition::kGetLatency`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L29)

(with the comment of the run above)

### variable `redefinition::kSimulationStart`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L94)

NV\_LATENCY\_MARKER\_TYPE.

### variable `redefinition::kSimulationEnd`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L95)

(with the comment of the run above)

### variable `redefinition::kRenderSubmitStart`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L96)

(with the comment of the run above)

### variable `redefinition::kRenderSubmitEnd`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L97)

(with the comment of the run above)

### variable `redefinition::kPresentStart`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L98)

(with the comment of the run above)

### variable `redefinition::kPresentEnd`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L99)

(with the comment of the run above)

### function `redefinition::Version(size_t size ,uint32_t version)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L102)

A structure's version as NVAPI asks for it: its size, and the version above bit 16.

### type `redefinition::SetSleepModeFn`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L108)

The four functions' signatures; each returns an NvAPI\_Status, 0 for NVAPI\_OK.

### type `redefinition::SleepFn`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L109)

(with the comment of the run above)

### type `redefinition::SetLatencyMarkerFn`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L110)

(with the comment of the run above)

### type `redefinition::GetLatencyFn`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L111)

(with the comment of the run above)

### function `redefinition::SetSleepMode`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L114)

NvAPI\_D3D\_SetSleepMode, looked up once; null where NVAPI lacks it.

### function `redefinition::SleepCall`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L121)

NvAPI\_D3D\_Sleep, looked up once; null where NVAPI lacks it.

### function `redefinition::GetLatency`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L128)

NvAPI\_D3D\_GetLatency, looked up once; null where NVAPI lacks it.

### function `redefinition::SetLatencyMarker`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L135)

NvAPI\_D3D\_SetLatencyMarker, looked up once; null where NVAPI lacks it.

### variable `redefinition::g_antiLag12`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L143)

Anti-Lag 2's contexts, "persistent ... initialized with = {}", one per device
it can be given; under LowLatency's antiLagMutex.

### variable `redefinition::g_antiLag11`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L144)

(with the comment of the run above)

### variable `redefinition::g_antiLag12Ready`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L145)

(with the comment of the run above)

### variable `redefinition::g_antiLag11Ready`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L146)

(with the comment of the run above)

### variable `redefinition::kAntiLag2Data`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L153)

The GUID of the private data that tells Anti-Lag 2 which presented frames are
interpolated, with FSR 3.1.1 and later. The SDK's README says "you will need to poke some
data into the DXGI swapchain's private data each frame using a specific struct format
using a specific GUID" (FSR 3 Frame Generation Support).
{5083ae5b-8070-4fca-8ee5-3582dd367d13}

### function `redefinition::Frequency`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L163)

The performance counter's ticks per second, asked once.

### function `redefinition::Now`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L175)

The performance counter now, in its ticks.

### function `redefinition::LowLatency::Get`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L185)

Never destroyed, like the other singletons: at process exit the device may be
gone.

### function `redefinition::LowLatency::SetText(int newKind ,const std string & newText ,bool log)`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L192)

What Describe reports, under textLock; logged where it changed and log is set.

### function `redefinition::LowLatency::Attach(const void * newOwner ,ID3D11Device * newGameDevice ,ID3D12Device * newDevice ,ID3D12CommandQueue * newQueue ,const LUID & adapter ,bool streamlineReflex ,const XellSetup & setup)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L205)

(documented at its other declaration)

### function `redefinition::LowLatency::Detach(const void * caller)`

[line 299](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L299)

Everything let go, the main thread's XeLL Sleep waited out first.

### function `redefinition::LowLatency::TrackingLocked`

[line 344](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L344)

The game's frames are followed, and measured, on every swapchain through the
proxy, DLSS frame generation's included; what lowers the latency stays out of
the way of Streamline's Reflex.

### function `redefinition::LowLatency::XellLocked`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L350)

Whether XeLL's context is attached, which then takes the markers instead of Reflex.

### function `redefinition::LowLatency::XellReducingLocked`

[line 360](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L360)

"XeLL requires XeSS-FG to be supported on the device in order to perform latency
reduction. Application must ensure that on non-Intel GPUs XeSS-FG context is
created and interpolation is enabled. If the condition is not fulfilled then XeLL
will not perform Latency reduction" (xell\_developer\_guide\_english.md,
Cross-vendor support).

### function `redefinition::LowLatency::NoteHandOverLocked(bool xellReduces)`

[line 365](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L365)

(documented at its other declaration)

### function `redefinition::LowLatency::ReflexLocked`

[line 397](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L397)

Whether Reflex through NVAPI runs on the attached device.

### function `redefinition::LowLatency::AntiLagLocked`

[line 403](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L403)

Whether Anti-Lag 2 is on, on the device it was initialised on.

### function `redefinition::LowLatency::ApplyConfig`

[line 408](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L408)

(documented at its other declaration)

### function `redefinition::LowLatency::MarkerLocked(uint32_t frameIndex ,int marker)`

[line 489](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L489)

XeLL's marker where it is attached, otherwise Reflex's; the first failure logged.

### function `redefinition::LowLatency::Brake`

[line 536](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L536)

The latency brake. Where the GPU holds the frames back, Unity's render thread waits in the
proxy for a raytracing slot, a frame's allocator, and with latencyBrakeWaits=1 the Present.
That happens after the frame's simulation has already read its input. The brake sleeps that
long before the simulation instead, less latencyBrakeTargetMs. It is an integrating
controller on the waits the last frame met, so the GPU is still fed in time.

### function `redefinition::LowLatency::BrakeBeforeFrame`

[line 610](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L610)

The nvapi.h header says "It is recommended to call this function at the very start of each
frame (e.g. before input sampling) ... it must be called exactly once on each frame". It
continues "SIMULATION\_START must be the first marker sent in a frame, after the previous
frame's Sleep call". Anti-Lag 2's README places its Update "just before the game polls for
input". The sleeps are taken outside the lock, on references of their own.

### function `redefinition::LowLatency::BeginGameFrame(uint32_t streamlineIndex)`

[line 616](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L616)

(documented at its other declaration)

### function `redefinition::LowLatency::IdLocked(uint32_t frameIndex)`

[line 686](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L686)

Streamline's index moved by the offset where the frame came with one.

### function `redefinition::LowLatency::EndGameSimulation(uint32_t frameIndex)`

[line 692](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L692)

SIMULATION\_END and the measure's stamp for the frame.

### function `redefinition::LowLatency::OnGameFrameRendered(uint32_t frameIndex)`

[line 704](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L704)

"RENDERSUBMIT\_START should come before any Direct3D calls are made for the
given frame" (nvapi.h).

### function `redefinition::LowLatency::TakeGameFrame`

[line 715](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L715)

(documented at its other declaration)

### function `redefinition::LowLatency::BeforePresent(uint32_t frameIndex ,IDXGISwapChain * swapChain)`

[line 729](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L729)

The nvapi.h header says "RENDERSUBMIT\_END should come before calling Present. PRESENT\_START
and END should wrap the Present call". Anti-Lag 2's MarkEndOfFrameRendering comes "once the
game's main rendering workload has been submitted ... before the FSR 3 Present call". Its
data goes in the swapchain's private data.

### function `redefinition::LowLatency::AfterPresent(uint32_t frameIndex)`

[line 753](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L753)

PRESENT\_END, then the measure's fence for the meter thread and the report when it is due.

### function `redefinition::LowLatency::MeterThread`

[line 773](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L773)

Waits, outside the lock, for each pending Present's fence and takes its latency and stages.

### function `redefinition::LowLatency::ReportLocked`

[line 819](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L819)

Every reportSeconds: the measure, on every GPU, and with Reflex the driver's own
report of the last 64 frames (NvAPI\_D3D\_GetLatency) with the frame's stages. The
driver's timestamps' unit is not stated in nvapi.h; it is taken from the same
report, where the GPU's frame time is given in microseconds as well.

### function `redefinition::LowLatency::Measure(double * median ,double * percentile90)`

[line 937](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L937)

(documented at its other declaration)

### function `redefinition::LowLatency::Describe(char * buffer ,int size)`

[line 947](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LowLatency.cpp#L947)

(documented at its other declaration)

