# src/DxgiProxy/Config.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h)

### struct `redefinition::ProxyConfig`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L16)

Every setting of the ini's [Proxy] section, with its default.

### field `redefinition::ProxyConfig::enabled`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L24)

false makes every export a pure pass-through to the system dxgi.dll,
exactly as if this file were not there.

Read once at load: a swapchain cannot be swapped underneath a running
game, and this switch exists so a broken proxy still leaves a game
that starts.

### field `redefinition::ProxyConfig::allowTearing`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L29)

The D3D12 swapchain made with ALLOW\_TEARING, so a Present without V-Sync
is shown at once, as KSP asks: its flags already carry it, and this adds
it where they do not. Read once at load, like enabled.

### field `redefinition::ProxyConfig::measureOnly`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L34)

Wrap the swapchain Unity asked for and only measure it, presenting
through the original D3D11 path. The baseline is taken this way: the
same timing code on both sides of the comparison.

### field `redefinition::ProxyConfig::frameGeneration`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L41)

Frame generation: the swapchain made through Streamline, Intel's XeSS-FG
or FidelityFX (frameGenerationTechnique) instead of DXGI directly. Off,
the swapchain is Streamline's only for DLSS Ray Reconstruction. Read once
at creation, for the same reason as enabled. On by default: the player
package ships AMD's runtime (Config.cpp).

### field `redefinition::ProxyConfig::frameGenerationTechnique`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L52)

Which frame generation the swapchain is made for (kFgTechnique\*), taken when
the swapchain is created, like the folders: which swapchain presents is
decided once per swapchain.
auto: DLSS-G where NVIDIA's Streamline 2.14.16 is there and the GPU runs it
(Streamline.h), XeSS-FG on an Intel GPU where the player's libxess\_fg.dll
and libxell.dll are there (XessFg.h), FSR's otherwise. dlss and xess ask for
theirs on any GPU that runs it -- XeSS-FG on "any non-Intel GPU supporting
Shader Model 6.4" (xess\_fg\_developer\_guide\_english.md, Requirements) -- and
FSR's where it does not; fsr asks for FSR's always.

### field `redefinition::ProxyConfig::rrPath`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L62)

How DLSS Ray Reconstruction runs (kRrPath\*), taken when the swapchain is
created, like frameGenerationTechnique. auto: through Streamline where its
swapchain presents -- DLSS-G, or frame generation off -- and through NGX
directly on the proxy's Direct3D 12 device otherwise, beside FSR's or
XeSS's frame generation (DlssRayReconstruction.h). streamline: through
Streamline only, none beside FSR's or XeSS's frame generation. ngx: through
NGX only; with frame generation off the swapchain is then not Streamline's,
and under DLSS-G, whose Streamline holds NGX on the device, none.

### field `redefinition::ProxyConfig::hudLessColour`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L74)

Keep the UI out of the interpolated frames by handing FSR a HUD-less
snapshot: the backbuffer copied after the last scene camera and before
the first UI camera, so it differs from the presented frame in the UI
and nowhere else -- which is what FSR's UI detection needs. Off, the UI
is interpolated with the scene and smears with it.

### field `redefinition::ProxyConfig::fgDepthInverted`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L88)

Tell FSR the depth buffer runs [1..0], which Unity's on Direct3D
does (SystemInfo.usesReversedZBuffer). The bundled upscaler sets the
same flag for itself (Fsr3Upscaler.cs, CreateContext).

Swapping near and far does not express the same: FSR's own source takes
min(near, far) and max(near, far) -- "make sure it has no impact if
near and far plane values are swapped in dispatch params, the flags
'inverted' and 'infinite' will decide what transform to use" -- so
the flag is the only thing that decides, and without it FSR reads the
nearest geometry as the farthest: the vessel smears outward into the
world. Changing this rebuilds the context. XeSS-FG takes it as
XEFG\_SWAPCHAIN\_INIT\_FLAG\_INVERTED\_DEPTH when its swapchain is made.

### field `redefinition::ProxyConfig::fgNegateMotionScale`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L92)

Negate the motion vector scale. Unity's vectors point opposite to
FSR's and the upscaler already compensates, so this is normally off.

### field `redefinition::ProxyConfig::fgFlipInputs`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L103)

Flip depth and motion vectors vertically before handing them to FSR.

Unity renders into RenderTextures upside down on Direct3D (its own
documentation), and depthCopy and motionVectors are Blits from one
RenderTexture into another, which keeps that. The backbuffer FSR
interpolates is not upside down: in flight the top tenth of the depth
texture reads nearer than the bottom tenth while the top of the
presented frame is sky. The log's motion vector check tries both
orientations and both signs and reports the error of each.

