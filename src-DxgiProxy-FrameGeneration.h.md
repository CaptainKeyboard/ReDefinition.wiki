# src/DxgiProxy/FrameGeneration.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h)

### function `redefinition::TypedFormat(DXGI_FORMAT format)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L26)

Unity creates its RenderTextures typeless (R32\_TYPELESS for RFloat,
R16G16\_TYPELESS for RGHalf, R8G8B8A8\_TYPELESS for ARGB32). Views, the flip
shader and the shared textures need the typed reading.

### struct `redefinition::SharedTexture`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L31)

One texture both APIs can see: created on D3D11, opened on D3D12 through
an NT handle. Unity's own RenderTextures are not created shareable, so the
managed side's textures are copied into these once per frame.

### field `redefinition::SharedTexture::d3d11`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L35)

The D3D11 texture, a write view on it for the flip (null where none could be made), the D3D12 side
opened from it, and its size and format.

### field `redefinition::SharedTexture::uav`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L36)

(with the comment of the run above)

### field `redefinition::SharedTexture::d3d12`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L37)

(with the comment of the run above)

### field `redefinition::SharedTexture::width`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L38)

(with the comment of the run above)

### field `redefinition::SharedTexture::height`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L39)

(with the comment of the run above)

### field `redefinition::SharedTexture::format`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L40)

(with the comment of the run above)

### function `redefinition::SharedTexture::Create(ID3D11Device * device11 ,ID3D12Device * device12 ,UINT width ,UINT height ,DXGI_FORMAT format)`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L44)

Both sides made anew: the D3D11 texture shareable through an NT handle, opened on D3D12; false where
either fails. A missing write view leaves it unflippable, not invalid.

### function `redefinition::SharedTexture::Reset`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L47)

Both sides released and the size forgotten.

### function `redefinition::SharedTexture::Valid`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L49)

Whether both sides exist.

### function `redefinition::SharedTexture::AsFfx(uint32_t usage ,uint32_t state)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L52)

usage: added to what the resource's description implies; state: the
state the resource is in when FSR reads it.

### struct `redefinition::FramePacket`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L69)

Everything about one frame that frame generation needs besides the
textures, in the order and layout the managed side writes it.

It travels through Unity's render thread (IssuePluginEventAndData in the
upscaler's own CommandBuffer) rather than through a plain call from the
main thread. With multithreaded rendering the main thread runs ahead of
the render thread, and a value set from the main thread and read at
Present time can belong to the frame after the one being presented. Sent
through the command stream it arrives between the previous Present and
this one, and so belongs to this frame.

A layout agreement across P/Invoke, guarded: size and magic come first
and are checked on every packet, and the managed side compares its own
sizeof against KspFgPacketSize before it sends anything.

### field `redefinition::FramePacket::size`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L74)

Size and magic first; then the frame's index, its render size, whether the history resets, the jitter
and motion vector scale as the upscaler has them, the camera's near and far planes and vertical field of
view, and the frame time in milliseconds.

### field `redefinition::FramePacket::magic`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L75)

(with the comment of the run above)

### field `redefinition::FramePacket::frameIndex`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L76)

(with the comment of the run above)

### field `redefinition::FramePacket::renderWidth`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L77)

(with the comment of the run above)

### field `redefinition::FramePacket::renderHeight`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L78)

(with the comment of the run above)

### field `redefinition::FramePacket::reset`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L79)

(with the comment of the run above)

### field `redefinition::FramePacket::jitterX`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L80)

(with the comment of the run above)

### field `redefinition::FramePacket::jitterY`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L81)

(with the comment of the run above)

### field `redefinition::FramePacket::motionVectorScaleX`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L82)

(with the comment of the run above)

### field `redefinition::FramePacket::motionVectorScaleY`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L83)

(with the comment of the run above)

### field `redefinition::FramePacket::nearPlane`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L84)

(with the comment of the run above)

### field `redefinition::FramePacket::farPlane`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L85)

(with the comment of the run above)

### field `redefinition::FramePacket::verticalFovRadians`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L86)

(with the comment of the run above)

### field `redefinition::FramePacket::frameTimeDeltaMs`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L87)

(with the comment of the run above)

### field `redefinition::FramePacket::position`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L90)

Documented as required: "must contain valid information about the
camera position and orientation within the scene".

### field `redefinition::FramePacket::up`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L91)

(with the comment of the run above)

### field `redefinition::FramePacket::right`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L92)

(with the comment of the run above)

### field `redefinition::FramePacket::forward`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L93)

(with the comment of the run above)

### field `redefinition::FramePacket::viewToClip`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L99)

For DLSS frame generation, as Streamline's common constants want them
(ProgrammingGuide.md 2.11.1): row-major, row vectors, without jitter.
View space looks down +z along forward, the camera basis above, as
Streamline's own helpers build it (sl\_matrix\_helpers.h); clip space is
Direct3D's, with Unity's reversed depth.

### field `redefinition::FramePacket::clipToView`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L100)

(with the comment of the run above)

### field `redefinition::FramePacket::clipToPrevClip`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L101)

(with the comment of the run above)

### field `redefinition::FramePacket::prevClipToClip`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L102)

(with the comment of the run above)

### variable `redefinition::kFramePacketMagic`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L106)

The packet's magic, which OnFramePacket checks before reading the rest.

### class `redefinition::FrameGeneration`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L118)

Frame generation fed with KSP's own depth and motion vectors: FSR's, through
FidelityFX's swapchain and whichever provider AMD's DLL carries, DLSS-G's,
through Streamline's (FrameGenerationDlss.cpp), or XeSS-FG's, through Intel's
(FrameGenerationXess.cpp).

### function `redefinition::FrameGeneration::Get`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L122)

The one instance, never destroyed: it holds Unity's textures across a swapchain made anew.

