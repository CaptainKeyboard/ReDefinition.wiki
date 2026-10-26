# src/DxgiProxy/ProxyHarness.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp)

### variable `kWidth`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L71)

The window's and the swapchain's size, and the frames each plain run presents.

### variable `kHeight`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L72)

(with the comment of the run above)

### variable `kFrames`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L73)

(with the comment of the run above)

### variable `kResizedWidth`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L77)

The size the frame generation test resizes to, as a resolution change or
a switch to fullscreen would in the game.

### variable `kResizedHeight`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L78)

(with the comment of the run above)

### variable `kUiX`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L81)

The "UI": a white rectangle, drawn after the HUD-less copy.

### variable `kUiY`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L82)

(with the comment of the run above)

### variable `kUiWidth`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L83)

(with the comment of the run above)

### variable `kUiHeight`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L84)

(with the comment of the run above)

### variable `kFeatureX`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L89)

A "scene feature": a black rectangle drawn before the copy, off to the
side where neither it nor its mirror image overlaps the UI. A uniform
scene cannot show whether the copy was flipped; this can.

### variable `kFeatureY`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L90)

(with the comment of the run above)

### variable `kFeatureWidth`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L91)

(with the comment of the run above)

### variable `kFeatureHeight`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L92)

(with the comment of the run above)

### function `EnvironmentSet(const wchar_t * name)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L95)

Whether the environment variable is set to anything that does not begin with 0.

### variable `kGeneratingAtLeast`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L104)

Generated frames show as extra presents. Thresholds well clear of both
one and two, so a present or two still in flight at the end of a phase
cannot flip the verdict.

### variable `kNotGeneratingAtMost`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L105)

(with the comment of the run above)

### type `GetRenderEventFn`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L109)

The frame generation exports, reached the way the managed side reaches
them, and the event ids OnRenderEvent reads.

### type `RenderEventFn`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L110)

(with the comment of the run above)

### type `SetEnabledFn`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L111)

(with the comment of the run above)

### type `LastCheckFn`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L112)

(with the comment of the run above)

### type `RegisterInputsFn`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L113)

(with the comment of the run above)

### type `PacketSizeFn`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L114)

(with the comment of the run above)

### type `StatusFn`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L115)

(with the comment of the run above)

### type `CountersFn`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L116)

(with the comment of the run above)

### type `RegisterMainThreadFn`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L117)

(with the comment of the run above)

### type `LoadFn`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L118)

(with the comment of the run above)

### variable `kPacketEvent`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L120)

The render event of frame generation's per-frame packet.

### variable `kReflexFrameEvent`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L122)

The game's frame index for Reflex (ManagedBridge.cpp, render event 40).

### struct `FramePacket`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L126)

The per-frame packet, laid out as FrameGeneration.h declares it; the sizes and
offsets are the ones FrameGeneration.h asserts for its own.

### field `FramePacket::reset`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L129)

Field by field as FrameGeneration.h has them, several to a line.

### field `FramePacket::motionVectorScaleY`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L130)

(with the comment of the run above)

### field `FramePacket::frameTimeDeltaMs`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L131)

(with the comment of the run above)

### field `FramePacket::forward`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L132)

(with the comment of the run above)

### field `FramePacket::prevClipToClip`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L133)

(with the comment of the run above)

### variable `kPacketMagic`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L139)

The frame packet's magic, 'KSPF'.

### type `DlssStatusFn`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L142)

DLSS, as Dlss.h declares it.

### type `DlssPacketSizeFn`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L143)

(with the comment of the run above)

### type `DlssSizesFn`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L144)

(with the comment of the run above)

### variable `kDlssEvent`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L146)

DLSS's render events: a frame, and the rig gone.

### variable `kDlssReleaseEvent`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L147)

(with the comment of the run above)

### variable `kDlssMagic`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L150)

The DLSS packet's magic, Dlss.h's own.

### variable `kDlssQueryEvent`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L156)

The render event that asks DLSS for its render sizes.

### variable `kDlssQueryMagic`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L159)

The size query's magic, Dlss.h's own.

### variable `kAmdEvent`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L163)