### field `redefinition::ProxyConfig::fgFlipHudLess`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L109)

The HUD-less copy is a Blit \*from the screen\* into a RenderTexture,
and there Unity compensates: in flight the copy differs from the
presented frame by 15.8 % direct, the UI, and by 99.9 % mirrored. So it
is not flipped; the HUD-less check measures both orientations.

### field `redefinition::ProxyConfig::fgCameraBasis`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L114)

Pass the camera position and basis vectors to FSR's frame generation,
whose API documents them as required. Off, they are zero. DLSS frame
generation always gets them.

### field `redefinition::ProxyConfig::fgVSync`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L128)

Force VSync for as long as FSR frame generation is switched on and has a
context (PacedByVSyncLocked), not only on the frames it interpolates,
whatever the game asked for: a sync interval of 0 becomes 1, a higher one
the game asks for stays. Off by default: KSP's own V-Sync setting applies. AMD's
swapchain derives its pacing from the sync interval of the game's
Present -- with VSync it "will slow down the application to half refresh
rate, so every interpolated and real frame gets displayed for one
refresh"; without it, in a window, "not all frames generated will get
displayed". With G-Sync or FreeSync as well: AMD, "within half the VRR
window supported by the monitor ... enabling VSync will result in optimal
pacing", and in full screen without VSync "Tearing artifacts may appear
even with VRR enabled" (frame-interpolation-swap-chain.md).

### field `redefinition::ProxyConfig::fgHalfRefreshLimit`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L149)

While frame generation generates and a frame is presented without
VSync, hold the rendered rate slightly below half the monitor's
refresh rate. AMD: "The application should ensure that the rendered
frame rate is slightly below half the desired output frame rate"; and
for windowed mode, where nothing tears, "generating more frames than
can get presented is a waste of resources, so it is recommended to cap
the frame rate to half the monitor refresh rate". In full screen it
keeps real and generated frames inside a VRR window, but frames can
still tear without VSync (frame-interpolation-swap-chain.md). Off by
default. KSP's own frame limit is Unity's software timer (33/58 ms
measured around a cap of 30).

Under XeSS-FG the limit is XeLL's, the presented frames slightly below the
refresh rate: "FPS Cap is controlled via xellSetSleepMode API when Low
Latency mode is active", "XeLL will limit the frame rate to half of the
target ensuring that the total count of presented frames (both generated
and rendered) matches the requested FPS" (xell\_developer\_guide\_english.md,
Integration Checklist, XeSS-FG Support). Taken when the swapchain is made,
with XeLL's mode.

### field `redefinition::ProxyConfig::fgAsyncWorkloads`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L160)

Frame generation's optical flow and interpolation on a compute queue of
FSR's swapchain instead of the game's queue. AMD: with it "the Optical
Flow and Frame Generation workloads will run on an asynchronous compute
queue and overlap with workloads of the next frame on the main game
graphics queue. This can improve performance depending on the GPU and
workloads"; without it, "a lower memory overhead", and "It is strongly
advised to profile" (frame-interpolation-api.md). Off by default for
that reason. The inputs are kept in two copies in turn, as AMD then
requires (FrameGeneration.h). Changing this rebuilds the context.

### field `redefinition::ProxyConfig::fgObjectSeparationMetres`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L168)

DLSS frame generation's minimum depth difference between two objects, in
metres (FrameGenerationDlss.cpp). Streamline takes it in linear depth,
1 / depth with inverted depth, which is about the distance over the near
plane; its default of 40 is 8.4 m at KSP's near plane in flight, 0.21 m
(FlightCamera, decompiled). 0 keeps Streamline's default. On the runway,
1 m and the default made no measurable difference.

### field `redefinition::ProxyConfig::dlssgMode`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L176)

DLSS-G's mode (kDlssgMode\*, FrameGenerationDlss.cpp). on: a fixed multiplier,
as many generated frames as the display and the GPU allow. dynamic: Dynamic
Multi Frame Generation, DLSSGMode::eDynamic -- Streamline "automatically adjusts
the number of generated frames to align the output frame rate with the display's
refresh rate or a user-defined target" (ProgrammingGuideDLSS\_G.md 6.3), where
DLSSGState::bIsDynamicMFGSupported says it runs; the fixed multiplier where not.

### field `redefinition::ProxyConfig::dlssgFrames`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L182)

The generated frames DLSS-G is asked for per rendered frame, 1 for 2x and so on, where
the mod has not asked for a multiplier itself (KspFgSetMultiplier); 0 = as many as
the GPU, the package's MaxGeneratedFrames and the display allow. At most what
DLSSGState::numFramesToGenerateMax says.

### field `redefinition::ProxyConfig::dlssgDynamicTargetFps`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L186)

