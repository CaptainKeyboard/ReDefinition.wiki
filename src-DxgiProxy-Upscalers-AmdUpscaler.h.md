# src/DxgiProxy/Upscalers/AmdUpscaler.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h)

## struct `redefinition::AmdUpscalerPacket`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L25)

One frame for AMD's upscaler, written by the managed side and sent through
Unity's render thread like the DLSS packet (Dlss.h). Checked by size and
magic on every packet and by KspAmdUpscalerPacketSize before the first.

### field `redefinition::AmdUpscalerPacket::size`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L30)

The packet's size and magic; Unity's four textures as ID3D11Resource pointers; the render and output
sizes; the kAmdUpscaler... flags; the jitter in pixels and the scale that turns Unity's motion vectors
into pixels.

### field `redefinition::AmdUpscalerPacket::magic`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L31)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::colour`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L32)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::output`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L33)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::depth`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L34)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::motionVectors`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L35)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::renderWidth`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L36)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::renderHeight`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L37)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::outputWidth`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L38)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::outputHeight`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L39)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::flags`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L40)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::jitterX`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L41)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::jitterY`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L42)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::motionVectorScaleX`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L43)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::motionVectorScaleY`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L44)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::sharpness`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L46)

RCAS after the upscaler, 0 to 1; 0 switches it off.

### field `redefinition::AmdUpscalerPacket::frameTimeDeltaMs`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L47)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::cameraNear`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L48)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::cameraFar`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L49)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::verticalFovRadians`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L50)

(with the comment of the run above)

### field `redefinition::AmdUpscalerPacket::reactive`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L52)

Optional, single-channel, at render size; null where the mod has none.

### field `redefinition::AmdUpscalerPacket::transparencyAndComposition`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L53)

(with the comment of the run above)

## class `redefinition::AmdUpscaler`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L86)

AMD's upscaler through its FidelityFX API, on the proxy's D3D12 device.

FSR 4 "requires integration using the AMD FSR API and use of the signed
binary distribution", and the API is D3D12 or Vulkan (super-resolution-
ml.md, ffx-api.md). KSP renders on D3D11, so the frame goes across. Unity's colour, depth and
motion vectors are copied into textures both devices share. AMD's upscaler runs on the D3D12
queue, and the result is copied back into Unity's output. A shared fence orders the two:
D3D12 waits for the point in D3D11's stream after the copies, D3D11 for the point after the
upscaler.

Which upscaler runs is the DLL's choice for the GPU. It is FSR 4 where the GPU and driver have
it ("FSR4 requires an AMD 7000 series discrete GPU or AMD 9000 series GPU or later"),
otherwise the FSR 3.1 the DLL carries. The provider's name goes into the status. amd\_fidelityfx\_upscaler\_dx12.dll comes from the
player, next to KSP\_x64.exe or in amdUpscalerDirectory (Config.h).

Runs on Unity's render thread, from the render event of the upscaler's
dispatch buffer, as DLSS does.

### function `redefinition::AmdUpscaler::Get`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L89)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::Attach(const void * owner ,ID3D11Device5 * device11 ,ID3D11DeviceContext4 * context11 ,ID3D12Device * device12 ,ID3D12CommandQueue * queue)`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L92)

From the swapchain proxy, which owns both devices and the queue.

### function `redefinition::AmdUpscaler::Detach(const void * owner)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L95)

Lets go of everything, the devices too, where owner is the one attached; otherwise nothing.

### function `redefinition::AmdUpscaler::Attached`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L99)

Whether a swapchain proxy presents through D3D12 and has handed over
its devices: without that nothing can run. Read from the main thread.

### function `redefinition::AmdUpscaler::OnPacket(const void * data)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L102)

Event 4: this frame, upscaled into the packet's output.

### function `redefinition::AmdUpscaler::OnRelease`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L105)

Event 5: the rig is gone, and the context and textures with it.

### function `redefinition::AmdUpscaler::Status(char * buffer ,int size)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L110)

1 while frames are upscaled, -1 once something stopped it, -2 when
that stands -- no usable DLL, while its folder and file are as they
were -- 0 before the first packet; the text says what and why.

### function `redefinition::AmdUpscaler::Provider(char * buffer ,int size)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L117)

Which FSR the context runs, written as "FSR 4.1.1" or "FSR 3.1.5" into buffer. The result is
1 for FSR 4. It is 2 for an earlier FSR although the DLL is FSR 4's. The DLL offers this GPU
no FSR 4 ("FSR4 requires an AMD 7000 series discrete GPU or AMD 9000 series GPU or later",
super-resolution-ml.md) and runs the FSR 3 it carries. It is 3 for an earlier FSR from an
earlier DLL. It is 0 before a context, with buffer empty.