AMD's upscaler, laid out as AmdUpscaler.h declares it, with the size and offset it
asserts; the flags as DLSS's.

### variable `kAmdReleaseEvent`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L164)

(with the comment of the run above)

### struct `AmdPacket`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L166)

AmdUpscalerPacket's fields in its order, several to a line.

### field `AmdPacket::magic`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L169)

As the comment above.

### field `AmdPacket::colour`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L170)

(with the comment of the run above)

### field `AmdPacket::output`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L171)

(with the comment of the run above)

### field `AmdPacket::depth`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L172)

(with the comment of the run above)

### field `AmdPacket::motionVectors`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L173)

(with the comment of the run above)

### field `AmdPacket::flags`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L174)

(with the comment of the run above)

### field `AmdPacket::motionVectorScaleY`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L175)

(with the comment of the run above)

### field `AmdPacket::verticalFovRadians`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L176)

(with the comment of the run above)

### field `AmdPacket::reactive`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L177)

(with the comment of the run above)

### field `AmdPacket::transparencyAndComposition`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L178)

(with the comment of the run above)

### variable `kAmdMagic`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L183)

The AMD packet's magic, 'KSPA'.

### variable `kXessEvent`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L186)

XeSS, in AMD's packet with a magic of its own (XessUpscaler.h).

### variable `kXessReleaseEvent`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L187)

(with the comment of the run above)

### variable `kXessMagic`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L188)

(with the comment of the run above)

### variable `kD3d12CreateEvent`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L192)

Direct3D 12 for mods, laid out as D3d12Compute.h declares it, with the sizes and
offsets it asserts.

### variable `kD3d12DestroyEvent`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L193)

(with the comment of the run above)

### variable `kD3d12DispatchEvent`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L194)

(with the comment of the run above)

### variable `kD3d12ReleaseEvent`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L195)

(with the comment of the run above)

### struct `D3d12CreatePacket`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L197)

Event 20: a compute pass from bytecode.

### field `D3d12CreatePacket::magic`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L200)

Size, magic, handle, the bytecode and its size, a name.

### field `D3d12CreatePacket::pass`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L201)

(with the comment of the run above)

### field `D3d12CreatePacket::bytecodeSize`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L202)

(with the comment of the run above)

### field `D3d12CreatePacket::bytecode`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L203)

(with the comment of the run above)

### field `D3d12CreatePacket::name`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L204)

(with the comment of the run above)

### struct `D3d12DispatchPacket`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L207)

Event 22: one dispatch of a pass.

### field `D3d12DispatchPacket::magic`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L210)

Size, magic, handle, flags, thread groups, counts, then the textures and the constants.

### field `D3d12DispatchPacket::pass`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L211)

(with the comment of the run above)

### field `D3d12DispatchPacket::constantsSize`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L212)

(with the comment of the run above)

### field `D3d12DispatchPacket::read`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L213)

(with the comment of the run above)

### field `D3d12DispatchPacket::write`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L214)

(with the comment of the run above)

### field `D3d12DispatchPacket::constants`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L215)

(with the comment of the run above)

### struct `D3d12HandlePacket`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L218)

Events 21 and 23: a pass destroyed, a texture's shared copy released.

### field `D3d12HandlePacket::magic`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L221)

Size, magic, handle, padding, the texture.

### field `D3d12HandlePacket::pass`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L222)

(with the comment of the run above)

### field `D3d12HandlePacket::reserved`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L223)

(with the comment of the run above)

### field `D3d12HandlePacket::texture`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L224)

(with the comment of the run above)

### variable `kD3d12CreateMagic`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L232)

The three packets' magics, and the dispatch flag that leaves the copies back for the next dispatch.

### variable `kD3d12DispatchMagic`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L233)

(with the comment of the run above)

### variable `kD3d12HandleMagic`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L234)

(with the comment of the run above)

### variable `kD3d12NextFrame`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L235)

(with the comment of the run above)

### function `Fail(const char * what ,HRESULT hr)`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L238)

A FAIL line with the HRESULT; returns main's failure code.

### function `WindowProc(HWND hwnd ,UINT message ,WPARAM w ,LPARAM l)`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L245)