Dynamic Multi Frame Generation's target output frame rate, in frames a second;
0 targets the monitor's refresh rate. Streamline ignores it under V-Sync.

### field `redefinition::ProxyConfig::dlssgUiRecomposition`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L194)

DLSS-G's UI plane (FrameGenerationUi.cpp). KSP draws its HUD straight onto the
backbuffer, so there is a HUD-less colour and no UI plane of the game's own. 1 = the
proxy makes the plane from the HUD-less copy and the presented frame -- the pixels
that differ are the UI -- tags it as UI colour and alpha, and turns user interface
recomposition on (DLSSGOptions::enableUserInterfaceRecomposition), so that the scene
is interpolated and the UI laid over it after. 0 = the HUD-less colour alone.

### field `redefinition::ProxyConfig::dlssgUiAlpha`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L198)

How the plane's alpha is found where the two differ: kDlssgUiAlphaBinary, 1 and the
presented colour; kDlssgUiAlphaMinimal, the least alpha that reproduces the
presented frame over the HUD-less one.

### field `redefinition::ProxyConfig::dlssgUiThreshold`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L200)

The greatest difference, in levels of 255, that is still no UI.

### field `redefinition::ProxyConfig::fgPacingSafetyMarginMs`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L205)

Frame pacing. FSR's swapchain owns the timing of generated frames, and
these are its documented defaults. Hybrid spin, which AMD's header calls
"Less precise, but power saving", is a setting.

### field `redefinition::ProxyConfig::fgPacingVarianceFactor`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L206)

(with the comment of the run above)

### field `redefinition::ProxyConfig::fgPacingHybridSpin`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L207)

(with the comment of the run above)

### field `redefinition::ProxyConfig::fgPacingHybridSpinTime`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L208)

(with the comment of the run above)

### field `redefinition::ProxyConfig::fgPacingWaitOnFence`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L209)

(with the comment of the run above)

### field `redefinition::ProxyConfig::fgMinimumFps`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L220)

The rendered frame rate, averaged over two seconds, below which frame
generation stays off -- below nine tenths of it, until above nineteen
twentieths again (FrameGeneration::NoteFrameRateLocked): AMD's "it may be
preferable to ... [disable] FSR Frame Generation ... if the frame rate
consistently drops below that threshold", with the hysteresis AMD describes
(frame-interpolation-swap-chain.md, Minimum Framerate). -1: the rate FSR's
provider was designed for (60 for 3.1, 30 for 4), 30 for DLSS-G, for which
NVIDIA names none, 40 for XeSS-FG, Intel's "40 FPS minimum"
(xess\_fg\_developer\_guide\_english.md, Introduction); 0: never off for this.

### field `redefinition::ProxyConfig::lowLatency`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L229)

NVIDIA Reflex's low latency mode where Streamline's does not run
(LowLatency.h): frame generation off, FSR's, Ray Reconstruction alone. Live.
Intel XeLL's on an Intel GPU without XeSS-FG, set when the swapchain is made:
XeLL asks that "any GPU activity is finished before xellSetSleepMode is
called" (xell\_developer\_guide\_english.md, Integration Checklist). With
XeSS-FG, XeLL's is always on: "XeLL must be enabled before enabling frame
generation".

### field `redefinition::ProxyConfig::xell`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L236)

Intel XeLL on an Intel GPU where XeSS-FG does not run: made, its mode as
lowLatency says, or not made at all -- "The application can disable XeLL
when frame generation is disabled" (xess\_fg\_developer\_guide\_english.md,
Connect with XeLL) -- so the latency brake runs as on any other GPU. XeSS-FG
makes its own always: "XeSS-FG requires a working XeLL integration on all
GPUs". Read when the swapchain is made.

### field `redefinition::ProxyConfig::xellLowLatencyBoost`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L239)

XeLL's bLowLatencyBoost, where it lowers the latency: "Boost is not supported
as of now" (xell.h). Read when the swapchain is made, with XeLL's mode.

### field `redefinition::ProxyConfig::latencyBrake`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L242)

The latency brake (LowLatency::Brake), and the waits in the proxy it leaves
per frame, in milliseconds. Live.

### field `redefinition::ProxyConfig::antiLag2`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L245)

AMD Anti-Lag 2 (LowLatency.h): 12 on the proxy's Direct3D 12 device, 11 on
Unity's Direct3D 11 device, 0 off. Live.

### field `redefinition::ProxyConfig::latencyBrakeTargetMs`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L246)

(with the comment of the run above)

### field `redefinition::ProxyConfig::latencyBrakeWaits`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L249)

