# tests/DxgiProxy/ProxyHarness.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp)

## struct `FramePacket`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L127)

The per-frame packet, laid out as FrameGeneration.h declares it; the sizes and
offsets are the ones FrameGeneration.h asserts for its own.

### field `FramePacket::reset`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L130)

Field by field as FrameGeneration.h has them, several to a line.

### field `FramePacket::motionVectorScaleY`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L131)

(with the comment of the run above)

### field `FramePacket::frameTimeDeltaMs`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L132)

(with the comment of the run above)

### field `FramePacket::forward`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L133)

(with the comment of the run above)

### field `FramePacket::prevClipToClip`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L134)

(with the comment of the run above)

## struct `AmdPacket`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L167)

AmdUpscalerPacket's fields in its order, several to a line.

### field `AmdPacket::magic`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L170)

As the comment above.

### field `AmdPacket::colour`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L171)

(with the comment of the run above)

### field `AmdPacket::output`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L172)

(with the comment of the run above)

### field `AmdPacket::depth`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L173)

(with the comment of the run above)

### field `AmdPacket::motionVectors`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L174)

(with the comment of the run above)

### field `AmdPacket::flags`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L175)

(with the comment of the run above)

### field `AmdPacket::motionVectorScaleY`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L176)

(with the comment of the run above)

### field `AmdPacket::verticalFovRadians`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L177)

(with the comment of the run above)

### field `AmdPacket::reactive`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L178)

(with the comment of the run above)

### field `AmdPacket::transparencyAndComposition`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L179)

(with the comment of the run above)

## struct `D3d12CreatePacket`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L198)

Event 20: a compute pass from bytecode.

### field `D3d12CreatePacket::magic`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L201)

Size, magic, handle, the bytecode and its size, a name.

### field `D3d12CreatePacket::pass`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L202)

(with the comment of the run above)

### field `D3d12CreatePacket::bytecodeSize`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L203)

(with the comment of the run above)

### field `D3d12CreatePacket::bytecode`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L204)

(with the comment of the run above)

### field `D3d12CreatePacket::name`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L205)

(with the comment of the run above)

## struct `D3d12DispatchPacket`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L208)

Event 22: one dispatch of a pass.

### field `D3d12DispatchPacket::magic`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L211)

Size, magic, handle, flags, thread groups, counts, then the textures and the constants.

### field `D3d12DispatchPacket::pass`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L212)

(with the comment of the run above)

### field `D3d12DispatchPacket::constantsSize`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L213)

(with the comment of the run above)

### field `D3d12DispatchPacket::read`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L214)

(with the comment of the run above)

### field `D3d12DispatchPacket::write`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L215)

(with the comment of the run above)

### field `D3d12DispatchPacket::constants`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L216)

(with the comment of the run above)

## struct `D3d12HandlePacket`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L219)

Events 21 and 23: a pass destroyed, a texture's shared copy released.

### field `D3d12HandlePacket::magic`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L222)

Size, magic, handle, padding, the texture.

### field `D3d12HandlePacket::pass`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L223)

(with the comment of the run above)

### field `D3d12HandlePacket::reserved`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L224)

(with the comment of the run above)

### field `D3d12HandlePacket::texture`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L225)

(with the comment of the run above)

## struct `Inputs`

[line 336](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L336)

What the rig hands over: R32\_FLOAT depth and R16G16\_FLOAT motion vectors,
the formats measured in the game. A flat depth and no motion are enough
to drive the whole path; the look of the generated frames is not tested
here.

### field `Inputs::depth`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L339)

The depth at 0.5 everywhere, the motion vectors zero.

### field `Inputs::motion`

[line 340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L340)

(with the comment of the run above)

## class `IniKey`

[line 390](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L390)

A key in the ini next to the harness, the one the proxy reads. The
harness owns the keys it sets. It sets them before the proxy loads, and puts
back what the file held (the template's default, which the proxy writes
there) on every return from main and when the watchdog ends a stuck run
(RestoreIniKeys). A run that crashes leaves its value behind, and the next
run takes it for what the file held.

### function `IniKey::IniKey(const wchar_t * name)`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L394)

