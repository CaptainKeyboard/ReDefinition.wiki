# src/DxgiProxy/Upscalers/XessUpscaler.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h)

## class `redefinition::XessUpscaler`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L45)

Intel's XeSS Super Resolution on the proxy's D3D12 device, from the player's
libxess.dll (next to KSP\_x64.exe or in xessDirectory, Config.h).

XeSS on Direct3D 11 "is limited to Intel Arc Graphics or later". On Direct3D 12 it runs on
"Other vendor GPU supporting SM 6.4 and with hardware acceleration for DP4a", with XMX on
Intel Arc (xess\_sr\_developer\_guide\_english.md, Requirements, Initialization D3D11 specific).
KSP renders on D3D11, so the frame goes across as AMD's upscaler takes it. Unity's colour,
depth and motion vectors go into textures both devices share, XeSS runs on the D3D12 queue,
and the result goes back into Unity's output. A shared fence sits between the two.

Its conventions are the ones the packet already carries for FSR. The jitter is in pixels. It
is the projection's shear "ProjectionMatrix[2][0] += Jx \* 2.0f / InputWidth;
ProjectionMatrix[2][1] -= Jy \* 2.0f / InputHeight". The motion vectors are as XeSS says:
"Motion vectors specify the screen-space motion in pixels from the current frame to the
previous frame". They are at the input resolution, scaled by xessSetVelocityScale.

Runs on Unity's render thread, from the render events 7 (a frame) and 8 (the
rig gone).

### function `redefinition::XessUpscaler::Get`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L49)

The one instance, made on first use and never destroyed.

### function `redefinition::XessUpscaler::Attach(const void * owner ,ID3D11Device5 * device11 ,ID3D11DeviceContext4 * context11 ,ID3D12Device * device12 ,ID3D12CommandQueue * queue)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L52)

The swapchain proxy that made the devices hands them over; what an earlier owner left is released.

### function `redefinition::XessUpscaler::Detach(const void * owner)`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L55)

Lets go of everything, the devices too, where owner is the one attached; otherwise nothing.

### function `redefinition::XessUpscaler::Attached`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L57)

Whether a D3D12 device and queue are attached, which XeSS needs to run at all.

### function `redefinition::XessUpscaler::OnPacket(const void * data)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L60)

Render event 7: checks the frame, makes what is missing (DLL, fence, textures, context) and upscales.

### function `redefinition::XessUpscaler::OnRelease`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L62)

Render event 8: the context and the textures released; the DLL stays loaded.

### function `redefinition::XessUpscaler::Status(char * buffer ,int size)`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L66)

As AmdUpscaler::Status: 1 running, -1 stopped, -2 stopped for a reason that
stands while libxess.dll's folder and file are as they were, 0 not yet.

### function `redefinition::XessUpscaler::Version(char * buffer ,int size)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L70)

The XeSS version libxess.dll reports, as "XeSS 3.0.2", into buffer; 0 before
the DLL is loaded.

### function `redefinition::XessUpscaler::XessUpscaler`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L74)

Only Get makes it.

### function `redefinition::XessUpscaler::EnsureRuntimeLocked`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L78)

libxess.dll loaded and its functions resolved; tried again at most once a second, and only once its
folder or file changed.

### function `redefinition::XessUpscaler::EnsureFenceLocked`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L80)

The fence shared with D3D11, the command allocators and the list, made once per attachment.

### function `redefinition::XessUpscaler::EnsureTexturesLocked(const XessUpscalerPacket & packet)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L82)

The four shared textures, made again where the frame's differ in size or format.

### function `redefinition::XessUpscaler::EnsureContextLocked(const XessUpscalerPacket & packet)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L85)

The context made and initialised for the frame's sizes and creation flags, with the preset whose input
range holds the render size; a failure stands until those change.

### function `redefinition::XessUpscaler::UpscaleLocked(const XessUpscalerPacket & packet)`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L88)

The frame across: inputs copied on D3D11, XeSS on the D3D12 queue, the result copied back into Unity's
output, the two devices ordered by the shared fence.

### function `redefinition::XessUpscaler::WaitForListsLocked`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L90)

Blocks until the queue has finished every list handed to it.

### function `redefinition::XessUpscaler::ReleaseLocked`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L92)

The context destroyed and the shared textures released, after the queue has finished.

### function `redefinition::XessUpscaler::SetStatus(int state ,const std string & text)`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L94)

The state and text Status reports; a stop is logged where it changes.

### field `redefinition::XessUpscaler::mutex`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L97)

Held by every entry point: Attach and Detach come from the swapchain proxy, the rest from Unity's render thread.

### field `redefinition::XessUpscaler::owner`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L100)

The swapchain proxy attached, whether it gave a D3D12 device and queue, and its devices.

### field `redefinition::XessUpscaler::device11`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L102)

(with the comment of the run above)

### field `redefinition::XessUpscaler::context11`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L103)

