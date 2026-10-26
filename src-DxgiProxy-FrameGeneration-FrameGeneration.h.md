# src/DxgiProxy/FrameGeneration/FrameGeneration.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h)

## struct `redefinition::SharedTexture`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L31)

One texture both APIs can see: created on D3D11, opened on D3D12 through
an NT handle. Unity's own RenderTextures are not created shareable, so the
managed side's textures are copied into these once per frame.

### field `redefinition::SharedTexture::d3d11`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L35)

The D3D11 texture, a write view on it for the flip (null where none could be made), the D3D12 side
opened from it, and its size and format.

### field `redefinition::SharedTexture::uav`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L36)

(with the comment of the run above)

### field `redefinition::SharedTexture::d3d12`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L37)

(with the comment of the run above)

### field `redefinition::SharedTexture::width`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L38)

(with the comment of the run above)

### field `redefinition::SharedTexture::height`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L39)

(with the comment of the run above)

### field `redefinition::SharedTexture::format`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L40)

(with the comment of the run above)

### function `redefinition::SharedTexture::Create(ID3D11Device * device11 ,ID3D12Device * device12 ,UINT width ,UINT height ,DXGI_FORMAT format)`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L44)

Both sides made anew: the D3D11 texture shareable through an NT handle, opened on D3D12; false where
either fails. A missing write view leaves it unflippable, not invalid.

### function `redefinition::SharedTexture::Reset`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L47)

Both sides released and the size forgotten.

### function `redefinition::SharedTexture::Valid`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L49)

Whether both sides exist.

### function `redefinition::SharedTexture::AsFfx(uint32_t usage ,uint32_t state)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L52)

usage: added to what the resource's description implies; state: the
state the resource is in when FSR reads it.

## struct `redefinition::FramePacket`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L69)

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

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L74)

Size and magic come first. Then follow the frame's index, its render size and whether the history
resets. Next come the jitter and motion vector scale as the upscaler has them. The camera's near and
far planes and vertical field of view follow, and the frame time in milliseconds closes the list.

### field `redefinition::FramePacket::magic`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L75)

(with the comment of the run above)

### field `redefinition::FramePacket::frameIndex`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L76)

(with the comment of the run above)

### field `redefinition::FramePacket::renderWidth`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L77)

(with the comment of the run above)

### field `redefinition::FramePacket::renderHeight`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L78)

(with the comment of the run above)

### field `redefinition::FramePacket::reset`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L79)

(with the comment of the run above)

### field `redefinition::FramePacket::jitterX`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L80)

(with the comment of the run above)

### field `redefinition::FramePacket::jitterY`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L81)

(with the comment of the run above)

### field `redefinition::FramePacket::motionVectorScaleX`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L82)

(with the comment of the run above)

### field `redefinition::FramePacket::motionVectorScaleY`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L83)

(with the comment of the run above)

### field `redefinition::FramePacket::nearPlane`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L84)

(with the comment of the run above)

### field `redefinition::FramePacket::farPlane`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L85)

(with the comment of the run above)

### field `redefinition::FramePacket::verticalFovRadians`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L86)

(with the comment of the run above)

### field `redefinition::FramePacket::frameTimeDeltaMs`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L87)

(with the comment of the run above)

### field `redefinition::FramePacket::position`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L90)

Documented as required: "must contain valid information about the
camera position and orientation within the scene".

### field `redefinition::FramePacket::up`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L91)

(with the comment of the run above)

### field `redefinition::FramePacket::right`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L92)

(with the comment of the run above)

### field `redefinition::FramePacket::forward`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L93)

(with the comment of the run above)

### field `redefinition::FramePacket::viewToClip`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L99)

For DLSS frame generation, as Streamline's common constants want them
(ProgrammingGuide.md 2.11.1): row-major, row vectors, without jitter.
View space looks down +z along forward, the camera basis above, as
Streamline's own helpers build it (sl\_matrix\_helpers.h); clip space is
Direct3D's, with Unity's reversed depth.

### field `redefinition::FramePacket::clipToView`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L100)

(with the comment of the run above)

### field `redefinition::FramePacket::clipToPrevClip`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L101)

(with the comment of the run above)

### field `redefinition::FramePacket::prevClipToClip`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L102)

(with the comment of the run above)

## class `redefinition::FrameGeneration`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L117)

Frame generation fed with KSP's own depth and motion vectors. It runs FSR's through
FidelityFX's swapchain and whichever provider AMD's DLL carries. It runs DLSS-G's through
Streamline's (FrameGenerationDlss.cpp) and XeSS-FG's through Intel's (FrameGenerationXess.cpp).

### function `redefinition::FrameGeneration::Get`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L121)

The one instance, never destroyed: it holds Unity's textures across a swapchain made anew.

### function `redefinition::FrameGeneration::RegisterInputs(ID3D11Resource * depth ,ID3D11Resource * motionVectors ,ID3D11Resource * hudLess)`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L131)

From the managed side. These take the lock themselves.

Depth and motion vectors at render size, and the HUD-less image: the
backbuffer as the managed side copied it at the end of the last
scene camera, before any UI. All three are Unity RenderTextures and
are copied -- flipped, see fgFlipInputs -- into shared textures at
Present time, when everything Unity drew this frame has been
submitted.

### function `redefinition::FrameGeneration::SetEnabled(bool enabled)`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L134)

The mod's switch, every frame; takes the lock only when it changes, and logs the change.

### function `redefinition::FrameGeneration::SetMultiplier(int multiplier ,bool dynamic)`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L142)

The multiplier the mod asks for, live, as the switch is. It is the frames shown per rendered
frame, 2 and up, or 0 for none. With 0, dlssgFrames and xessFgFrames in the ini and the most
the GPU allows decide. The second argument asks for DLSS-G's Dynamic Multi Frame Generation,
which takes the place of the multiplier where Streamline says it is supported.
The multiplier is never more than the technique that runs allows (StreamlineMultiplierMost,
XessFramesMost), and it is fewer where the display cannot show so many.