Notes what the file holds for the key now, or that it lacks it, and registers the key.

### function `IniKey::~IniKey`

[line 404](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L404)

Restores the value the file held and unregisters the key.

### function `IniKey::IniKey(const IniKey &)`

[line 413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L413)

Not copied: each key restores the file once.

### field `IniKey::operator`

[line 415](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L415)

Not assigned, for the same reason.

### function `IniKey::Set(const wchar_t * value)`

[line 418](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L418)

The key written into the file now; null removes it.

### function `IniKey::Restore`

[line 424](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L424)

The value the file held when this key was made.

### function `IniKey::RestoreAll`

[line 427](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L427)

Every key still alive, newest first -- the order the destructors would run in.

### field `IniKey::KeyRegistry::mutex`

[line 440](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L440)

The lock and the list it guards.

### field `IniKey::KeyRegistry::keys`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L441)

(with the comment of the run above)

### function `IniKey::Registry`

[line 445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L445)

The one registry, made on first use.

### field `IniKey::key`

[line 452](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L452)

The key's name, the ini's path, what the file held, and whether it held the key at all.

### field `IniKey::path`

[line 453](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L453)

(with the comment of the run above)

### field `IniKey::before`

[line 454](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L454)

(with the comment of the run above)

### field `IniKey::held`

[line 455](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L455)

(with the comment of the run above)

## struct `IniKey::KeyRegistry`

[line 437](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L437)

The keys alive, oldest first, for RestoreAll from the watchdog's thread.

## struct `ReplayFrame`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L466)

REDEFINITION\_HARNESS\_REPLAY=&lt;folder&gt; plays an input dump from the game
(FrameGenerationDump.cpp) through frame generation again and again, at
half its size, while the screen is recorded. That gives frame generation's
output for the game's own frames, without the game. The frame as presented is the dump's frame
where it has one, the HUD-less image its colour.

### field `ReplayFrame::packet`

[line 469](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L469)

The frame's packet as dumped, its sizes halved.

### field `ReplayFrame::colour`

[line 470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L470)

the frame as presented: RGBA8, half size, rows top-down

### field `ReplayFrame::hudLess`

[line 471](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L471)

what frame generation gets as the HUD-less image

### field `ReplayFrame::depth`

[line 472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L472)

half the render size, rows bottom-up as Unity renders

### field `ReplayFrame::motion`

[line 473](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L473)

R16G16 half floats, half the render size, rows bottom-up

## struct `OldBrake`

[line 971](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L971)

The latency brake's controller (BrakeController.h) against a frame loop in which the
sleep takes the waits away: the GPU is 10 ms behind the CPU, so a frame meets
10 ms less the sleep in waits. Without a GPU. The controller as it was before the hitch
bound moved off the smoothed frame time is run beside it, for the numbers.

### field `OldBrake::sleepMs`

[line 974](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L974)

The sleep and the smoothed work of a frame, in ms, as BrakeController has them.

### function `OldBrake::Update(double wallMs ,double waitedMs ,double targetMs)`

[line 976](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L976)

The old step: the hitch bound and the counted waits from the frame time smoothed with this frame in it.

## struct `BrakeRun`

[line 991](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L991)

What one controller did in RunBrake.

### field `BrakeRun::settledSleep`

[line 996](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L996)

The sleep and frame time after 400 steady frames, both right after the hitch, the highest sleep after
it, and the frames until the sleep was back within 0.5 ms (400 where it never was).

### field `BrakeRun::settledFrame`

[line 997](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L997)

(with the comment of the run above)

### field `BrakeRun::sleepAfterHitch`

[line 998](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L998)

(with the comment of the run above)

### field `BrakeRun::frameAfterHitch`

[line 999](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L999)

(with the comment of the run above)

### field `BrakeRun::peakSleep`

[line 1000](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L1000)

(with the comment of the run above)

### field `BrakeRun::framesBack`

[line 1001](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L1001)

(with the comment of the run above)

### variable `kWidth`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L72)

The window's and the swapchain's size, and the frames each plain run presents.

### variable `kHeight`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L73)

(with the comment of the run above)

### variable `kFrames`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L74)