The host window's messages: closing it ends the message loop, the rest is Windows' default.

### function `CreateHostWindow`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L256)

The window the swapchain presents to, kWidth by kHeight, not yet shown.

### function `PumpMessages`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L271)

Every message waiting for the thread handled, without waiting for more.

### function `CreateFilledTexture(ID3D11Device * device ,UINT width ,UINT height ,DXGI_FORMAT format ,uint32_t fill ,ComPtr ID3D11Texture2D & out)`

[line 282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L282)

A shader resource texture of a 4-byte format, every texel the 32 bits of fill.

### function `CreateHalfTexture(ID3D11Device * device ,UINT width ,UINT height ,const uint16_t texel ,UINT bindFlags ,ComPtr ID3D11Texture2D & out)`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L305)

RGBA half float, every texel the same.

### struct `Inputs`

[line 335](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L335)

What the rig hands over: R32\_FLOAT depth and R16G16\_FLOAT motion vectors,
the formats measured in the game. A flat depth and no motion are enough
to drive the whole path; the look of the generated frames is not tested
here.

### field `Inputs::depth`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L338)

The depth at 0.5 everywhere, the motion vectors zero.

### field `Inputs::motion`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L339)

(with the comment of the run above)

### function `CreateInputs(ID3D11Device * device ,UINT width ,UINT height ,Inputs & out)`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L343)

Both inputs at the given size.

### function `PathNextToExecutable(const wchar_t * name)`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L358)

The full path of a file of that name beside the harness.

### function `FileNextToExecutable(const wchar_t * name)`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L364)

Whether a file of that name lies beside the harness.

### function `NvidiaAdapter(IDXGIFactory2 * factory)`

[line 371](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L371)

The first NVIDIA adapter, or none: with integrated graphics beside the RTX
card, the default adapter can be the integrated one.

### class `IniKey`

[line 389](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L389)

A key in the ini next to the harness, the one the proxy reads. The
harness owns the keys it sets: set before the proxy loads, and back to
what the file held -- the template's default, which the proxy writes there
-- on every return from main, and when the watchdog ends a stuck run
(RestoreIniKeys). A run that crashes leaves its value behind, and the next
run takes it for what the file held.

### function `IniKey::IniKey(const wchar_t * name)`

[line 393](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L393)

Notes what the file holds for the key now, or that it lacks it, and registers the key.

### function `IniKey::~IniKey`

[line 403](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L403)

Restores the value the file held and unregisters the key.

### function `IniKey::IniKey(const IniKey &)`

[line 412](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L412)

Not copied: each key restores the file once.

### field `IniKey::operator`

[line 414](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L414)

Not assigned, for the same reason.

### function `IniKey::Set(const wchar_t * value)`

[line 417](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L417)

The key written into the file now; null removes it.

### function `IniKey::Restore`

[line 423](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L423)

The value the file held when this key was made.

### function `IniKey::RestoreAll`

[line 426](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L426)

Every key still alive, newest first -- the order the destructors would run in.

### struct `IniKey::KeyRegistry`

[line 436](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L436)

The keys alive, oldest first, for RestoreAll from the watchdog's thread.

### field `IniKey::KeyRegistry::mutex`

[line 439](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L439)

The lock and the list it guards.

### field `IniKey::KeyRegistry::keys`

[line 440](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L440)

(with the comment of the run above)

### function `IniKey::Registry`

[line 444](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L444)

The one registry, made on first use.

### field `IniKey::key`

[line 451](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L451)

The key's name, the ini's path, what the file held, and whether it held the key at all.

### field `IniKey::path`

[line 452](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L452)

(with the comment of the run above)

### field `IniKey::before`

[line 453](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L453)

(with the comment of the run above)

### field `IniKey::held`

[line 454](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L454)

(with the comment of the run above)

### struct `ReplayFrame`

[line 465](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L465)

REDEFINITION\_HARNESS\_REPLAY=&lt;folder&gt;: an input dump from the game
(FrameGenerationDump.cpp) played through frame generation again and again, at
half its size, while the screen is recorded -- frame generation's output for the
game's own frames, without the game. The frame as presented is the dump's frame
where it has one, the HUD-less image its colour.