(with the comment of the run above)

### field `redefinition::XessUpscaler::device12`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L104)

(with the comment of the run above)

### field `redefinition::XessUpscaler::queue`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L105)

(with the comment of the run above)

### field `redefinition::XessUpscaler::module`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L108)

libxess.dll and the functions it must have.

### function `redefinition::XessUpscaler::decltype(& xessD3D12CreateContext)`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L109)

(documented at its other declaration)

### function `redefinition::XessUpscaler::decltype(& xessD3D12Init)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L110)

(documented at its other declaration)

### function `redefinition::XessUpscaler::decltype(& xessD3D12Execute)`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L111)

(documented at its other declaration)

### function `redefinition::XessUpscaler::decltype(& xessDestroyContext)`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L112)

(documented at its other declaration)

### function `redefinition::XessUpscaler::decltype(& xessSetVelocityScale)`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L113)

(documented at its other declaration)

### function `redefinition::XessUpscaler::decltype(& xessGetVersion)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L114)

(documented at its other declaration)

### function `redefinition::XessUpscaler::decltype(& xessForceLegacyScaleFactors)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L116)

Optional: a libxess.dll before 1.3.0 has only the legacy scale factors.

### function `redefinition::XessUpscaler::decltype(& xessGetOptimalInputResolution)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L117)

(documented at its other declaration)

### field `redefinition::XessUpscaler::runtimeTried`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L120)

Whether loading was tried, the folder and file stamp it was tried with, when it may be tried next, and
the "XeSS 3.0.2" the DLL reported.

### field `redefinition::XessUpscaler::runtimeSignature`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L121)

(with the comment of the run above)

### field `redefinition::XessUpscaler::nextRuntimeCheck`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L122)

(with the comment of the run above)

### field `redefinition::XessUpscaler::versionName`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L123)

(with the comment of the run above)

### field `redefinition::XessUpscaler::fence12`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L127)

The fence both devices share (one value counted up for both), the event to wait on it, and three
allocators in turn for the one list, each with the fence value that marks it finished.

### field `redefinition::XessUpscaler::fence11`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L128)

(with the comment of the run above)

### field `redefinition::XessUpscaler::fenceEvent`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L129)

(with the comment of the run above)

### field `redefinition::XessUpscaler::fenceValue`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L130)

(with the comment of the run above)

### field `redefinition::XessUpscaler::kLists`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L131)

(with the comment of the run above)

### field `redefinition::XessUpscaler::kLists(#2)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L132)

(with the comment of the run above)

### field `redefinition::XessUpscaler::kLists(#3)`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L133)

(with the comment of the run above)

### field `redefinition::XessUpscaler::listIndex`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L134)

(with the comment of the run above)

### field `redefinition::XessUpscaler::list`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L135)

(with the comment of the run above)

### field `redefinition::XessUpscaler::colour`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L138)

The frame's textures as both devices see them: Unity's are copied in, the output copied out.

### field `redefinition::XessUpscaler::depth`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L139)

(with the comment of the run above)

### field `redefinition::XessUpscaler::motion`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L140)

(with the comment of the run above)

### field `redefinition::XessUpscaler::output`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L141)

(with the comment of the run above)

### field `redefinition::XessUpscaler::context`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L145)

XeSS's context, the packet it was made for, whether making it failed for that packet, and the velocity
scale last set on it.

### field `redefinition::XessUpscaler::created`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L146)

(with the comment of the run above)

### field `redefinition::XessUpscaler::contextFailed`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L147)

(with the comment of the run above)

### field `redefinition::XessUpscaler::velocityScaleX`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L148)

(with the comment of the run above)

### field `redefinition::XessUpscaler::velocityScaleY`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L149)

(with the comment of the run above)

### field `redefinition::XessUpscaler::upscaled`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L152)

Frames upscaled since the context was made, and the state last set, read without the status lock.

### field `redefinition::XessUpscaler::renderState`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L153)

(with the comment of the run above)

### field `redefinition::XessUpscaler::statusLock`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L157)

What Status and Version report, under their own lock: the state, its text, the folder and file stamp a
-2 stands for, and the version once loaded.

### field `redefinition::XessUpscaler::state`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L158)

(with the comment of the run above)

### field `redefinition::XessUpscaler::statusText`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L159)

(with the comment of the run above)

### field `redefinition::XessUpscaler::stableSignature`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L160)

(with the comment of the run above)

### field `redefinition::XessUpscaler::shownVersion`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L161)

(with the comment of the run above)

### type `redefinition::XessUpscalerPacket`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L23)

One frame for XeSS, in the same layout as AMD's (AmdUpscaler.h), which the
managed side fills alike; a magic of its own.

### variable `redefinition::kXessUpscalerPacketMagic`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/XessUpscaler.h#L25)

The packet's magic for XeSS, which OnPacket checks before reading the rest.