### function `redefinition::AmdUpscaler::AmdUpscaler`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L121)

Only Get makes it.

### function `redefinition::AmdUpscaler::EnsureRuntimeLocked`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L125)

The DLL loaded and its FidelityFX API functions resolved; tried again at most once a second, and only
once its folder or file changed.

### function `redefinition::AmdUpscaler::EnsureFenceLocked`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L127)

The fence shared with D3D11, the command allocators and the list, made once per attachment.

### function `redefinition::AmdUpscaler::EnsureTexturesLocked(const AmdUpscalerPacket & packet)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L129)

The four shared textures, made again where the frame's differ in size or format.

### function `redefinition::AmdUpscaler::EnsureMaskLocked(SharedTexture & shared ,void * texture)`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L130)

(documented at its other declaration)

### function `redefinition::AmdUpscaler::EnsureContextLocked(const AmdUpscalerPacket & packet)`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L133)

The context made for the frame's sizes and creation flags, with the provider it runs looked up; a
failure stands until those change.

### function `redefinition::AmdUpscaler::UpscaleLocked(const AmdUpscalerPacket & packet)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L136)

The frame across: inputs copied on D3D11, the dispatch on the D3D12 queue, the result copied back into
Unity's output, the two devices ordered by the shared fence.

### function `redefinition::AmdUpscaler::WaitForListsLocked`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L138)

Blocks until the queue has finished every list handed to it.

### function `redefinition::AmdUpscaler::ReleaseLocked`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L140)

The context destroyed and the shared textures released, after the queue has finished.

### function `redefinition::AmdUpscaler::SetStatus(int state ,const std string & text)`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L142)

The state and text Status reports; a stop is logged where it changes.

### function `redefinition::AmdUpscaler::ClearProviderLocked`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L144)

No context, so no FSR that Provider names.

### field `redefinition::AmdUpscaler::mutex`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L147)

Held by every entry point: Attach and Detach come from the swapchain proxy, the rest from Unity's render thread.

### field `redefinition::AmdUpscaler::owner`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L150)

The swapchain proxy attached, whether it gave a D3D12 device and queue, and its devices.

### field `redefinition::AmdUpscaler::device11`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L152)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::context11`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L153)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::device12`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L154)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::queue`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L155)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::module`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L158)

amd\_fidelityfx\_upscaler\_dx12.dll, its API functions, and whether loading it was tried.

### field `redefinition::AmdUpscaler::api`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L159)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::runtimeTried`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L160)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::runtimeSignature`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L163)

The folder and the DLL in it when it was last tried: a DLL that did not
load is tried again by a new rig only once that changed.

### field `redefinition::AmdUpscaler::nextRuntimeCheck`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L164)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::loggedVersions`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L165)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::providerName`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L166)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::dllVersion`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L168)

The DLL's file version, and the upscaler versions it offers on this device.

### field `redefinition::AmdUpscaler::offeredVersions`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L169)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::fence12`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L171)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::fence11`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L172)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::fenceEvent`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L173)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::fenceValue`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L174)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::kLists`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L175)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::kLists(#2)`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L176)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::kLists(#3)`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L177)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::listIndex`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L178)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::list`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L179)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::colour`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L181)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::depth`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L182)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::motion`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L183)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::output`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L184)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::reactive`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L185)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::transparency`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L186)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::context`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L188)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::created`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L190)

The frame the context was made for, or failed to be made for.

### field `redefinition::AmdUpscaler::contextFailed`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L191)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::upscaled`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L193)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::renderState`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L194)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::statusLock`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L197)

Apart from mutex, which OnPacket holds while it sets the status.

### field `redefinition::AmdUpscaler::state`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L198)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::statusText`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L199)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::providerKind`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L201)

What Provider reports, set with each context.

### field `redefinition::AmdUpscaler::providerShown`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L202)

(with the comment of the run above)

### field `redefinition::AmdUpscaler::stableSignature`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L204)

The DLL's folder and file when a -2 was set (RuntimeSignature).

### variable `redefinition::kAmdUpscalerPacketMagic`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L60)

The packet's magic for AMD's upscaler, which OnPacket checks before reading the rest.

### variable `redefinition::kAmdUpscalerHdr`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L64)

The packet's flags: an HDR colour target, reversed depth and automatic exposure (which the context is
made with), and a history reset for this frame.

### variable `redefinition::kAmdUpscalerDepthInverted`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L65)

(with the comment of the run above)

### variable `redefinition::kAmdUpscalerAutoExposure`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L66)

(with the comment of the run above)

### variable `redefinition::kAmdUpscalerReset`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/AmdUpscaler.h#L67)

(with the comment of the run above)