(with the comment of the run above)

### variable `kResizedWidth`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L78)

The size the frame generation test resizes to, as a resolution change or
a switch to fullscreen would in the game.

### variable `kResizedHeight`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L79)

(with the comment of the run above)

### variable `kUiX`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L82)

The "UI": a white rectangle, drawn after the HUD-less copy.

### variable `kUiY`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L83)

(with the comment of the run above)

### variable `kUiWidth`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L84)

(with the comment of the run above)

### variable `kUiHeight`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L85)

(with the comment of the run above)

### variable `kFeatureX`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L90)

A "scene feature": a black rectangle drawn before the copy, off to the
side where neither it nor its mirror image overlaps the UI. A uniform
scene cannot show whether the copy was flipped; this can.

### variable `kFeatureY`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L91)

(with the comment of the run above)

### variable `kFeatureWidth`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L92)

(with the comment of the run above)

### variable `kFeatureHeight`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L93)

(with the comment of the run above)

### function `EnvironmentSet(const wchar_t * name)`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L96)

Whether the environment variable is set to anything that does not begin with 0.

### variable `kGeneratingAtLeast`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L105)

Generated frames show as extra presents. Thresholds well clear of both
one and two, so a present or two still in flight at the end of a phase
cannot flip the verdict.

### variable `kNotGeneratingAtMost`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L106)

(with the comment of the run above)

### type `GetRenderEventFn`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L110)

The frame generation exports, reached the way the managed side reaches
them, and the event ids OnRenderEvent reads.

### type `RenderEventFn`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L111)

(with the comment of the run above)

### type `SetEnabledFn`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L112)

(with the comment of the run above)

### type `LastCheckFn`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L113)

(with the comment of the run above)

### type `RegisterInputsFn`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L114)

(with the comment of the run above)

### type `PacketSizeFn`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L115)

(with the comment of the run above)

### type `StatusFn`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L116)

(with the comment of the run above)

### type `CountersFn`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L117)

(with the comment of the run above)

### type `RegisterMainThreadFn`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L118)

(with the comment of the run above)

### type `LoadFn`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L119)

(with the comment of the run above)

### variable `kPacketEvent`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L121)

The render event of frame generation's per-frame packet.

### variable `kReflexFrameEvent`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L123)

The game's frame index for Reflex (ManagedBridge.cpp, render event 40).

### variable `kPacketMagic`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L140)

The frame packet's magic, 'KSPF'.

### type `DlssStatusFn`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L143)

DLSS, as Dlss.h declares it.

### type `DlssPacketSizeFn`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L144)

(with the comment of the run above)

### type `DlssSizesFn`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L145)

(with the comment of the run above)

### variable `kDlssEvent`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L147)

DLSS's render events: a frame, and the rig gone.

### variable `kDlssReleaseEvent`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L148)

(with the comment of the run above)

### variable `kDlssMagic`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L151)

The DLSS packet's magic, Dlss.h's own.

### variable `kDlssQueryEvent`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L157)

The render event that asks DLSS for its render sizes.

### variable `kDlssQueryMagic`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L160)

The size query's magic, Dlss.h's own.

### variable `kAmdEvent`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L164)

AMD's upscaler, laid out as AmdUpscaler.h declares it, with the size and offset it
asserts; the flags as DLSS's.

### variable `kAmdReleaseEvent`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L165)

(with the comment of the run above)

### variable `kAmdMagic`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L184)

The AMD packet's magic, 'KSPA'.

### variable `kXessEvent`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L187)

XeSS, in AMD's packet with a magic of its own (XessUpscaler.h).

### variable `kXessReleaseEvent`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L188)

(with the comment of the run above)

### variable `kXessMagic`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L189)

(with the comment of the run above)

### variable `kD3d12CreateEvent`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L193)

Direct3D 12 for mods, laid out as D3d12Compute.h declares it, with the sizes and
offsets it asserts.

### variable `kD3d12DestroyEvent`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L194)

(with the comment of the run above)

### variable `kD3d12DispatchEvent`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L195)

(with the comment of the run above)

### variable `kD3d12ReleaseEvent`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L196)