### field `ReplayFrame::packet`

[line 468](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L468)

The frame's packet as dumped, its sizes halved.

### field `ReplayFrame::colour`

[line 469](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L469)

the frame as presented: RGBA8, half size, rows top-down

### field `ReplayFrame::hudLess`

[line 470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L470)

what frame generation gets as the HUD-less image

### field `ReplayFrame::depth`

[line 471](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L471)

half the render size, rows bottom-up as Unity renders

### field `ReplayFrame::motion`

[line 472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L472)

R16G16 half floats, half the render size, rows bottom-up

### function `LoadReplay(const std wstring & folder ,UINT & width ,UINT & height ,UINT & renderWidth ,UINT & renderHeight ,std vector ReplayFrame & frames)`

[line 477](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L477)

width and height the replay's display size, renderWidth and renderHeight its render
size: each half the dumped one.

### function `BringToFront(HWND window)`

[line 619](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L619)

Windows gives the foreground only to the process that had the last input; an
Alt press and release of its own counts as that. The Alt goes to the window in
front at that moment.

### function `RunReplay(const std wstring & folder)`

[line 630](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L630)

The replay itself: the dump loaded and halved, the REDEFINITION\_REPLAY\_\* variations applied, and its frames
presented through the proxy with frame generation on; 0 where it ran through.

### variable `kWatchdogSeconds`

[line 852](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L852)

How long a run may take before the watchdog ends it as stuck.

### function `DumpThreads`

[line 858](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L858)

The stacks of the threads that are in the proxy, the harness or AMD's frame
generation, with symbols where a PDB lies next to the exe: what a hung Present
waits in is not in the proxy's log. A thread that waits in the driver only is
left out.

### function `Watchdog(void *)`

[line 932](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L932)

The watchdog's thread: after kWatchdogSeconds the stacks and the log's tail printed, the ini keys restored,
and the process ended with exit code 3.

### struct `OldBrake`

[line 970](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L970)

The latency brake's controller (BrakeController.h) against a frame loop in which the
sleep takes the waits away: the GPU is 10 ms behind the CPU, so a frame meets
10 ms less the sleep in waits. Without a GPU. The controller as it was before the hitch
bound moved off the smoothed frame time is run beside it, for the numbers.

### field `OldBrake::sleepMs`

[line 973](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L973)

The sleep and the smoothed work of a frame, in ms, as BrakeController has them.

### function `OldBrake::Update(double wallMs ,double waitedMs ,double targetMs)`

[line 975](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L975)

The old step: the hitch bound and the counted waits from the frame time smoothed with this frame in it.

### struct `BrakeRun`

[line 990](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L990)

What one controller did in RunBrake.

### field `BrakeRun::settledSleep`

[line 995](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L995)

The sleep and frame time after 400 steady frames, both right after the hitch, the highest sleep after
it, and the frames until the sleep was back within 0.5 ms (400 where it never was).

### field `BrakeRun::settledFrame`

[line 996](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L996)

(with the comment of the run above)

### field `BrakeRun::sleepAfterHitch`

[line 997](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L997)

(with the comment of the run above)

### field `BrakeRun::frameAfterHitch`

[line 998](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L998)

(with the comment of the run above)

### field `BrakeRun::peakSleep`

[line 999](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L999)

(with the comment of the run above)

### field `BrakeRun::framesBack`

[line 1000](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L1000)

(with the comment of the run above)

### function `RunBrake(double behindMs ,double workMs ,double targetMs ,double hitchMs ,double * stepFrameMs)`

[line 1005](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L1005)

A controller through 400 steady frames, one hitch of hitchMs and 400 more, then, where stepFrameMs is
given, 60 frames of twice the work, whose smoothed frame time goes there.

### function `RunBrakeControllerChecks`

[line 1048](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L1048)

The brake controller against the old one: where it settles, what a 500 ms hitch does, and whether it
follows a real slowdown; 1 on a failure.

### function `main`

[line 1096](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ProxyHarness.cpp#L1096)

The brake checks, then the replay where one is asked for, otherwise the proxy's runs one after another as the
environment selects them; 0 where every one passed.