### function `redefinition::FrameGeneration::AskedMultiplier`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L144)

The multiplier asked for (SetMultiplier), 0 for none.

### function `redefinition::FrameGeneration::AskedDynamic`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L146)

Whether Dynamic Multi Frame Generation is asked for, from the same packed value.

### function `redefinition::FrameGeneration::OnFramePacket(const void * data)`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L150)

From the render thread, with the packet the managed side sent for
this frame.

### function `redefinition::FrameGeneration::Enabled`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L153)

Whether the mod wants frame generation on (SetEnabled).

### function `redefinition::FrameGeneration::HeldOffForRate`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L157)

Whether the rendered frame rate holds frame generation off (fgMinimumFps).
From any thread: the status line asks it.

### function `redefinition::FrameGeneration::SetPresentCapLocked(double capFps ,uint32_t shownPerRendered)`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L165)

From the present path, under the context lock, before each frame is prepared. It sets the
most frames a second the swapchain shows (the refresh rate over the sync interval, 0 without
V-Sync) and how many it shows for each rendered frame while generating. Under V-Sync frame
generation itself slows the game to the cap over that factor. Where that lies below the
minimum, frame generation holds off for as long as the cap stands. Otherwise it would turn
on, slow the game below the minimum and turn off again.

### function `redefinition::FrameGeneration::MinimumFpsLocked`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L169)