(with the comment of the run above)

### variable `kD3d12CreateMagic`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L233)

The three packets' magics, and the dispatch flag that leaves the copies back for the next dispatch.

### variable `kD3d12DispatchMagic`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L234)

(with the comment of the run above)

### variable `kD3d12HandleMagic`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L235)

(with the comment of the run above)

### variable `kD3d12NextFrame`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L236)

(with the comment of the run above)

### function `Fail(const char * what ,HRESULT hr)`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L239)

A FAIL line with the HRESULT; returns main's failure code.

### function `WindowProc(HWND hwnd ,UINT message ,WPARAM w ,LPARAM l)`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L246)

The host window's messages: closing it ends the message loop, the rest is Windows' default.

### function `CreateHostWindow`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L257)

The window the swapchain presents to, kWidth by kHeight, not yet shown.

### function `PumpMessages`

[line 272](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L272)

Every message waiting for the thread handled, without waiting for more.

### function `CreateFilledTexture(ID3D11Device * device ,UINT width ,UINT height ,DXGI_FORMAT format ,uint32_t fill ,ComPtr ID3D11Texture2D & out)`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L283)

A shader resource texture of a 4-byte format, every texel the 32 bits of fill.

### function `CreateHalfTexture(ID3D11Device * device ,UINT width ,UINT height ,const uint16_t texel ,UINT bindFlags ,ComPtr ID3D11Texture2D & out)`

[line 306](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L306)

RGBA half float, every texel the same.

### function `CreateInputs(ID3D11Device * device ,UINT width ,UINT height ,Inputs & out)`

[line 344](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L344)

Both inputs at the given size.

### function `PathNextToExecutable(const wchar_t * name)`

[line 359](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L359)

The full path of a file of that name beside the harness.

### function `FileNextToExecutable(const wchar_t * name)`

[line 365](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L365)

Whether a file of that name lies beside the harness.

### function `NvidiaAdapter(IDXGIFactory2 * factory)`

[line 372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L372)

The first NVIDIA adapter, or none: with integrated graphics beside the RTX
card, the default adapter can be the integrated one.

### function `LoadReplay(const std wstring & folder ,UINT & width ,UINT & height ,UINT & renderWidth ,UINT & renderHeight ,std vector ReplayFrame & frames)`

[line 478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L478)

width and height the replay's display size, renderWidth and renderHeight its render
size: each half the dumped one.

### function `BringToFront(HWND window)`

[line 620](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L620)

Windows gives the foreground only to the process that had the last input; an
Alt press and release of its own counts as that. The Alt goes to the window in
front at that moment.

### function `RunReplay(const std wstring & folder)`

[line 631](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L631)

The replay itself: the dump loaded and halved, the REDEFINITION\_REPLAY\_\* variations applied, and its frames
presented through the proxy with frame generation on; 0 where it ran through.

### variable `kWatchdogSeconds`

[line 853](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L853)

How long a run may take before the watchdog ends it as stuck.

### function `DumpThreads`

[line 859](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L859)

The stacks of the threads that are in the proxy, the harness or AMD's frame
generation, with symbols where a PDB lies next to the exe: what a hung Present
waits in is not in the proxy's log. A thread that waits in the driver only is
left out.

### function `Watchdog(void *)`

[line 933](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L933)

The watchdog's thread: after kWatchdogSeconds the stacks and the log's tail printed, the ini keys restored,
and the process ended with exit code 3.

### function `RunBrake(double behindMs ,double workMs ,double targetMs ,double hitchMs ,double * stepFrameMs)`

[line 1006](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L1006)

A controller through 400 steady frames, one hitch of hitchMs and 400 more, then, where stepFrameMs is
given, 60 frames of twice the work, whose smoothed frame time goes there.

### function `RunBrakeControllerChecks`

[line 1049](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L1049)

The brake controller against the old one: where it settles, what a 500 ms hitch does, and whether it
follows a real slowdown; 1 on a failure.

### function `main`

[line 1097](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/ProxyHarness.cpp#L1097)

The brake checks, then the replay where one is asked for, otherwise the proxy's runs one after another as the
environment selects them; 0 where every one passed.