### function `redefinition::FrameGeneration::RegisterInputs(ID3D11Resource * depth ,ID3D11Resource * motionVectors ,ID3D11Resource * hudLess)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L132)

From the managed side. These take the lock themselves.

Depth and motion vectors at render size, and the HUD-less image: the
backbuffer as the managed side copied it at the end of the last
scene camera, before any UI. All three are Unity RenderTextures and
are copied -- flipped, see fgFlipInputs -- into shared textures at
Present time, when everything Unity drew this frame has been
submitted.

### function `redefinition::FrameGeneration::SetEnabled(bool enabled)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L135)

The mod's switch, every frame; takes the lock only when it changes, and logs the change.

### function `redefinition::FrameGeneration::SetMultiplier(int multiplier ,bool dynamic)`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L143)

The multiplier the mod asks for, live, as the switch is: the frames shown per rendered
frame, 2 and up, or 0 for none -- dlssgFrames and xessFgFrames in the ini and the most the
GPU allows decide then -- and whether DLSS-G's Dynamic Multi Frame Generation is asked
for, which takes the place of the multiplier where Streamline says it is supported.
Never more than the technique that runs allows (StreamlineMultiplierMost,
XessFramesMost); fewer where the display cannot show so many.

### function `redefinition::FrameGeneration::AskedMultiplier`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L145)

The multiplier asked for (SetMultiplier), 0 for none.

### function `redefinition::FrameGeneration::AskedDynamic`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L147)

Whether Dynamic Multi Frame Generation is asked for, from the same packed value.

### function `redefinition::FrameGeneration::OnFramePacket(const void * data)`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L151)

From the render thread, with the packet the managed side sent for
this frame.

### function `redefinition::FrameGeneration::Enabled`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L154)

Whether the mod wants frame generation on (SetEnabled).

### function `redefinition::FrameGeneration::HeldOffForRate`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L158)

Whether the rendered frame rate holds frame generation off (fgMinimumFps).
From any thread: the status line asks it.

### function `redefinition::FrameGeneration::SetPresentCapLocked(double capFps ,uint32_t shownPerRendered)`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L167)

From the present path, under the context lock, before each frame is prepared:
the most frames a second the swapchain shows -- the refresh rate over the sync
interval, 0 without V-Sync -- and how many it shows for each rendered frame
while generating. Under V-Sync frame generation itself slows the game to the
cap over that factor: where that lies below the minimum, it holds off for as
long as the cap stands, instead of turning on, slowing the game below the
minimum and turning off again.

### function `redefinition::FrameGeneration::MinimumFpsLocked`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L171)