The minimum rendered frame rate (fgMinimumFps, else the provider's), under the
context lock.

### function `redefinition::FrameGeneration::GeneratedLastPresent`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L173)

Whether the last Present was prepared for a generated frame, for the
proxy's frame limit, which is taken outside the context lock.

### function `redefinition::FrameGeneration::ContextSize(UINT & width ,UINT & height)`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L178)

The display size the current context was made for, or false when
there is none. Reported, so that a context left at an old size shows
as exactly that.

### function `redefinition::FrameGeneration::ContextAsync`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L182)

Whether the current context runs its work on the swapchain's compute
queue (fgAsyncWorkloads).

### function `redefinition::FrameGeneration::RequestCheck`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L188)

The mod asks for the HUD-less and motion vector check at once, rather than
after reportSeconds: a fast camera turn, with its Debug switch on. The
request is good for kCheckRequestMs; a check that cannot start by then is
dropped with a line, never run later on frames without the turn.

### function `redefinition::FrameGeneration::StartInputDump(int frames ,const std wstring & folder)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L193)

The inputs of frames consecutive frames, as frame generation receives them,
written into folder (FrameGenerationDump.cpp): from the first frame the camera
turns by more than kDumpTurnDegrees, or after kDumpWaitFrames frames without.

### field `redefinition::FrameGeneration::kDumpTurnDegrees`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L195)

The turn in degrees between two frames that starts a dump, and how many frames it waits for one.

### field `redefinition::FrameGeneration::kDumpWaitFrames`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L196)

(with the comment of the run above)

### field `redefinition::FrameGeneration::kContextFine`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L199)

How the last attempt to make the context went (EnsureContextLocked).

### field `redefinition::FrameGeneration::kContextRetrying`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L200)

failed; tried again once a second while frames arrive

### field `redefinition::FrameGeneration::kContextStands`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L201)

failed for good; not tried again before a new

### function `redefinition::FrameGeneration::ContextFailing`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L204)

swapchain, an ini rebuild or RetryContext --
or a resize, if it stands only for lasting

### function `redefinition::FrameGeneration::RetryContext`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L208)

The player switched frame generation on, or a new scene began: a
context that could not be made gets another try at once.

### function `redefinition::FrameGeneration::HasInputs`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L211)

Whether depth and motion vectors have their shared textures in this frame's slot.

### function `redefinition::FrameGeneration::HasHudLess`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L213)

Whether the HUD-less copy has its shared texture in this frame's slot.

### function `redefinition::FrameGeneration::LastHudLessCheck(float & direct ,float & mirrored)`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L219)

The share of the frame that differed from its HUD-less copy at the
last completed check, compared directly and with the copy mirrored
vertically. Negative while no check has completed. The smaller of
the two is the orientation FSR should be given.

### function `redefinition::FrameGeneration::Attach(const void * owner ,ID3D11Device * device11 ,ID3D11DeviceContext * context11 ,ID3D12Device * device12 ,UINT displayWidth ,UINT displayHeight ,DXGI_FORMAT backBufferFormat)`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L229)

From the swapchain proxy, which owns both devices.

The proxy passes itself as owner. Only the owner may register its
backbuffer, release it or detach, so a proxy whose Initialise failed
cannot tear down the state of the one that presents. Unity makes one
swapchain per window and resizes it; two proxies presenting at once are
not handled beyond that. A new owner gets the textures Unity registered
shared again on its devices, and an earlier owner's context goes.

### function `redefinition::FrameGeneration::RegisterBackBuffer(const void * owner ,ID3D11Texture2D * backBuffer)`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L237)

The texture Unity renders into as its backbuffer, at creation and
after every resize. Its description is the display size and format
frame generation works at, and the HUD-less shared texture is made
in that format so FSR compares like with like.

### function `redefinition::FrameGeneration::ReleaseBackBuffer(const void * owner ,void * swapChain)`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L242)

Before the swapchain resizes. The frame generation context is made for
one display size, so it goes -- switched off on the swapchain first,
AMD's order -- and the old backbuffer is let go.

### function `redefinition::FrameGeneration::CaptureForPresent(unsigned int slot)`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L253)

At Present, before the proxy flushes D3D11: this frame's inputs into
the shared textures of the given slot, then the check.

Two slots, used alternately. FSR reads a slot during the Present that
follows the copy; the proxy makes D3D11 wait, before writing a slot,
for the Present that last read it -- two frames back, long finished.
With a single slot the wait would be for the previous frame's
interpolation, serialising rendering and interpolation on the GPU
(measured: 11 ms per frame became 15).

### function `redefinition::FrameGeneration::Detach(const void * owner ,void * swapChain)`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L258)

The swapchain is passed so frame generation can be switched off on it
before the context goes -- AMD's shutdown order. Null when the
swapchain is not FidelityFX's.

### function `redefinition::FrameGeneration::ContextMutex`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L265)

The API documents which of its calls must be externally synchronised,
and the swapchain's Present is one of them once a frame generation
callback is configured. The proxy therefore holds this across both the
prepare dispatch and the present; the symptoms of not doing so are
listed as crashes, visual artefacts and infinite waits.

### function `redefinition::FrameGeneration::RebuildContextLocked(void * swapChain)`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L269)

Caller must hold ContextMutex. The context goes, and failed attempts
with it, for the ini that changed how it is made.

### function `redefinition::FrameGeneration::PrepareForPresentLocked(void * swapChain ,ID3D12GraphicsCommandList * commandList)`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L273)

Caller must hold ContextMutex. Returns false when anything is missing,
in which case presentation carries on without interpolation.

### function `redefinition::FrameGeneration::CancelPreparedLocked(void * swapChain ,const char * reason)`

[line 278](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L278)

Caller must hold ContextMutex. The frame prepared for this Present is not
going out as prepared -- its copy failed --: frame generation is told off,
so the Present does not interpolate from inputs that were never executed.

### function `redefinition::FrameGeneration::ReleaseRetiredLocked(uint64_t lastSignalled ,uint64_t completedAtStart ,uint64_t completedNow ,ffxContext * swapChainContext)`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L286)

Shared inputs replaced by RegisterInputs -- a mode change, a new rig
-- are kept until the GPU has finished every frame that can read
them (RetireLocked). The proxy calls this once per Present, under
ContextMutex, with the frame fence value it signalled last, the one
the GPU had completed when this Present began, the one it has
completed now, and FidelityFX's swapchain context, or null.

### function `redefinition::FrameGeneration::RetiredCount`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L290)

Replaced inputs still waiting for the GPU, for the status line.

### function `redefinition::FrameGeneration::CheckMotionSize(UINT & width ,UINT & height)`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L295)

The size of the check's motion vector staging texture, 0 x 0 while
there is none -- for the status line, where the harness sees that it
follows the inputs.

### function `redefinition::FrameGeneration::PacedByVSyncLocked`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L305)

Whether presentation should be paced by VSync: for as long as frame generation is on and has
a context, not only on the frames it dispatches. A frame without inputs (a scene change, the
map, a missed capture) presented with another sync interval mixes paced and unpaced
presents, and AMD notes that changing VSync resets pacing. AMD's swapchain paces by the sync
interval. With VSync it "will slow down the application to half refresh rate, so every
interpolated and real frame gets displayed for one refresh". Without it, in a window, "not
all frames generated will get displayed" (frame-interpolation-swap-chain.md). Caller must
hold ContextMutex.

### function `redefinition::FrameGeneration::UseStreamline(const void * caller)`

[line 312](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L312)

---- DLSS frame generation (Streamline.h, FrameGenerationDlss.cpp) ----

Which frame generation the owner's swapchain presents with, said once
after Attach and before its first Present. The inputs, the packet and
the check are the same for both; only what they are handed to differs.

### function `redefinition::FrameGeneration::PrepareStreamlineLocked(uint32_t frameIndex ,const std function uint32_t & maxFrames ,const char * holdOff)`

[line 320](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L320)

Caller must hold ContextMutex. Sets this Present's constants, tags and options for DLSS-G
under its frame index. Generation is on when this frame's own inputs and packet arrived
flipped to the screen's orientation, the mod wants it and its status allows. It is off
otherwise, off without an index (0), and off with the reason holdOff where it is given.
It asks for at most maxFrames() generated frames, and only for a Present that generates.
It asks for fewer where the GPU offers fewer. Returns whether this frame generates.

### function `redefinition::FrameGeneration::StreamlineOffLocked(const char * reason)`

[line 327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L327)

Caller must hold ContextMutex. DLSS-G off from the next Present on,
with the reason in the log -- none for nullptr; returns whether it was
on. The owner's swapchain may be one made before this owner's
(Attach). The inputs' tags are set to null with it.

### field `redefinition::FrameGeneration::StreamlinePresent::presented`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L339)

The frames presented, and the fence and value of DLSS-G's work on the inputs.

### field `redefinition::FrameGeneration::StreamlinePresent::inputsFence`

[line 340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L340)

(with the comment of the run above)

### field `redefinition::FrameGeneration::StreamlinePresent::inputsFenceValue`

[line 341](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L341)

(with the comment of the run above)

### field `redefinition::FrameGeneration::StreamlinePresent::statusOk`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L343)

DLSS-G on for this Present, and its status fine.

### function `redefinition::FrameGeneration::ReadStreamlineStateLocked`

[line 349](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L349)

Caller must hold ContextMutex. After Present: DLSS-G's state -- how many
frames it may generate, its status -- for the next frame, the log and
the status line.

### function `redefinition::FrameGeneration::NoteDynamicSupportLocked(bool supported ,uint32_t framesMax)`

[line 355](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L355)

Caller must hold ContextMutex. What DLSS-G's state says of Dynamic Multi Frame
Generation (DLSSGState::bIsDynamicMFGSupported), kept for the mode to set and
logged once per swapchain, with the reasons Streamline's guide gives for a
system that does not support it.

### function `redefinition::FrameGeneration::StreamlineMultiplier`

[line 359](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L359)

Frames shown per rendered frame while DLSS-G generates: 2 for one
generated frame, and so on. 0 while it does not.

### function `redefinition::FrameGeneration::StreamlineMultiplierMost`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L364)

The most frames shown per rendered frame DLSS-G allows here, 0 until the first state. It is
what DLSS-G's state says the GPU and the package offer, a generated frame more. From any
thread: the mod's row asks.

### function `redefinition::FrameGeneration::StreamlineDynamicSupport`

[line 370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L370)

Whether DLSS-G supports Dynamic Multi Frame Generation: -1 not known yet, 0 no, 1 yes.

### function `redefinition::FrameGeneration::StreamlineDynamicActive`

[line 372](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L372)

Whether DLSS-G generates in the dynamic mode now.

### function `redefinition::FrameGeneration::StreamlineVsyncSupported`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L377)

Whether this build of DLSS-G presents with V-Sync while it generates
(DLSSGState::bIsVsyncSupportAvailable), as its last state said; true
before the first. From any thread: the mod's settings ask it too.

### function `redefinition::FrameGeneration::UseXess(const void * caller ,xefg Handle context ,uint32_t framesMost)`

[line 383](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L383)

---- XeSS frame generation (XessFg.h, FrameGenerationXess.cpp) ----

As UseStreamline, with the owner's XeSS-FG context and the generated frames
per rendered its swapchain was made for, the most it can be set to.

### function `redefinition::FrameGeneration::PrepareXessLocked(uint32_t presentId ,const char * holdOff ,IDXGISwapChain * chain nullptr ,UINT presentSync)`

[line 393](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L393)

Caller must hold ContextMutex. Sets this Present's XeSS-FG resources and constants under
presentId, the frame id in XeLL's markers, as Intel asks. Generation is on when this
frame's inputs and packet arrived flipped to screen orientation, the mod wants it and
the frame rate allows. Otherwise, or without an id (0), it is off with the reason holdOff
where given. A frame without inputs keeps it on for xessFgGraceFrames in a row.
The chain (XeSS-FG's swapchain) is asked for exclusive full screen where switching on is
refused. The presentSync is this Present's sync interval, whose change xessFgResetOnChange
takes. Returns whether it generates.

### function `redefinition::FrameGeneration::XessOffLocked(const char * reason)`

[line 398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L398)

Caller must hold ContextMutex. XeSS-FG off from the next Present on, with
the reason in the log -- none for nullptr; returns whether it was on.

### function `redefinition::FrameGeneration::ReadXessStateLocked(IDXGISwapChain * chain nullptr)`

[line 403](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L403)

Caller must hold ContextMutex. After Present: the frames XeSS-FG sent to be
presented in it, 0 where it does not say, and its interpolation's result
for the log.

### function `redefinition::FrameGeneration::XessMultiplier`

[line 407](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L407)

Frames shown per rendered frame while XeSS-FG generates, 2 for one generated
frame, and so on; 0 while it does not.

### function `redefinition::FrameGeneration::XessFrames`

[line 412](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L412)

The frames XeSS-FG generates per rendered frame as set now (xessFgFrames),
and the most its swapchain was made for; 0 without its swapchain. From any
thread.

### function `redefinition::FrameGeneration::XessFramesMost`

[line 414](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L414)

The most generated frames per rendered its swapchain was made for; 0 without one.

### function `redefinition::FrameGeneration::XessOnLocked`

[line 417](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L417)

Caller must hold ContextMutex. Whether XeSS-FG was last told to generate.

### function `redefinition::FrameGeneration::XessCounts(unsigned int & off ,unsigned int & on ,unsigned int & refused)`

[line 421](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L421)

How often XeSS-FG was switched off and on, and how often its inputs were
refused, since its swapchain was made, for the harness. From any thread.

### function `redefinition::FrameGeneration::FrameGeneration`

[line 430](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L430)

Only Get makes it.

### function `redefinition::FrameGeneration::NoteExclusiveFullScreen(IDXGISwapChain * chain)`

[line 434](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L434)

Once, where XeSS-FG would not switch on or off by itself: whether the
swapchain is in exclusive full screen, which it cannot generate in.

### function `redefinition::FrameGeneration::EnsureContextLocked`

[line 438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L438)

FSR's frame generation context made, unless it exists; after a failure at most once a second, and not
while one stands.

### function `redefinition::FrameGeneration::DestroyContextLocked(void * swapChain)`

[line 439](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L439)

(documented at its other declaration)

### function `redefinition::FrameGeneration::ForgetContextFailuresLocked`

[line 445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L445)

Forgets failed context attempts, standing ones too: a new swapchain or
ini may be what they needed. From Attach, Detach, RebuildContextLocked,
RetryContext and a success, and from a resize for a failure that stands
only for lasting (contextEscalated): a resize mends none of the codes
that stand by themselves.

### function `redefinition::FrameGeneration::AttemptWaitingLocked(ULONGLONG now)`

[line 450](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L450)

Whether no attempt to make the context may be made now: one stands, or
the last failed less than a second ago. EnsureContextLocked and
CaptureForPresent ask the same.

### function `redefinition::FrameGeneration::ConfigureOffLocked(void * swapChain ,const char * reason)`

[line 451](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L451)

(documented at its other declaration)

### function `redefinition::FrameGeneration::LogInputsLocked`

[line 452](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L452)

(documented at its other declaration)

### field `redefinition::FrameGeneration::Input::unity`

[line 458](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L458)

Unity's texture, a typed view on it for the flip, its two shared slots, and its name for the log.

### field `redefinition::FrameGeneration::Input::unityView`

[line 459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L459)

(with the comment of the run above)

### field `redefinition::FrameGeneration::Input::buffers`

[line 460](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L460)

(with the comment of the run above)

### field `redefinition::FrameGeneration::Input::name`

[line 461](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L461)

(with the comment of the run above)

### function `redefinition::FrameGeneration::S(Input & input)`

[line 465](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L465)

The slot in use this frame.

### function `redefinition::FrameGeneration::S(const Input & input)`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L466)

(documented at its other declaration)

### field `redefinition::FrameGeneration::slot`

[line 468](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L468)

This frame's slot, 0 or 1, set by CaptureForPresent.

### field `redefinition::FrameGeneration::contextAsync`

[line 472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L472)

Whether the context was made with async workload support
(fgAsyncWorkloads in Config.h), which it is then configured with.

### field `redefinition::FrameGeneration::kCheckRequestMs`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L474)

(with the comment of the run above)

### field `redefinition::FrameGeneration::contextRetryAfter`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L480)

A context that could not be made is not tried again before
contextRetryAfter (GetTickCount64), which only a success and
RetryContext clear; failures in a row are counted, for the log and for
kAttemptsBeforeStanding.

### field `redefinition::FrameGeneration::contextFailures`

[line 481](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L481)

(with the comment of the run above)

### field `redefinition::FrameGeneration::kAttemptsBeforeStanding`

[line 483](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L483)

(with the comment of the run above)

### field `redefinition::FrameGeneration::contextEscalated`

[line 486](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L486)

Whether a standing failure stands for lasting kAttemptsBeforeStanding
rather than by its code.

### function `redefinition::FrameGeneration::CreateInputLocked(Input & input ,ID3D11Resource * unity ,DXGI_FORMAT sharedFormat)`

[line 490](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L490)

Both slots of an input made anew for Unity's texture, the old ones retired; false where it is no 2D
texture or a slot cannot be made.

### function `redefinition::FrameGeneration::ShareInputsLocked(ID3D11Resource * newDepth ,ID3D11Resource * newMotion ,ID3D11Resource * newHudLess)`

[line 492](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L492)

The three of them shared on the devices attached (RegisterInputs, Attach).

### function `redefinition::FrameGeneration::CopyInputLocked(Input & input ,bool flip)`

[line 494](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L494)

Unity's texture into this frame's slot, flipped where flip is asked and possible, copied otherwise.

### field `redefinition::FrameGeneration::Retired::texture`

[line 502](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L502)

The texture, and the frame fence value after which it may go.

### field `redefinition::FrameGeneration::Retired::releaseAfter`

[line 503](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L503)

(with the comment of the run above)

### field `redefinition::FrameGeneration::retired`

[line 506](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L506)

The retired textures, and how many retirements were logged (at most ten).

### field `redefinition::FrameGeneration::retiredLogged`

[line 507](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L507)

(with the comment of the run above)

### function `redefinition::FrameGeneration::RetireLocked(SharedTexture & texture)`

[line 508](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L508)

(documented at its other declaration)

### function `redefinition::FrameGeneration::EnsureFlipLocked`

[line 513](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L513)

The vertical flip: a compute shader compiled at run time from the
system's D3DCompiler, one variant per channel count. Absent, the
inputs are copied unflipped and the log says so.

### function `redefinition::FrameGeneration::CanFlipLocked(Input & input)`

[line 516](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L516)

Whether an input has what a flip needs: a variant for its format, a view
on Unity's texture and a write view on the shared one.

### function `redefinition::FrameGeneration::FlipLocked(Input & input)`

[line 518](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L518)

The input flipped vertically into its shared slot by the compute shader; false where it cannot be.

### function `redefinition::FrameGeneration::CheckHudLessLocked(bool copied)`

[line 520](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L520)

(documented at its other declaration)

### function `redefinition::FrameGeneration::DumpInputsLocked(bool copied)`

[line 521](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L521)

(documented at its other declaration)

### function `redefinition::FrameGeneration::SplitUiLocked`

[line 526](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L526)

DLSS-G's UI plane (FrameGenerationUi.cpp, dlssgUiRecomposition): UI colour and alpha
made at Present from the presented frame and the HUD-less copy, into two shared
textures used alternately like the inputs. uiPlaneFresh: this Present's was made.

### function `redefinition::FrameGeneration::EnsureUiPlaneLocked`

[line 528](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L528)

The two planes and the frame copy at the backbuffer's size and format; a size that failed is not tried again.

### function `redefinition::FrameGeneration::EnsureUiShaderLocked(bool minimal ,float thresholdLevels)`

[line 531](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L531)

The plane's compute shader compiled for the mode and threshold asked, unless it already is; a failure
is not tried again for the same pair.

### function `redefinition::FrameGeneration::ReleaseUiPlaneLocked`

[line 533](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L533)

The planes retired, as the inputs are, and the views and the frame copy released.

### function `redefinition::FrameGeneration::ResetUiLocked`

[line 536](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L536)

Everything of the plane and its shader, for a device or swapchain made anew: the
objects belong to the devices they were made on.

### field `redefinition::FrameGeneration::uiPlane`

[line 538](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L538)

The two UI planes, and the copy of the presented frame they are made from with its view and format.

### field `redefinition::FrameGeneration::uiFrameCopy`

[line 539](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L539)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiFrameView`

[line 540](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L540)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiFrameFormat`

[line 541](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L541)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiHudLessView`

[line 543](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L543)

A view on each slot's HUD-less texture, and the texture it was made for.

### field `redefinition::FrameGeneration::uiHudLessTexture`

[line 544](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L544)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiShader`

[line 545](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L545)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiShaderMinimal`

[line 546](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L546)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiShaderThreshold`

[line 547](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L547)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiUnavailable`

[line 548](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L548)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiPlaneFresh`

[line 549](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L549)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiPlaneFailed`

[line 552](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L552)

The size and format a plane could not be made for: not tried (and not logged) again
until the backbuffer changes.

### field `redefinition::FrameGeneration::uiPlaneFailedWidth`

[line 553](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L553)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiPlaneFailedHeight`

[line 554](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L554)

(with the comment of the run above)

### field `redefinition::FrameGeneration::uiPlaneFailedFormat`

[line 555](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L555)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineUiSet`

[line 557](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L557)

Whether the options last set asked for recomposition, for the log line that says each change once.

### field `redefinition::FrameGeneration::DumpFrame::packet`

[line 565](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L565)

The frame's packet, whether its inputs were flipped, and the copies of colour, depth, motion and frame.

### field `redefinition::FrameGeneration::DumpFrame::flipped`

[line 566](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L566)

(with the comment of the run above)

### field `redefinition::FrameGeneration::DumpFrame::staging`

[line 567](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L567)

(with the comment of the run above)

### field `redefinition::FrameGeneration::dumpTaken`

[line 570](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L570)

The frames taken so far.

### field `redefinition::FrameGeneration::dumpReady`

[line 574](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L574)

The staging textures for the frames to take, made while the dump waits for
the camera to turn: made in the frames taken, thirty-two textures of up to
33 MB slowed exactly the frames the dump is about.

### field `redefinition::FrameGeneration::DumpFile::path`

[line 581](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L581)

Where it goes, and its rows without the mapping's padding.

### field `redefinition::FrameGeneration::DumpFile::bytes`

[line 582](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L582)

(with the comment of the run above)

### field `redefinition::FrameGeneration::dumpFiles`

[line 586](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L586)

The files read back so far, frames.txt's text, the textures read back, the frames still to take, and the
folder written into.

### field `redefinition::FrameGeneration::dumpText`

[line 587](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L587)

(with the comment of the run above)

### field `redefinition::FrameGeneration::dumpRead`

[line 588](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L588)

(with the comment of the run above)

### field `redefinition::FrameGeneration::dumpToTake`

[line 589](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L589)

(with the comment of the run above)

### field `redefinition::FrameGeneration::dumpFolder`

[line 590](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L590)

(with the comment of the run above)

### field `redefinition::FrameGeneration::dumpWaited`

[line 592](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L592)

Waiting for the camera to turn: frames waited, and the last frame's forward.

### field `redefinition::FrameGeneration::dumpHaveForward`

[line 593](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L593)

(with the comment of the run above)

### field `redefinition::FrameGeneration::dumpForward`

[line 594](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L594)

(with the comment of the run above)

### function `redefinition::FrameGeneration::CreateCheckTexturesLocked`

[line 597](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L597)

The check's staging textures at the backbuffer's size, depth and motion vectors where their formats are
the rig's; false, with the check off, for a backbuffer it cannot compare.

### function `redefinition::FrameGeneration::ReleaseCheckLocked`

[line 599](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L599)

The check's staging textures released, and a check in progress dropped.

### function `redefinition::FrameGeneration::EvaluateCheckLocked(const D3D11_MAPPED_SUBRESOURCE & presented ,const D3D11_MAPPED_SUBRESOURCE & snapshot ,const D3D11_MAPPED_SUBRESOURCE * depthRows ,UINT width ,UINT height ,UINT depthWidth ,UINT depthHeight)`

[line 603](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L603)

Sizes are those of the staging textures that were mapped, never the
inputs': a mode change replaces the inputs, and reading a mapping by
another texture's size runs off its end.

### function `redefinition::FrameGeneration::EvaluateMotionLocked(const D3D11_MAPPED_SUBRESOURCE & presented ,const D3D11_MAPPED_SUBRESOURCE & snapshot ,const D3D11_MAPPED_SUBRESOURCE & previous ,const D3D11_MAPPED_SUBRESOURCE & motionRows ,UINT width ,UINT height ,UINT motionWidth ,UINT motionHeight)`

[line 607](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L607)

(documented at its other declaration)

### field `redefinition::FrameGeneration::mutex`

[line 615](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L615)

The context lock (ContextMutex): held by the present path, the render thread's packets and the calls from
the managed side.

### field `redefinition::FrameGeneration::owner`

[line 618](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L618)

The swapchain proxy attached and its devices, which the shared textures are made on.

### field `redefinition::FrameGeneration::device11`

[line 619](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L619)

(with the comment of the run above)

### field `redefinition::FrameGeneration::context11`

[line 620](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L620)

(with the comment of the run above)

### field `redefinition::FrameGeneration::device12`

[line 621](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L621)

(with the comment of the run above)

### field `redefinition::FrameGeneration::depth`

[line 624](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L624)

The three registered inputs, each with its two shared slots.

### field `redefinition::FrameGeneration::motion`

[line 625](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L625)

(with the comment of the run above)

### field `redefinition::FrameGeneration::hudLess`

[line 626](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L626)

(with the comment of the run above)

### field `redefinition::FrameGeneration::packet`

[line 631](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L631)

The frame's packet, and whether one arrived since the last Present.
Without one -- after a scene change, in a menu -- interpolation would use
the inputs of an earlier frame.

### field `redefinition::FrameGeneration::packetFresh`

[line 632](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L632)

(with the comment of the run above)

### field `redefinition::FrameGeneration::inputsCopied`

[line 633](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L633)

(with the comment of the run above)

### field `redefinition::FrameGeneration::flippedLastCopy`

[line 634](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L634)

(with the comment of the run above)

### field `redefinition::FrameGeneration::packetsRejected`

[line 635](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L635)

(with the comment of the run above)

### field `redefinition::FrameGeneration::backBuffer11`

[line 639](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L639)

The texture Unity renders into as its backbuffer. Owned by the proxy,
held here between RegisterBackBuffer calls.

### field `redefinition::FrameGeneration::hudLessCaptures`

[line 641](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L641)

(with the comment of the run above)

### field `redefinition::FrameGeneration::lastUsedHudLess`

[line 642](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L642)

(with the comment of the run above)

### field `redefinition::FrameGeneration::hudLessStatesLogged`

[line 643](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L643)

(with the comment of the run above)

### field `redefinition::FrameGeneration::flipShaders`

[line 646](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L646)

The flip shaders, by channel count: float, float2, float4.

### field `redefinition::FrameGeneration::flipReady`

[line 647](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L647)

(with the comment of the run above)

### field `redefinition::FrameGeneration::flipUnavailable`

[line 648](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L648)

(with the comment of the run above)

### field `redefinition::FrameGeneration::loggedFlipMissing`

[line 649](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L649)

(with the comment of the run above)

### field `redefinition::FrameGeneration::checkPresented`

[line 653](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L653)

The check: staging copies, read back without ever waiting on the
GPU.

### field `redefinition::FrameGeneration::checkSnapshot`

[line 654](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L654)

(with the comment of the run above)

### field `redefinition::FrameGeneration::checkPrevious`

[line 655](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L655)

(with the comment of the run above)

### field `redefinition::FrameGeneration::checkDepth`

[line 656](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L656)

(with the comment of the run above)

### field `redefinition::FrameGeneration::checkMotion`

[line 657](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L657)

(with the comment of the run above)

### field `redefinition::FrameGeneration::checkHavePrevious`

[line 661](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L661)

The check spans two frames: the HUD-less copy of one, then the copy,
backbuffer, depth and motion vectors of the next, so the motion
vectors can be tested by reprojecting one onto the other.

### field `redefinition::FrameGeneration::checkPending`

[line 662](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L662)

(with the comment of the run above)

### field `redefinition::FrameGeneration::checkPacket`

[line 665](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L665)

The packet and orientation of the check's second frame, whose copies are
read back frames later.

### field `redefinition::FrameGeneration::checkFlipped`

[line 666](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L666)

(with the comment of the run above)

### field `redefinition::FrameGeneration::checkBroken`

[line 667](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L667)

(with the comment of the run above)

### field `redefinition::FrameGeneration::lastCheckTicks`

[line 668](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L668)

(with the comment of the run above)

### field `redefinition::FrameGeneration::lastDirect`

[line 669](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L669)

(with the comment of the run above)

### field `redefinition::FrameGeneration::lastMirrored`

[line 670](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L670)

(with the comment of the run above)

### field `redefinition::FrameGeneration::context`

[line 672](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L672)

(with the comment of the run above)

### field `redefinition::FrameGeneration::contextCreated`

[line 673](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L673)

(with the comment of the run above)

### field `redefinition::FrameGeneration::contextSwapChain`

[line 676](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L676)

The swapchain the context was last configured on, which it is switched
off on before it goes.

### field `redefinition::FrameGeneration::contextWidth`

[line 677](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L677)

(with the comment of the run above)

### field `redefinition::FrameGeneration::contextHeight`

[line 678](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L678)

(with the comment of the run above)

### field `redefinition::FrameGeneration::configuredOn`

[line 685](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L685)

Whether FSR was last told to generate frames. Coming back on is a
discontinuity FSR has to be told about; see PrepareForPresentLocked.

### field `redefinition::FrameGeneration::generatedLastPresent`

[line 689](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L689)

Whether the last Present was prepared for generation, by PrepareForPresentLocked,
PrepareStreamlineLocked or PrepareXessLocked.

### field `redefinition::FrameGeneration::loggedOffFailure`

[line 690](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L690)

(with the comment of the run above)

### field `redefinition::FrameGeneration::displayWidth`

[line 692](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L692)

(with the comment of the run above)

### field `redefinition::FrameGeneration::displayHeight`

[line 693](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L693)

(with the comment of the run above)

### field `redefinition::FrameGeneration::backBufferFormat`

[line 694](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L694)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamline`

[line 700](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L700)

DLSS-G: whether the owner's swapchain is Streamline's, whether it was
last told to generate, how many frames it generates -- the most the GPU
reports, DLSSGState::numFramesToGenerateMax -- and its last status, for
logging each change once.

### field `redefinition::FrameGeneration::streamlineOn`

[line 701](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L701)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineTagged`

[line 704](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L704)

Whether DLSS-G's inputs are tagged and Streamline holds them, until
StreamlineOffLocked sets the tags to null.

### field `redefinition::FrameGeneration::rateWindowMs`

[line 709](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L709)

The rendered frame rate against fgMinimumFps (Config.h): the frame times of
the packets over two seconds, and whether it is too low for frame
generation now. designedForFps is FSR's provider's, once its context is made.

### field `redefinition::FrameGeneration::rateWindowFrames`

[line 710](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L710)

(with the comment of the run above)

### field `redefinition::FrameGeneration::slowFrame`

[line 715](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L715)

This frame alone took more than half again the minimum's frame time: a
hitch, which the two seconds' average does not catch, and interpolating
across such a gap draws its whole motion into one generated frame.

### field `redefinition::FrameGeneration::slowFrames`

[line 716](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L716)

(with the comment of the run above)

### field `redefinition::FrameGeneration::designedForFps`

[line 717](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L717)

(with the comment of the run above)

### field `redefinition::FrameGeneration::presentCapFps`

[line 718](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L718)

(with the comment of the run above)

### field `redefinition::FrameGeneration::presentCapFactor`

[line 719](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L719)

(with the comment of the run above)

### field `redefinition::FrameGeneration::heldByCap`

[line 720](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L720)

(with the comment of the run above)

### function `redefinition::FrameGeneration::NoteFrameRateLocked(float frameTimeMs)`

[line 721](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L721)

(documented at its other declaration)

### field `redefinition::FrameGeneration::streamlineFrames`

[line 723](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L723)

The most frames DLSS-G generates per rendered frame, as its state last said (numFramesToGenerateMax).

### field `redefinition::FrameGeneration::streamlineFramesSet`

[line 725](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L725)

The frames this Present was set to generate, which its state reports on.

### field `redefinition::FrameGeneration::streamlineStatus`

[line 726](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L726)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineStatusKnown`

[line 727](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L727)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineVsyncKnown`

[line 728](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L728)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineDynamicKnown`

[line 734](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L734)

DLSSGState::bIsDynamicMFGSupported as the state of the swapchain said it: whether it is
known, whether it is supported, and which mode the options last set (kDlssgMode\*), for
the log lines that say each once. A "supported" is taken as soon as it is read; a "not
supported" only once DLSS-G has been switched on on the swapchain
(streamlineEverOn), as the state may not report it before the first options.

### field `redefinition::FrameGeneration::streamlineEverOn`

[line 735](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L735)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineDynamicSupported`

[line 736](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L736)

(with the comment of the run above)

### field `redefinition::FrameGeneration::loggedDynamicFallback`

[line 737](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L737)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineModeSet`

[line 738](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L738)

(with the comment of the run above)

### field `redefinition::FrameGeneration::streamlineRetryAfter`

[line 744](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L744)

While its status reports a failure: off, and on again for another look
once this tick count has passed -- "If not, disable DLSS-G and fix the
integration as needed" (ProgrammingGuideDLSS\_G.md 17.0). The status of
a Present that generated only: one it did not says nothing about that.

### field `redefinition::FrameGeneration::streamlineGrace`

[line 747](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L747)

Generating Presents left before a failing status counts, and the status
it was last switched off for.

### field `redefinition::FrameGeneration::streamlineOffStatus`

[line 748](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L748)

(with the comment of the run above)

### field `redefinition::FrameGeneration::loggedFence`

[line 749](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L749)

(with the comment of the run above)

### field `redefinition::FrameGeneration::loggedUnflipped`

[line 750](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L750)

(with the comment of the run above)

### field `redefinition::FrameGeneration::loggedDynamicAsked`

[line 758](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L758)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xess`

[line 766](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L766)

XeSS-FG state. It holds whether the owner's swapchain is its, its context and whether it was
last told to generate. It holds the UI composition and debug view last set (-1 none yet).
It holds its last interpolation result, logged once per change. It holds when a generation
that XeSS-FG itself switched off is asked for again. For its generated frames it holds the
most, as set, and xessFgFrames as last seen. A change of the asked number sets the frames
anew. The scene change threshold and the other debug features are kept as last set.

### field `redefinition::FrameGeneration::xessContext`

[line 767](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L767)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessOn`

[line 768](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L768)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessComposition`

[line 769](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L769)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessShowOnly`

[line 770](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L770)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessTagFrames`

[line 771](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L771)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessPresentFailed`

[line 772](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L772)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessThreshold`

[line 773](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L773)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessFramesMost`

[line 774](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L774)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessFrames`

[line 775](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L775)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessFramesSeen`

[line 776](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L776)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessResult`

[line 779](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L779)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessResultKnown`

[line 780](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L780)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessResultsLogged`

[line 781](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L781)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessRetryAfter`

[line 782](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L782)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessTagFailures`

[line 783](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L783)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessMissing`

[line 789](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L789)

The frames in a row without inputs XeSS-FG was kept on for (xessFgGraceFrames).
The next fields are the sync interval last seen (~0u none yet) and the Presents it was
handed inputs for. After them come the number of the last Present that carried a reset
and the flags for what was said once.

### field `redefinition::FrameGeneration::xessSyncSeen`

[line 793](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L793)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessPresented`

[line 794](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L794)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessResetPresented`

[line 795](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L795)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessLoggedFullscreen`

[line 796](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L796)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessLoggedHudLessSize`

[line 797](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L797)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessLoggedDepthSize`

[line 798](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L798)

(with the comment of the run above)

### field `redefinition::FrameGeneration::xessBadLogged`

[line 799](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L799)

(with the comment of the run above)

### field `redefinition::FrameGeneration::frameId`

[line 801](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L801)

(with the comment of the run above)

### field `redefinition::FrameGeneration::capturedFrames`

[line 802](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L802)

(with the comment of the run above)

### field `redefinition::FrameGeneration::loggedFirstDispatch`

[line 803](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L803)

(with the comment of the run above)

### field `redefinition::FrameGeneration::lastInputLogTicks`

[line 804](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L804)

(with the comment of the run above)

## struct `redefinition::FrameGeneration::StreamlinePresent`

[line 336](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L336)

What DLSS-G said after a Present (ReadStreamlineStateLocked). It holds the frames it
presented since the last one, and the fence and value its work on this Present's inputs
completes at. The fence is null where DLSS-G gives none. The wait on it is required
(sl\_dlss\_g.h, DLSSGState). The header reads: "SL client must wait on SL DLSS-G
plugin-internal fence and associated value, before it can modify or destroy the tagged
resources ... on a non-presenting queue ... in the frame it would modify those inputs".
D3D11 is such a queue.

## struct `redefinition::FrameGeneration::Input`

[line 455](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L455)

One registered Unity texture and its two shared twins.

## struct `redefinition::FrameGeneration::Retired`

[line 499](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L499)

Replaced shared textures that frames on the GPU may still read.
releaseAfter stays 0 until the next Present names the frame fence
value that covers them.

## struct `redefinition::FrameGeneration::DumpFrame`

[line 562](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L562)

The input dump: staging copies of the HUD-less colour, depth, motion vectors
and the frame as presented, with their packet, taken on consecutive frames,
written once all are taken.

## struct `redefinition::FrameGeneration::DumpFile`

[line 578](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L578)

Read back one texture a Present (dumpRead counts them), the rows kept until all are read.
A thread of its own then writes them. Writing the files of eight frames, some hundred
megabytes, at once in Present stalled the game for a quarter of a second.

### function `redefinition::TypedFormat(DXGI_FORMAT format)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L26)

Unity creates its RenderTextures typeless (R32\_TYPELESS for RFloat,
R16G16\_TYPELESS for RGHalf, R8G8B8A8\_TYPELESS for ARGB32). Views, the flip
shader and the shared textures need the typed reading.

### variable `redefinition::kFramePacketMagic`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGeneration.h#L106)

The packet's magic, which OnFramePacket checks before reading the rest.