Which waits the brake counts: 1 the proxy's and the Present, 2 the proxy's
alone (a raytracing slot, a frame's allocator). Live.

### field `redefinition::ProxyConfig::latencyBrakeWithDlssg`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L252)

The brake under DLSS frame generation as well, before Streamline's Reflex sleep.
Live.

### field `redefinition::ProxyConfig::reportSeconds`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L254)

Seconds between frame time reports in the log.

### field `redefinition::ProxyConfig::logInputsSeconds`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L258)

Log every value handed to FSR, this often in seconds. Zero switches it
off.

### field `redefinition::ProxyConfig::vendorDiagnostics`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L263)

AMD's debug checker on frame generation and the upscaler ("validate
application supplied inputs", frame-interpolation-api.md, Debug Checker),
its messages into the log. For development.

### field `redefinition::ProxyConfig::streamlineImgui`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L271)

Streamline's ImGUI plugin loaded, which NVIDIA's development DLLs show
("Use the sl.imgui plugin to validate that inputs ... are correct",
ProgrammingGuideDLSS\_G.md 15.0). For development: with it the GPU device
was removed four seconds after the first frame, while KSP loaded. With
NVIDIA's development DLLs in streamlineDirectory and dlssDirectory, DLSS-G's
and DLSS's debug visualizations answer their hotkeys without it.

### field `redefinition::ProxyConfig::fgShowOnlyGenerated`

[line 278](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L278)

DLSS-G presents only the frames it generates (DLSSGFlags::
eShowOnlyInterpolatedFrame), XeSS-FG likewise
(XEFG\_SWAPCHAIN\_DEBUG\_FEATURE\_SHOW\_ONLY\_INTERPOLATION, "called at any time
between context creation and destruction"): what interpolation makes,
apart from the rendered frames.

### field `redefinition::ProxyConfig::xessFgUiComposition`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L286)

XeSS-FG's UI composition: off, its default, the UI is interpolated with the
scene -- "Interpolation (default, recommended): rely on the frame generation
model to interpolate the UI"; on, it is composed onto the generated frames
from the HUD-less copy and the backbuffer, the mode chosen "automatically ...
based on the resources tagged by the application"
(xess\_fg\_developer\_guide\_english.md, UI Handling). Live.

### field `redefinition::ProxyConfig::xessFgUiMode`

[line 293](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L293)

XeSS-FG's UI mode, which its composition takes: kXessUiMode\*, as
xefg\_swapchain\_ui\_mode\_t numbers them -- AUTO, "Determine UI composition mode
automatically, based on provided inputs: hudless color and UI texture", the
default. An init parameter (xefg\_swapchain\_d3d12\_init\_params\_t::uiMode): read
when the swapchain is made. The proxy tags no UI texture.

### field `redefinition::ProxyConfig::xessFgFrames`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L303)

Frames XeSS-FG generates per rendered frame, 1 by default: "On non-Intel GPUs
the maximum number of generated frames is one" (xess\_fg\_developer\_guide\_english.md,
Requirements), and on Intel's as many as the swapchain says it supports
(xefgSwapChainGetProperties). The most is set when the swapchain is made --
"The maximum number of generated frames is set during the proxy swap chain
initialization and cannot be updated" -- and fewer live within it
(xefgSwapChainSetNumInterpolatedFrames, Controlling the Number of Generated
Frames).

### field `redefinition::ProxyConfig::xessFgSceneChangeThreshold`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L309)

XeSS-FG's scene change detection, 0 to 1: "A higher threshold value increases
the algorithm's sensitivity, causing it to more readily identify scene changes
and disable interpolation ... Default value is 0.7"
(xefgSwapChainSetSceneChangeThreshold, xefg\_swapchain.h). Live.

### field `redefinition::ProxyConfig::xessFgTagInterpolatedFrames`

[line 317](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L317)

XeSS-FG's debug features, for development, off by default and live: "called at
any time between context creation and destruction" (Debug Features).
XEFG\_SWAPCHAIN\_DEBUG\_FEATURE\_TAG\_INTERPOLATED\_FRAMES, "show purple boxes and
vertical lines on the interpolated frame", and
XEFG\_SWAPCHAIN\_DEBUG\_FEATURE\_PRESENT\_FAILED\_INTERPOLATION, "show black frame if
the interpolation failed, otherwise show the current back buffer".

### field `redefinition::ProxyConfig::xessFgPresentFailedInterpolation`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L318)

(with the comment of the run above)

### field `redefinition::ProxyConfig::xessFgOwnWaitable`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L329)

XeSS-FG's robustness switches (FrameGenerationXess.cpp, SwapChainProxyXess.cpp),
each the variant of a behaviour OptiScaler's XeSS-FG integration (GPL-3.0) chose
differently.

xessFgOwnWaitable: which frame latency waitable object KSP gets when it asks for
one. -1 auto and 1: a semaphore of the proxy's, released after each game Present, which
never holds the game back (OptiScaler's "swapchain waitable object simulation",
made for Unity games that stuck while loading -- KSP does with XeSS-FG's own
handle); 0: XeSS-FG's swapchain's own. Read when the swapchain is made.

### field `redefinition::ProxyConfig::xessFgGraceFrames`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L338)

xessFgGraceFrames: the game's frames in a row without inputs (no packet, no
depth or motion vectors for the Present, constants XeSS-FG would refuse) that
XeSS-FG stays on for before it is switched off. A switch off marks the input
history for cleanup, and the frames after it come with
XEFG\_SWAPCHAIN\_RESULT\_WARNING\_TOO\_FEW\_FRAMES ("frame generation will take an
extra frame to activate", xess\_fg\_developer\_guide\_english.md, Frame Constants); a
frame without inputs is otherwise only presented without generated frames. 0: off
at the first. Live.

### field `redefinition::ProxyConfig::xessFgBadConstants`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L346)

xessFgBadConstants: what a frame's constants that XeSS-FG would refuse -- a
motion vector scale of 0 or not a number, a projection from a near plane, far
plane or field of view that is not a positive number -- get. skip: the frame is
handed no inputs and counts against xessFgGraceFrames, nothing locks XeSS-FG out;
fix: a scale of 0 or not a number becomes 1 (OptiScaler's), a projection that is
wrong still skips; pass: handed over as they are, XeSS-FG's refusal switches it
off for two seconds. Live.

### field `redefinition::ProxyConfig::xessFgAllowOld`

[line 352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L352)

xessFgAllowOld: use a libxess\_fg.dll older than 1.2.2 (XeSS SDK 2.1.1). The
proxy tags resources without a command list and with the validity until the next
Present, which those versions refuse (OptiScaler: "XeFG docs lie and cmd list is
technically required", Intel's issues 45, 47, 48 and 50): refused with a line in
the log, FSR's frame generation instead. Read when the swapchain is made.

### field `redefinition::ProxyConfig::xessFgResetOnChange`

[line 357](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L357)

xessFgResetOnChange: XeSS-FG off for one Present and on again when the UI
composition, the generated frames or the sync interval change while it
generates (OptiScaler: "To prevent XeLL issues", "Workaround for wrong frame
limit"). Intel allows all three at any time. Live.

### field `redefinition::ProxyConfig::xessFgResetDebounce`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L361)

xessFgResetDebounce: a reset (resetHistory) within this many Presents of the
last one handed over is dropped (OptiScaler: 3, "suppress redundant optical flow
purging"). 0: every reset is handed over. Live.

### field `redefinition::ProxyConfig::xellLimitLive`

[line 366](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L366)

xellLimitLive: XeLL's frame limit (fgHalfRefreshLimit) follows later changes of
that setting and of the monitor's refresh rate: xellSetSleepMode again only when
the mode differs, once the GPU is idle. false: set once when the swapchain is
made. Live.

### field `redefinition::ProxyConfig::rtOwnQueue`

[line 372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L372)

The raytracing and Ray Reconstruction on a Direct3D 12 queue of their own
instead of the swapchain's, where the present and frame generation run: their
work does not wait behind frame generation's (Raytracing::Attach). Read when a
swapchain is created.

### field `redefinition::ProxyConfig::rtCutoutTest`

[line 378](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L378)

For measuring, 0 by default: what the cut-out surfaces' tests cost the rays.
1 decides their hits without reading their textures, 2 takes every surface as
opaque (RtContract.h, RT\_FLAG\_CUTOUT\_PLAIN and RT\_FLAG\_CUTOUT\_OPAQUE). The
picture is wrong with either. Re-read while the game runs.

### field `redefinition::ProxyConfig::rtOpacityMicromaps`

[line 392](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L392)

Opacity Micromaps for the cut-out surfaces (grass, ferns), NVIDIA's only
(RaytracingOmm.cpp), 0 by default. 1 bakes each cut-out mesh's triangles into micromaps
from its texture coordinates and the material texture's coverage, and builds its
structure with them through NVAPI: a ray skips the transparent parts of a blade and
stops at the opaque ones without the passes' test, which is left to the parts that
are partly covered. The picture stays the same. The Ada generation traces them in
hardware; Ampere resolves them in software, "emulation may still produce a speedup"
(NVIDIA). A driver without the capability and any other GPU trace as with 0, with
a line in the log; the passes' pipelines are made with micromap support from the
time it is on, which costs the other traces "a small penalty on traversal
performance overall" (nvapi.h). Switched live without building a structure again,
by the instances' flags; the first 1 of a session makes the pipelines again.

### field `redefinition::ProxyConfig::rtOmmMaxSubdivision`

[line 396](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L396)

The finest subdivision a micromap gets, 2 to 8: a triangle gets about one
micro-triangle to a texel of the 64 x 64 coverage texture, 4^level of them at most;
a micromap of level 6 is 1 KB. Read when a mesh is baked.

### field `redefinition::ProxyConfig::rtSunUnfiltered`

[line 401](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L401)

For measuring, false by default: the sun's visibility as its pass traced it, one
ray a pixel, past the denoiser, which then filters the other signals only. The
picture is noisy with it. Re-read while the game runs.

### field `redefinition::ProxyConfig::rtSunAtrousSteps`

[line 410](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L410)

How many of the denoiser's five à-trous steps filter the sun's visibility, and
the longest history, in frames (1 to 32), its temporal pass keeps of it. The rays
draw the shadows of the blades of grass, which the other signals' 5 steps and 32
frames smoothed away; 0 and 4 keep them (at the launch pad, 2026-10-19: the lawn's
structure against a 9x9 mean 6.3, 5.5 without the raytracing, 5.1 with 5 and 32;
its pixel noise 4.9, 4.3 and 4.2; the pad's the same). Re-read while the game
runs.

### field `redefinition::ProxyConfig::rtSunHistory`

[line 411](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L411)

(with the comment of the run above)

### field `redefinition::ProxyConfig::rtFoliageTransmission`

[line 417](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L417)

What of the sun's light a cut-out surface -- grass, ferns -- lets through to
what lies behind it, 0 to 1 (RtCommon.hlsli, SunUnoccluded): a blade is thin and
lets part of it through, as Parallax's own subsurface scattering shades it. Re-read
while the game runs.

### field `redefinition::ProxyConfig::rtRadianceCache`

[line 430](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L430)

The world-space radiance cache of the raytraced indirect light (RaytracingCache.cpp,
RaytracingShaders/RadianceCache.hlsli): the diffuse light's and the reflections'
paths end at a hit in the cache's value there, where it holds enough samples,
instead of tracing on, and write what they trace into it. Off by default. Its table
has 2^rtRadianceCacheEntries entries of 44 bytes (16 to 22); its cells are
rtRadianceCacheCellPixels pixels across at their distance, never smaller than
rtRadianceCacheMinCell metres (taken down to a power of two); a cell keeps at most
rtRadianceCacheSamples samples' weight and goes when no ray used it for
rtRadianceCacheMaxAge frames. rtRadianceCacheDebug 1 shows the cache's value where
the diffuse light was, 2 its cells in colours of their own. All re-read while the
game runs.

### field `redefinition::ProxyConfig::rtRadianceCacheEntries`

[line 431](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L431)

(with the comment of the run above)

### field `redefinition::ProxyConfig::rtRadianceCacheCellPixels`

[line 432](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L432)

(with the comment of the run above)

### field `redefinition::ProxyConfig::rtRadianceCacheMinCell`

[line 433](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L433)

(with the comment of the run above)

### field `redefinition::ProxyConfig::rtRadianceCacheSamples`

[line 434](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L434)

(with the comment of the run above)

### field `redefinition::ProxyConfig::rtRadianceCacheMaxAge`

[line 435](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L435)

(with the comment of the run above)

### field `redefinition::ProxyConfig::rtRadianceCacheDebug`

[line 436](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L436)

(with the comment of the run above)

### field `redefinition::ProxyConfig::rtBlasBatch`

[line 454](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L454)

How the meshes' acceleration structures are built (RaytracingScene.cpp,
BuildMeshesLocked), after NVIDIA's "Best Practices for Using NVIDIA RTX Ray
Tracing (Updated)" and the DXR spec (DirectX-Specs, Raytracing.md). Each for the
structures built after it changes; re-read while the game runs. The raytracing
harness's vessel (RTX A4500, 2026-10-20): 150 parts of 54 272 triangles, as a
flight's first frames hand them over, and 600 of 244 404 at once; the slowest
frame's GPU time to its meshes built and the CPU's recording them. Mesh by mesh in
buffers of their own, as before, 21.6 and 172 ms, 87 and 715 ms; the picture the
same in every variant.

rtBlasBatch: a frame's copies first, one barrier, then all its builds back to
back, one UAV barrier before the scene's structure -- "Do not place resource
barriers between consecutive calls ... All BLAS build calls need unique scratch
memory to allow execution without barriers ... you can have a single global UAV
barrier before TLAS build". false: copy, barrier and build mesh by mesh. Batched
alone: 0.58 and 1.73 ms of the GPU, the CPU's time as before.

### field `redefinition::ProxyConfig::rtBlasPool`

[line 462](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L462)

rtBlasPool: the structures, the geometry, the scratch and the uploads in ranges
of a few large buffers -- "many BLASes can be stored in a single buffer by
manually suballocating sections from the buffer ... the suballocations only have
to follow 256-byte alignment". false: buffers of their own per mesh. Pooled
alone: 1.4 and 5.8 ms of the CPU, the GPU's time as before; with rtBlasBatch
0.55 and 1.67 ms of the GPU, 1.1 and 4.7 of the CPU, the geometry 2.0 MB for 150
parts against 29.8 in buffers of their own.

### field `redefinition::ProxyConfig::rtBlasBudget`

[line 469](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L469)

rtBlasBudget: the triangles of new meshes built in one frame, the rest in the
next ones, at least one mesh a frame -- "many rebuilds on a single frame can lead
to stuttering. To avoid this, it's good practice to distribute the rebuilds over
frames". A mesh not yet built is left out of the scene until it is. 0: all at
once. 20 000 took the slowest frame to 0.37 ms of the GPU, the 600 parts over 13
frames.

### field `redefinition::ProxyConfig::rtBlasCompaction`

[line 479](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L479)

rtBlasCompaction: 0 none; 1 the structures built PREFER\_FAST\_TRACE with
ALLOW\_COMPACTION and compacted once their size is read back; 2 built
PREFER\_FAST\_BUILD first ("about 1/2 to 1/3 the build time than default at a
sacrifice in tracing performance"), rebuilt PREFER\_FAST\_TRACE with
ALLOW\_COMPACTION in later frames that build no new mesh, rtBlasRefineBudget
triangles a frame, and compacted then. Batched and pooled: 1 took the slowest
frame to 0.69 and 2.01 ms of the GPU, 2 to 0.63 and 1.16, the 600 parts' over 8
frames; both the structures to 1.62 MB from 3.88 and to 7.11 from 17.26, the
trace as fast.

### field `redefinition::ProxyConfig::rtBlasRefineBudget`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L480)

(with the comment of the run above)

### field `redefinition::ProxyConfig::rtTlasFastTrace`

[line 486](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L486)

rtTlasFastTrace: the scene's structure PREFER\_FAST\_TRACE -- "For TLAS, consider
the PREFER\_FAST\_TRACE flag and perform only rebuilds" -- instead of
PREFER\_FAST\_BUILD. With 15 003 and 24 003 instances its build 0.265 and 0.357 ms
against 0.276 and 0.360, the trace 1.230 and 1.706 against 1.231 and 1.715: no
difference beyond the runs' own.

### field `redefinition::ProxyConfig::rtMegaGeometry`

[line 497](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L497)

rtMegaGeometry: 0 the structures above; 1 RTX Mega Geometry's cluster structures
for new meshes, NVIDIA's only (RaytracingMegaGeometry.cpp): each run of 256
triangles of a mesh a CLAS, all of a frame's built in one call, then each mesh a
cluster BLAS of its CLAS, all in a second. A mesh whose runs do not fit, a driver
without the cluster operations and any other GPU build as with 0. The harness's
vessel against the defaults: the slowest frame 0.32 and 0.85 ms of the GPU
against 0.54 and 1.17, but the trace slower in every frame after, 0.46 and 0.53
ms against 0.41 and 0.46, with 15 003 and 24 003 instances 2.54 and 3.43 against
1.24 and 1.75; the structures 3.44 and 14.83 MB against 1.62 and 7.11. Off: the
build saved once costs more than a frame's trace.

### field `redefinition::ProxyConfig::dlssDirectory`

[line 502](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L502)

Where a player's nvngx\_dlss.dll lies if not next to KSP\_x64.exe, which
NGX searches anyway (Dlss.h). Read when DLSS starts on a device, on
Unity's render thread, through DlssDirectory().

### field `redefinition::ProxyConfig::amdUpscalerDirectory`

[line 507](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L507)

Where a player's amd\_fidelityfx\_upscaler\_dx12.dll lies if not next to
KSP\_x64.exe (AmdUpscaler.h). Read when the rig first asks for it,
through AmdUpscalerDirectory().

### field `redefinition::ProxyConfig::xessDirectory`

[line 512](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L512)

Where a player's libxess.dll lies if not next to KSP\_x64.exe
(XessUpscaler.h). Read when the rig first asks for it, through
XessDirectory().

### field `redefinition::ProxyConfig::streamlineDirectory`

[line 518](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L518)

Where NVIDIA's Streamline DLLs lie -- sl.interposer.dll, its plugins and
nvngx\_dlssg.dll -- if not next to KSP\_x64.exe (Streamline.h). Read from
the file when a swapchain is created, on Unity's render thread, through
StreamlineDirectory().

### field `redefinition::ProxyConfig::xessFgDirectory`

[line 523](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L523)

Where a player's libxess\_fg.dll and libxell.dll lie if not next to
KSP\_x64.exe (XessFg.h). Read from the file when a swapchain is created,
through XessFgDirectory().

### variable `redefinition::kFgTechniqueAuto`

[line 528](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L528)

ProxyConfig::frameGenerationTechnique, as the ini writes it: auto, fsr, dlss,
xess.

### variable `redefinition::kFgTechniqueFsr`

[line 529](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L529)

(with the comment of the run above)

### variable `redefinition::kFgTechniqueDlss`

[line 530](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L530)

(with the comment of the run above)

### variable `redefinition::kFgTechniqueXess`

[line 531](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L531)

(with the comment of the run above)

### variable `redefinition::kDlssgModeOn`

[line 534](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L534)

ProxyConfig::dlssgMode, as the ini writes it: on, dynamic.

### variable `redefinition::kDlssgModeDynamic`

[line 535](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L535)

(with the comment of the run above)

### function `redefinition::DlssgModeName(int mode)`

[line 536](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L536)

(undocumented)

### variable `redefinition::kDlssgUiAlphaBinary`

[line 539](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L539)

ProxyConfig::dlssgUiAlpha, as the ini writes it: binary, minimal.

### variable `redefinition::kDlssgUiAlphaMinimal`

[line 540](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L540)

(with the comment of the run above)

### function `redefinition::DlssgUiAlphaName(int alpha)`

[line 541](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L541)

(undocumented)

### variable `redefinition::kRrPathAuto`

[line 544](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L544)

ProxyConfig::rrPath, as the ini writes it: auto, streamline, ngx.

### variable `redefinition::kRrPathStreamline`

[line 545](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L545)

(with the comment of the run above)

### variable `redefinition::kRrPathNgx`

[line 546](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L546)

(with the comment of the run above)

### function `redefinition::RrPathName(int path)`

[line 547](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L547)

(undocumented)

### variable `redefinition::kXessUiModeAuto`

[line 552](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L552)

ProxyConfig::xessFgUiMode, xefg\_swapchain\_ui\_mode\_t's values, as the ini names
them: auto, none, backbuffer\_uitexture, hudless\_uitexture, backbuffer\_hudless,
backbuffer\_hudless\_uitexture.

### variable `redefinition::kXessUiModeCount`

[line 553](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L553)

(with the comment of the run above)

### function `redefinition::XessUiModeName(int mode)`

[line 554](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L554)

(undocumented)

### variable `redefinition::kXessBadSkip`

[line 557](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L557)

ProxyConfig::xessFgBadConstants, as the ini writes it: skip, fix, pass.

### variable `redefinition::kXessBadFix`

[line 558](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L558)

(with the comment of the run above)

### variable `redefinition::kXessBadPass`

[line 559](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L559)

(with the comment of the run above)

### function `redefinition::XessBadConstantsName(int mode)`

[line 560](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L560)

(undocumented)

### function `redefinition::Config`

[line 562](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L562)

(undocumented)

### function `redefinition::LoadConfig`

[line 563](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L563)

(undocumented)

### function `redefinition::DlssDirectory`

[line 567](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L567)

The upscalers' folders, for threads other than the present path, which re-reads
the ini: copied under the lock the settings are written under.

### function `redefinition::AmdUpscalerDirectory`

[line 568](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L568)

(undocumented)

### function `redefinition::XessDirectory`

[line 569](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L569)

(undocumented)

### function `redefinition::StreamlineDirectory`

[line 570](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L570)

(undocumented)

### function `redefinition::XessFgDirectory`

[line 571](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L571)

(undocumented)

### function `redefinition::FrameGenerationTechniqueAsked`

[line 573](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L573)

frameGenerationTechnique as the file has it now, read like the folders.

### function `redefinition::ConfigAsked`

[line 578](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L578)

Every setting as the file has it now, for what a swapchain takes when it is
made (xell, xellLowLatencyBoost, xessFgUiMode, xessFgFrames, xessFgOwnWaitable,
xessFgAllowOld, and XeLL's frame limit from fgHalfRefreshLimit), read like the
folders.

### function `redefinition::RayReconstructionPathAsked`

[line 580](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L580)

rrPath as the file has it now, the same way.

### function `redefinition::ReloadConfigIfChanged(bool & rebuild)`

[line 585](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Config.h#L585)

Re-reads the file when it has changed on disk; returns whether it did.
rebuild: whether a setting changed that the frame generation context has to
be made anew for.