The minimum rendered frame rate (fgMinimumFps, else the provider's), under the
context lock.

### function `redefinition::FrameGeneration::GeneratedLastPresent`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L175)

Whether the last Present was prepared for a generated frame, for the
proxy's frame limit, which is taken outside the context lock.

### function `redefinition::FrameGeneration::ContextSize(UINT & width ,UINT & height)`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L180)

The display size the current context was made for, or false when
there is none. Reported, so that a context left at an old size shows
as exactly that.

### function `redefinition::FrameGeneration::ContextAsync`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L184)

Whether the current context runs its work on the swapchain's compute
queue (fgAsyncWorkloads).

### function `redefinition::FrameGeneration::RequestCheck`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L190)

The mod asks for the HUD-less and motion vector check at once, rather than
after reportSeconds: a fast camera turn, with its Debug switch on. The
request is good for kCheckRequestMs; a check that cannot start by then is
dropped with a line, never run later on frames without the turn.

### function `redefinition::FrameGeneration::StartInputDump(int frames ,const std wstring & folder)`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L195)

The inputs of frames consecutive frames, as frame generation receives them,
written into folder (FrameGenerationDump.cpp): from the first frame the camera
turns by more than kDumpTurnDegrees, or after kDumpWaitFrames frames without.

### field `redefinition::FrameGeneration::kDumpTurnDegrees`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L197)

The turn in degrees between two frames that starts a dump, and how many frames it waits for one.

### field `redefinition::FrameGeneration::kDumpWaitFrames`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L198)

(with the comment of the run above)

### field `redefinition::FrameGeneration::kContextFine`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L201)

How the last attempt to make the context went (EnsureContextLocked).

### field `redefinition::FrameGeneration::kContextRetrying`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L202)

failed; tried again once a second while frames arrive

### field `redefinition::FrameGeneration::kContextStands`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L203)

failed for good; not tried again before a new

### function `redefinition::FrameGeneration::ContextFailing`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L206)

swapchain, an ini rebuild or RetryContext --
or a resize, if it stands only for lasting

### function `redefinition::FrameGeneration::RetryContext`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L210)

The player switched frame generation on, or a new scene began: a
context that could not be made gets another try at once.

### function `redefinition::FrameGeneration::HasInputs`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L213)

Whether depth and motion vectors have their shared textures in this frame's slot.

### function `redefinition::FrameGeneration::HasHudLess`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L215)

Whether the HUD-less copy has its shared texture in this frame's slot.

### function `redefinition::FrameGeneration::LastHudLessCheck(float & direct ,float & mirrored)`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L221)

The share of the frame that differed from its HUD-less copy at the
last completed check, compared directly and with the copy mirrored
vertically. Negative while no check has completed. The smaller of
the two is the orientation FSR should be given.

### function `redefinition::FrameGeneration::Attach(const void * owner ,ID3D11Device * device11 ,ID3D11DeviceContext * context11 ,ID3D12Device * device12 ,UINT displayWidth ,UINT displayHeight ,DXGI_FORMAT backBufferFormat)`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L231)

From the swapchain proxy, which owns both devices.

The proxy passes itself as owner. Only the owner may register its
backbuffer, release it or detach, so a proxy whose Initialise failed
cannot tear down the state of the one that presents. Unity makes one
swapchain per window and resizes it; two proxies presenting at once are
not handled beyond that. A new owner gets the textures Unity registered
shared again on its devices, and an earlier owner's context goes.

### function `redefinition::FrameGeneration::RegisterBackBuffer(const void * owner ,ID3D11Texture2D * backBuffer)`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L239)

The texture Unity renders into as its backbuffer, at creation and
after every resize. Its description is the display size and format
frame generation works at, and the HUD-less shared texture is made
in that format so FSR compares like with like.

### function `redefinition::FrameGeneration::ReleaseBackBuffer(const void * owner ,void * swapChain)`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L244)

Before the swapchain resizes. The frame generation context is made for
one display size, so it goes -- switched off on the swapchain first,
AMD's order -- and the old backbuffer is let go.

### function `redefinition::FrameGeneration::CaptureForPresent(unsigned int slot)`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L255)

At Present, before the proxy flushes D3D11: this frame's inputs into
the shared textures of the given slot, then the check.

Two slots, used alternately. FSR reads a slot during the Present that
follows the copy; the proxy makes D3D11 wait, before writing a slot,
for the Present that last read it -- two frames back, long finished.
With a single slot the wait would be for the previous frame's
interpolation, serialising rendering and interpolation on the GPU
(measured: 11 ms per frame became 15).

### function `redefinition::FrameGeneration::Detach(const void * owner ,void * swapChain)`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L260)

The swapchain is passed so frame generation can be switched off on it
before the context goes -- AMD's shutdown order. Null when the
swapchain is not FidelityFX's.

### function `redefinition::FrameGeneration::ContextMutex`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L267)

The API documents which of its calls must be externally synchronised,
and the swapchain's Present is one of them once a frame generation
callback is configured. The proxy therefore holds this across both the
prepare dispatch and the present; the symptoms of not doing so are
listed as crashes, visual artefacts and infinite waits.

### function `redefinition::FrameGeneration::RebuildContextLocked(void * swapChain)`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L271)

Caller must hold ContextMutex. The context goes, and failed attempts
with it, for the ini that changed how it is made.

### function `redefinition::FrameGeneration::PrepareForPresentLocked(void * swapChain ,ID3D12GraphicsCommandList * commandList)`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L275)

Caller must hold ContextMutex. Returns false when anything is missing,
in which case presentation carries on without interpolation.

### function `redefinition::FrameGeneration::CancelPreparedLocked(void * swapChain ,const char * reason)`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L280)

Caller must hold ContextMutex. The frame prepared for this Present is not
going out as prepared -- its copy failed --: frame generation is told off,
so the Present does not interpolate from inputs that were never executed.

### function `redefinition::FrameGeneration::ReleaseRetiredLocked(uint64_t lastSignalled ,uint64_t completedAtStart ,uint64_t completedNow ,ffxContext * swapChainContext)`

[line 288](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L288)

Shared inputs replaced by RegisterInputs -- a mode change, a new rig
-- are kept until the GPU has finished every frame that can read
them (RetireLocked). The proxy calls this once per Present, under
ContextMutex, with the frame fence value it signalled last, the one
the GPU had completed when this Present began, the one it has
completed now, and FidelityFX's swapchain context, or null.

### function `redefinition::FrameGeneration::RetiredCount`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L292)

Replaced inputs still waiting for the GPU, for the status line.

### function `redefinition::FrameGeneration::CheckMotionSize(UINT & width ,UINT & height)`

[line 297](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L297)

The size of the check's motion vector staging texture, 0 x 0 while
there is none -- for the status line, where the harness sees that it
follows the inputs.

### function `redefinition::FrameGeneration::PacedByVSyncLocked`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L305)

Whether presentation should be paced by VSync: for as long as frame
generation is switched on and has a context, not only on the frames
it dispatches. A frame without inputs -- a scene change, the map, a
missed capture -- presented with a different sync interval would
mix paced and unpaced presents, and AMD notes that changing VSync
resets pacing. Caller must hold ContextMutex.

### function `redefinition::FrameGeneration::UseStreamline(const void * caller)`

[line 312](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L312)

---- DLSS frame generation (Streamline.h, FrameGenerationDlss.cpp) ----

Which frame generation the owner's swapchain presents with, said once
after Attach and before its first Present. The inputs, the packet and
the check are the same for both; only what they are handed to differs.

### function `redefinition::FrameGeneration::PrepareStreamlineLocked(uint32_t frameIndex ,const std function uint32_t & maxFrames ,const char * holdOff)`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L322)

Caller must hold ContextMutex. This Present's constants, tags and
options for DLSS-G under its frame index: generation on when this
frame's own inputs and packet arrived flipped to the screen's
orientation, the mod wants it and its status allows; off otherwise, off
without an index (0), and off with the reason holdOff where it is given. At
most maxFrames() generated frames, asked only for a Present that
generates; fewer where the GPU offers fewer. Returns whether this frame
generates.

### function `redefinition::FrameGeneration::StreamlineOffLocked(const char * reason)`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L329)

Caller must hold ContextMutex. DLSS-G off from the next Present on,
with the reason in the log -- none for nullptr; returns whether it was
on. The owner's swapchain may be one made before this owner's
(Attach). The inputs' tags are set to null with it.

### struct `redefinition::FrameGeneration::StreamlinePresent`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L338)

What DLSS-G said after a Present (ReadStreamlineStateLocked): the frames
it presented since the last one, and the fence and value its work on this
Present's inputs completes at -- "SL client must wait on SL DLSS-G
plugin-internal fence and associated value, before it can modify or
destroy the tagged resources ... on a non-presenting queue ... in the
frame it would modify those inputs" (sl\_dlss\_g.h, DLSSGState), which
D3D11 is. Null where DLSS-G gives none.

### field `redefinition::FrameGeneration::StreamlinePresent::presented`

[line 341](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L341)

The frames presented, and the fence and value of DLSS-G's work on the inputs.

### field `redefinition::FrameGeneration::StreamlinePresent::inputsFence`

[line 342](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L342)

(with the comment of the run above)

### field `redefinition::FrameGeneration::StreamlinePresent::inputsFenceValue`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L343)

(with the comment of the run above)

### field `redefinition::FrameGeneration::StreamlinePresent::statusOk`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L345)

DLSS-G on for this Present, and its status fine.

### function `redefinition::FrameGeneration::ReadStreamlineStateLocked`

[line 351](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L351)

Caller must hold ContextMutex. After Present: DLSS-G's state -- how many
frames it may generate, its status -- for the next frame, the log and
the status line.

### function `redefinition::FrameGeneration::NoteDynamicSupportLocked(bool supported ,uint32_t framesMax)`

[line 357](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L357)

Caller must hold ContextMutex. What DLSS-G's state says of Dynamic Multi Frame
Generation (DLSSGState::bIsDynamicMFGSupported), kept for the mode to set and
logged once per swapchain, with the reasons Streamline's guide gives for a
system that does not support it.

### function `redefinition::FrameGeneration::StreamlineMultiplier`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L361)

Frames shown per rendered frame while DLSS-G generates: 2 for one
generated frame, and so on. 0 while it does not.

### function `redefinition::FrameGeneration::StreamlineMultiplierMost`

[line 367](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L367)

The most frames shown per rendered frame DLSS-G allows here -- what its state says the GPU
and the package offer, a generated frame more -- 0 until the first state; whether it
supports Dynamic Multi Frame Generation (-1 not known yet, 0 no, 1 yes); and whether
it generates in that mode now. From any thread: the mod's row asks.

### function `redefinition::FrameGeneration::StreamlineDynamicSupport`

[line 373](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L373)

Whether DLSS-G supports Dynamic Multi Frame Generation: -1 not known yet, 0 no, 1 yes.

### function `redefinition::FrameGeneration::StreamlineDynamicActive`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L375)

Whether DLSS-G generates in the dynamic mode now.

### function `redefinition::FrameGeneration::StreamlineVsyncSupported`

[line 380](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L380)

Whether this build of DLSS-G presents with V-Sync while it generates
(DLSSGState::bIsVsyncSupportAvailable), as its last state said; true
before the first. From any thread: the mod's settings ask it too.

### function `redefinition::FrameGeneration::UseXess(const void * caller ,xefg Handle context ,uint32_t framesMost)`

[line 386](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L386)

---- XeSS frame generation (XessFg.h, FrameGenerationXess.cpp) ----

As UseStreamline, with the owner's XeSS-FG context and the generated frames
per rendered its swapchain was made for, the most it can be set to.

### function `redefinition::FrameGeneration::PrepareXessLocked(uint32_t presentId ,const char * holdOff ,IDXGISwapChain * chain nullptr ,UINT presentSync)`

[line 397](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L397)

Caller must hold ContextMutex. This Present's resources and constants for
XeSS-FG under presentId -- the frame id XeLL's markers carry, as Intel asks
-- and generation on, when this frame's own inputs and packet arrived
flipped to the screen's orientation, the mod wants it and the frame rate
allows; off otherwise, without an id (0), and with the reason holdOff where
it is given. A frame without inputs keeps it on for xessFgGraceFrames in a row.
chain: XeSS-FG's swapchain, asked for exclusive full screen where switching on is
refused; presentSync: the sync interval this Present goes out with, whose change
xessFgResetOnChange takes. Returns whether this frame generates.

### function `redefinition::FrameGeneration::XessOffLocked(const char * reason)`

[line 402](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L402)

Caller must hold ContextMutex. XeSS-FG off from the next Present on, with
the reason in the log -- none for nullptr; returns whether it was on.

### function `redefinition::FrameGeneration::ReadXessStateLocked(IDXGISwapChain * chain nullptr)`

[line 407](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L407)

Caller must hold ContextMutex. After Present: the frames XeSS-FG sent to be
presented in it, 0 where it does not say, and its interpolation's result
for the log.

### function `redefinition::FrameGeneration::XessMultiplier`

[line 411](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L411)

Frames shown per rendered frame while XeSS-FG generates, 2 for one generated
frame, and so on; 0 while it does not.

### function `redefinition::FrameGeneration::XessFrames`

[line 416](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L416)

The frames XeSS-FG generates per rendered frame as set now (xessFgFrames),
and the most its swapchain was made for; 0 without its swapchain. From any
thread.

### function `redefinition::FrameGeneration::XessFramesMost`

[line 418](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L418)

The most generated frames per rendered its swapchain was made for; 0 without one.

### function `redefinition::FrameGeneration::XessOnLocked`

[line 421](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L421)

Caller must hold ContextMutex. Whether XeSS-FG was last told to generate.

### function `redefinition::FrameGeneration::XessCounts(unsigned int & off ,unsigned int & on ,unsigned int & refused)`

[line 425](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L425)

How often XeSS-FG was switched off and on, and how often its inputs were
refused, since its swapchain was made, for the harness. From any thread.

### function `redefinition::FrameGeneration::FrameGeneration`

[line 434](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L434)

Only Get makes it.

### function `redefinition::FrameGeneration::NoteExclusiveFullScreen(IDXGISwapChain * chain)`

[line 438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L438)

Once, where XeSS-FG would not switch on or off by itself: whether the
swapchain is in exclusive full screen, which it cannot generate in.

### function `redefinition::FrameGeneration::EnsureContextLocked`

[line 442](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L442)

FSR's frame generation context made, unless it exists; after a failure at most once a second, and not
while one stands.

### function `redefinition::FrameGeneration::DestroyContextLocked(void * swapChain)`

[line 443](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L443)

(undocumented)

### function `redefinition::FrameGeneration::ForgetContextFailuresLocked`

[line 449](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L449)

Forgets failed context attempts, standing ones too: a new swapchain or
ini may be what they needed. From Attach, Detach, RebuildContextLocked,
RetryContext and a success, and from a resize for a failure that stands
only for lasting (contextEscalated): a resize mends none of the codes
that stand by themselves.

### function `redefinition::FrameGeneration::AttemptWaitingLocked(ULONGLONG now)`

[line 454](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L454)

Whether no attempt to make the context may be made now: one stands, or
the last failed less than a second ago. EnsureContextLocked and
CaptureForPresent ask the same.

### function `redefinition::FrameGeneration::ConfigureOffLocked(void * swapChain ,const char * reason)`

[line 455](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L455)

(undocumented)

### function `redefinition::FrameGeneration::LogInputsLocked`

[line 456](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L456)

(undocumented)

### struct `redefinition::FrameGeneration::Input`

[line 459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L459)

One registered Unity texture and its two shared twins.

### field `redefinition::FrameGeneration::Input::unity`

[line 462](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L462)

Unity's texture, a typed view on it for the flip, its two shared slots, and its name for the log.

### field `redefinition::FrameGeneration::Input::unityView`

[line 463](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L463)

(with the comment of the run above)

### field `redefinition::FrameGeneration::Input::buffers`

[line 464](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L464)

(with the comment of the run above)

### field `redefinition::FrameGeneration::Input::name`

[line 465](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L465)

(with the comment of the run above)

### function `redefinition::FrameGeneration::S(Input & input)`

[line 469](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L469)

The slot in use this frame.

### function `redefinition::FrameGeneration::S(const Input & input)`

[line 470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L470)

(undocumented)

### field `redefinition::FrameGeneration::slot`

[line 472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L472)

This frame's slot, 0 or 1, set by CaptureForPresent.

### field `redefinition::FrameGeneration::contextAsync`

[line 476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L476)

Whether the context was made with async workload support
(fgAsyncWorkloads in Config.h), which it is then configured with.

### field `redefinition::FrameGeneration::kCheckRequestMs`

[line 478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L478)

(with the comment of the run above)

### field `redefinition::FrameGeneration::contextRetryAfter`

[line 484](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L484)

A context that could not be made is not tried again before
contextRetryAfter (GetTickCount64), which only a success and
RetryContext clear; failures in a row are counted, for the log and for
kAttemptsBeforeStanding.

### field `redefinition::FrameGeneration::contextFailures`

[line 485](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L485)

(with the comment of the run above)

### field `redefinition::FrameGeneration::kAttemptsBeforeStanding`

[line 487](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L487)

(with the comment of the run above)

### field `redefinition::FrameGeneration::contextEscalated`

[line 490](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L490)

Whether a standing failure stands for lasting kAttemptsBeforeStanding
rather than by its code.

### function `redefinition::FrameGeneration::CreateInputLocked(Input & input ,ID3D11Resource * unity ,DXGI_FORMAT sharedFormat)`

[line 494](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L494)

Both slots of an input made anew for Unity's texture, the old ones retired; false where it is no 2D
texture or a slot cannot be made.

### function `redefinition::FrameGeneration::ShareInputsLocked(ID3D11Resource * newDepth ,ID3D11Resource * newMotion ,ID3D11Resource * newHudLess)`

[line 496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L496)

The three of them shared on the devices attached (RegisterInputs, Attach).

### function `redefinition::FrameGeneration::CopyInputLocked(Input & input ,bool flip)`

[line 498](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L498)

Unity's texture into this frame's slot, flipped where flip is asked and possible, copied otherwise.

### struct `redefinition::FrameGeneration::Retired`

[line 503](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L503)

Replaced shared textures that frames on the GPU may still read.
releaseAfter stays 0 until the next Present names the frame fence
value that covers them.

### field `redefinition::FrameGeneration::Retired::texture`

[line 506](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L506)

The texture, and the frame fence value after which it may go.

### field `redefinition::FrameGeneration::Retired::releaseAfter`

[line 507](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L507)

(with the comment of the run above)

### field `redefinition::FrameGeneration::retired`

[line 510](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L510)

The retired textures, and how many retirements were logged (at most ten).

### field `redefinition::FrameGeneration::retiredLogged`

[line 511](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L511)

(with the comment of the run above)

### function `redefinition::FrameGeneration::RetireLocked(SharedTexture & texture)`

[line 512](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L512)

(undocumented)

### function `redefinition::FrameGeneration::EnsureFlipLocked`

[line 517](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L517)

The vertical flip: a compute shader compiled at run time from the
system's D3DCompiler, one variant per channel count. Absent, the
inputs are copied unflipped and the log says so.

### function `redefinition::FrameGeneration::CanFlipLocked(Input & input)`

[line 520](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L520)

Whether an input has what a flip needs: a variant for its format, a view
on Unity's texture and a write view on the shared one.

### function `redefinition::FrameGeneration::FlipLocked(Input & input)`

[line 522](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L522)

The input flipped vertically into its shared slot by the compute shader; false where it cannot be.

### function `redefinition::FrameGeneration::CheckHudLessLocked(bool copied)`

[line 524](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L524)

(undocumented)

### function `redefinition::FrameGeneration::DumpInputsLocked(bool copied)`

[line 525](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L525)

(undocumented)

### function `redefinition::FrameGeneration::SplitUiLocked`

[line 530](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L530)

DLSS-G's UI plane (FrameGenerationUi.cpp, dlssgUiRecomposition): UI colour and alpha
made at Present from the presented frame and the HUD-less copy, into two shared
textures used alternately like the inputs. uiPlaneFresh: this Present's was made.

### function `redefinition::FrameGeneration::EnsureUiPlaneLocked`

[line 532](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L532)

The two planes and the frame copy at the backbuffer's size and format; a size that failed is not tried again.

### function `redefinition::FrameGeneration::EnsureUiShaderLocked(bool minimal ,float thresholdLevels)`

[line 535](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L535)

The plane's compute shader compiled for the mode and threshold asked, unless it already is; a failure
is not tried again for the same pair.

### function `redefinition::FrameGeneration::ReleaseUiPlaneLocked`

[line 537](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L537)

The planes retired, as the inputs are, and the views and the frame copy released.

### function `redefinition::FrameGeneration::ResetUiLocked`

[line 540](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L540)

Everything of the plane and its shader, for a device or swapchain made anew: the
objects belong to the devices they were made on.

### field `redefinition::FrameGeneration::uiPlane`

[line 542](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L542)

The two UI planes, and the copy of the presented frame they are made from with its view and format.

### field `redefinition::FrameGeneration::uiFrameCopy`

[line 543](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L543)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiFrameView`

[line 544](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L544)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiFrameFormat`

[line 545](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L545)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiHudLessView`

[line 547](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L547)

A view on each slot's HUD-less texture, and the texture it was made for.

### field `redefinition::FrameGeneration::uiHudLessTexture`

[line 548](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L548)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiShader`

[line 549](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L549)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiShaderMinimal`

[line 550](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L550)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiShaderThreshold`

[line 551](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L551)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiUnavailable`

[line 552](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L552)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiPlaneFresh`

[line 553](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L553)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiPlaneFailed`

[line 556](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L556)

The size and format a plane could not be made for: not tried (and not logged) again
until the backbuffer changes.

### field `redefinition::FrameGeneration::uiPlaneFailedWidth`

[line 557](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L557)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiPlaneFailedHeight`

[line 558](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L558)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiPlaneFailedFormat`

[line 559](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L559)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineUiSet`

[line 561](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L561)

Whether the options last set asked for recomposition, for the log line that says each change once.

### struct `redefinition::FrameGeneration::DumpFrame`

[line 566](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L566)

The input dump: staging copies of the HUD-less colour, depth, motion vectors
and the frame as presented, with their packet, taken on consecutive frames,
written once all are taken.

### field `redefinition::FrameGeneration::DumpFrame::packet`

[line 569](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L569)

The frame's packet, whether its inputs were flipped, and the copies of colour, depth, motion and frame.

### field `redefinition::FrameGeneration::DumpFrame::flipped`

[line 570](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L570)

(with the comment of the run above)

### field `redefinition::FrameGeneration::DumpFrame::staging`

[line 571](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L571)

(with the comment of the run above)

### field `redefinition::FrameGeneration::dumpTaken`

[line 574](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L574)

The frames taken so far.

### field `redefinition::FrameGeneration::dumpReady`

[line 578](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L578)

The staging textures for the frames to take, made while the dump waits for
the camera to turn: made in the frames taken, thirty-two textures of up to
33 MB slowed exactly the frames the dump is about.

### struct `redefinition::FrameGeneration::DumpFile`

[line 583](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L583)

Read back one texture a Present (dumpRead counts them), the rows kept until
all are read, then written in a thread of their own: the files of eight
frames, some hundred megabytes, written at once in Present stalled the game
for a quarter of a second.

### field `redefinition::FrameGeneration::DumpFile::path`

[line 586](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L586)

Where it goes, and its rows without the mapping's padding.

### field `redefinition::FrameGeneration::DumpFile::bytes`

[line 587](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L587)

(with the comment of the run above)

### field `redefinition::FrameGeneration::dumpFiles`

[line 591](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L591)

The files read back so far, frames.txt's text, the textures read back, the frames still to take, and the
folder written into.

### field `redefinition::FrameGeneration::dumpText`

[line 592](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L592)

(with the comment of the run above)

### field `redefinition::FrameGeneration::dumpRead`

[line 593](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L593)

(with the comment of the run above)

### field `redefinition::FrameGeneration::dumpToTake`

[line 594](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L594)

(with the comment of the run above)

### field `redefinition::FrameGeneration::dumpFolder`

[line 595](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L595)

(with the comment of the run above)

### field `redefinition::FrameGeneration::dumpWaited`

[line 597](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L597)

Waiting for the camera to turn: frames waited, and the last frame's forward.

### field `redefinition::FrameGeneration::dumpHaveForward`

[line 598](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L598)

(with the comment of the run above)

### field `redefinition::FrameGeneration::dumpForward`

[line 599](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L599)

(with the comment of the run above)

### function `redefinition::FrameGeneration::CreateCheckTexturesLocked`

[line 602](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L602)

The check's staging textures at the backbuffer's size, depth and motion vectors where their formats are
the rig's; false, with the check off, for a backbuffer it cannot compare.

### function `redefinition::FrameGeneration::ReleaseCheckLocked`

[line 604](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L604)

The check's staging textures released, and a check in progress dropped.

### function `redefinition::FrameGeneration::EvaluateCheckLocked(const D3D11_MAPPED_SUBRESOURCE & presented ,const D3D11_MAPPED_SUBRESOURCE & snapshot ,const D3D11_MAPPED_SUBRESOURCE * depthRows ,UINT width ,UINT height ,UINT depthWidth ,UINT depthHeight)`

[line 608](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L608)

Sizes are those of the staging textures that were mapped, never the
inputs': a mode change replaces the inputs, and reading a mapping by
another texture's size runs off its end.

### function `redefinition::FrameGeneration::EvaluateMotionLocked(const D3D11_MAPPED_SUBRESOURCE & presented ,const D3D11_MAPPED_SUBRESOURCE & snapshot ,const D3D11_MAPPED_SUBRESOURCE & previous ,const D3D11_MAPPED_SUBRESOURCE & motionRows ,UINT width ,UINT height ,UINT motionWidth ,UINT motionHeight)`

[line 612](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L612)

(undocumented)

### field `redefinition::FrameGeneration::mutex`

[line 620](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L620)

The context lock (ContextMutex): held by the present path, the render thread's packets and the calls from
the managed side.

### field `redefinition::FrameGeneration::owner`

[line 623](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L623)

The swapchain proxy attached and its devices, which the shared textures are made on.

### field `redefinition::FrameGeneration::device11`

[line 624](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L624)

(with the comment of the run above)

### field `redefinition::FrameGeneration::context11`

[line 625](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L625)

(with the comment of the run above)

### field `redefinition::FrameGeneration::device12`

[line 626](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L626)

(with the comment of the run above)

### field `redefinition::FrameGeneration::depth`

[line 629](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L629)

The three registered inputs, each with its two shared slots.

### field `redefinition::FrameGeneration::motion`

[line 630](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L630)

(with the comment of the run above)

### field `redefinition::FrameGeneration::hudLess`

[line 631](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L631)

(with the comment of the run above)

### field `redefinition::FrameGeneration::packet`

[line 636](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L636)

The frame's packet, and whether one arrived since the last Present.
Without one -- after a scene change, in a menu -- interpolation would use
the inputs of an earlier frame.

### field `redefinition::FrameGeneration::packetFresh`

[line 637](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L637)

(with the comment of the run above)

### field `redefinition::FrameGeneration::inputsCopied`

[line 638](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L638)

(with the comment of the run above)

### field `redefinition::FrameGeneration::flippedLastCopy`

[line 639](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L639)

(with the comment of the run above)

### field `redefinition::FrameGeneration::packetsRejected`

[line 640](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L640)

(with the comment of the run above)

### field `redefinition::FrameGeneration::backBuffer11`

[line 644](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L644)

The texture Unity renders into as its backbuffer. Owned by the proxy,
held here between RegisterBackBuffer calls.

### field `redefinition::FrameGeneration::hudLessCaptures`

[line 646](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L646)

(with the comment of the run above)

### field `redefinition::FrameGeneration::lastUsedHudLess`

[line 647](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L647)

(with the comment of the run above)

### field `redefinition::FrameGeneration::hudLessStatesLogged`

[line 648](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L648)

(with the comment of the run above)

### field `redefinition::FrameGeneration::flipShaders`

[line 651](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L651)

The flip shaders, by channel count: float, float2, float4.

### field `redefinition::FrameGeneration::flipReady`

[line 652](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L652)

(with the comment of the run above)

### field `redefinition::FrameGeneration::flipUnavailable`

[line 653](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L653)

(with the comment of the run above)

### field `redefinition::FrameGeneration::loggedFlipMissing`

[line 654](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L654)

(with the comment of the run above)

### field `redefinition::FrameGeneration::checkPresented`

[line 658](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L658)

The check: staging copies, read back without ever waiting on the
GPU.

### field `redefinition::FrameGeneration::checkSnapshot`

[line 659](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L659)

(with the comment of the run above)

### field `redefinition::FrameGeneration::checkPrevious`

[line 660](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L660)

(with the comment of the run above)

### field `redefinition::FrameGeneration::checkDepth`

[line 661](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L661)

(with the comment of the run above)

### field `redefinition::FrameGeneration::checkMotion`

[line 662](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L662)

(with the comment of the run above)

### field `redefinition::FrameGeneration::checkHavePrevious`

[line 666](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L666)

The check spans two frames: the HUD-less copy of one, then the copy,
backbuffer, depth and motion vectors of the next, so the motion
vectors can be tested by reprojecting one onto the other.

### field `redefinition::FrameGeneration::checkPending`

[line 667](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L667)

(with the comment of the run above)

### field `redefinition::FrameGeneration::checkPacket`

[line 670](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L670)

The packet and orientation of the check's second frame, whose copies are
read back frames later.

### field `redefinition::FrameGeneration::checkFlipped`

[line 671](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L671)

(with the comment of the run above)

### field `redefinition::FrameGeneration::checkBroken`

[line 672](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L672)

(with the comment of the run above)

### field `redefinition::FrameGeneration::lastCheckTicks`

[line 673](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L673)

(with the comment of the run above)

### field `redefinition::FrameGeneration::lastDirect`

[line 674](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L674)

(with the comment of the run above)

### field `redefinition::FrameGeneration::lastMirrored`

[line 675](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L675)

(with the comment of the run above)

### field `redefinition::FrameGeneration::context`

[line 677](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L677)

(with the comment of the run above)

### field `redefinition::FrameGeneration::contextCreated`

[line 678](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L678)

(with the comment of the run above)

### field `redefinition::FrameGeneration::contextSwapChain`

[line 681](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L681)

The swapchain the context was last configured on, which it is switched
off on before it goes.

### field `redefinition::FrameGeneration::contextWidth`

[line 682](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L682)

(with the comment of the run above)

### field `redefinition::FrameGeneration::contextHeight`

[line 683](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L683)

(with the comment of the run above)

### field `redefinition::FrameGeneration::configuredOn`

[line 690](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L690)

Whether FSR was last told to generate frames. Coming back on is a
discontinuity FSR has to be told about; see PrepareForPresentLocked.

### field `redefinition::FrameGeneration::generatedLastPresent`

[line 693](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L693)

Whether PrepareForPresentLocked last prepared a frame for generation.

### field `redefinition::FrameGeneration::loggedOffFailure`

[line 694](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L694)

(with the comment of the run above)

### field `redefinition::FrameGeneration::displayWidth`

[line 696](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L696)

(with the comment of the run above)

### field `redefinition::FrameGeneration::displayHeight`

[line 697](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L697)

(with the comment of the run above)

### field `redefinition::FrameGeneration::backBufferFormat`

[line 698](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L698)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamline`

[line 704](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L704)

DLSS-G: whether the owner's swapchain is Streamline's, whether it was
last told to generate, how many frames it generates -- the most the GPU
reports, DLSSGState::numFramesToGenerateMax -- and its last status, for
logging each change once.

### field `redefinition::FrameGeneration::streamlineOn`

[line 705](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L705)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineTagged`

[line 708](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L708)

Whether DLSS-G's inputs are tagged and Streamline holds them, until
StreamlineOffLocked sets the tags to null.

### field `redefinition::FrameGeneration::rateWindowMs`

[line 713](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L713)

The rendered frame rate against fgMinimumFps (Config.h): the frame times of
the packets over two seconds, and whether it is too low for frame
generation now. designedForFps is FSR's provider's, once its context is made.

### field `redefinition::FrameGeneration::rateWindowFrames`

[line 714](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L714)

(with the comment of the run above)

### field `redefinition::FrameGeneration::slowFrame`

[line 719](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L719)

This frame alone took more than half again the minimum's frame time: a
hitch, which the two seconds' average does not catch, and interpolating
across such a gap draws its whole motion into one generated frame.

### field `redefinition::FrameGeneration::slowFrames`

[line 720](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L720)

(with the comment of the run above)

### field `redefinition::FrameGeneration::designedForFps`

[line 721](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L721)

(with the comment of the run above)

### field `redefinition::FrameGeneration::presentCapFps`

[line 722](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L722)

(with the comment of the run above)

### field `redefinition::FrameGeneration::presentCapFactor`

[line 723](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L723)

(with the comment of the run above)

### field `redefinition::FrameGeneration::heldByCap`

[line 724](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L724)

(with the comment of the run above)

### function `redefinition::FrameGeneration::NoteFrameRateLocked(float frameTimeMs)`

[line 725](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L725)

(undocumented)

### field `redefinition::FrameGeneration::streamlineFrames`

[line 727](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L727)

The most frames DLSS-G generates per rendered frame, as its state last said (numFramesToGenerateMax).

### field `redefinition::FrameGeneration::streamlineFramesSet`

[line 729](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L729)

The frames this Present was set to generate, which its state reports on.

### field `redefinition::FrameGeneration::streamlineStatus`

[line 730](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L730)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineStatusKnown`

[line 731](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L731)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineVsyncKnown`

[line 732](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L732)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineDynamicKnown`

[line 738](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L738)

DLSSGState::bIsDynamicMFGSupported as the state of the swapchain said it: whether it is
known, whether it is supported, and which mode the options last set (kDlssgMode\*), for
the log lines that say each once. A "supported" is taken as soon as it is read; a "not
supported" only once DLSS-G has been switched on on the swapchain
(streamlineEverOn), as the state may not report it before the first options.

### field `redefinition::FrameGeneration::streamlineEverOn`

[line 739](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L739)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineDynamicSupported`

[line 740](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L740)

(with the comment of the run above)

### field `redefinition::FrameGeneration::loggedDynamicFallback`

[line 741](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L741)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineModeSet`

[line 742](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L742)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineRetryAfter`

[line 748](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L748)

While its status reports a failure: off, and on again for another look
once this tick count has passed -- "If not, disable DLSS-G and fix the
integration as needed" (ProgrammingGuideDLSS\_G.md 17.0). The status of
a Present that generated only: one it did not says nothing about that.

### field `redefinition::FrameGeneration::streamlineGrace`

[line 751](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L751)

Generating Presents left before a failing status counts, and the status
it was last switched off for.

### field `redefinition::FrameGeneration::streamlineOffStatus`

[line 752](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L752)

(with the comment of the run above)

### field `redefinition::FrameGeneration::loggedFence`

[line 753](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L753)

(with the comment of the run above)

### field `redefinition::FrameGeneration::loggedUnflipped`

[line 754](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L754)

(with the comment of the run above)

### field `redefinition::FrameGeneration::loggedDynamicAsked`

[line 762](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L762)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xess`

[line 771](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L771)

XeSS-FG: whether the owner's swapchain is its, its context, whether it was
last told to generate, the UI composition and debug view last set (-1 none
yet), its last interpolation result, logged once per change, and when a
generation XeSS-FG itself switched off is asked for again.
Its generated frames: the most, as set, and xessFgFrames as last seen, which
a change of sets them anew; its scene change threshold and the other debug
features as last set.

### field `redefinition::FrameGeneration::xessContext`

[line 772](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L772)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessOn`

[line 773](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L773)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessComposition`

[line 774](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L774)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessShowOnly`

[line 775](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L775)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessTagFrames`

[line 776](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L776)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessPresentFailed`

[line 777](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L777)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessThreshold`

[line 778](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L778)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessFramesMost`

[line 779](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L779)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessFrames`

[line 780](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L780)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessFramesSeen`

[line 781](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L781)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessResult`

[line 784](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L784)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessResultKnown`

[line 785](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L785)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessResultsLogged`

[line 786](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L786)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessRetryAfter`

[line 787](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L787)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessTagFailures`

[line 788](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L788)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessMissing`

[line 793](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L793)

The frames in a row without inputs XeSS-FG was kept on for (xessFgGraceFrames),
the sync interval last seen (~0u none yet), the Presents it was handed inputs
for, the number of the last one that carried a reset, and what was said once.

### field `redefinition::FrameGeneration::xessSyncSeen`

[line 797](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L797)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessPresented`

[line 798](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L798)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessResetPresented`

[line 799](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L799)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessLoggedFullscreen`

[line 800](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L800)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessLoggedHudLessSize`

[line 801](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L801)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessLoggedDepthSize`

[line 802](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L802)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessBadLogged`

[line 803](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L803)

(with the comment of the run above)

### field `redefinition::FrameGeneration::frameId`

[line 805](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L805)

(with the comment of the run above)

### field `redefinition::FrameGeneration::capturedFrames`

[line 806](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L806)

(with the comment of the run above)

### field `redefinition::FrameGeneration::loggedFirstDispatch`

[line 807](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L807)

(with the comment of the run above)

### field `redefinition::FrameGeneration::lastInputLogTicks`

[line 808](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration.h#L808)

(with the comment of the run above)

