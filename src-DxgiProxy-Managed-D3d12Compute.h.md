# src/DxgiProxy/Managed/D3d12Compute.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h)

## struct `redefinition::D3d12CreatePacket`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L34)

Event 20: a compute pass from shader bytecode, DXIL or DXBC.

### field `redefinition::D3d12CreatePacket::size`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L37)

Size and magic, the handle the mod chose, the bytecode and its size, and a name for the log.

### field `redefinition::D3d12CreatePacket::magic`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L38)

(with the comment of the run above)

### field `redefinition::D3d12CreatePacket::pass`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L39)

(with the comment of the run above)

### field `redefinition::D3d12CreatePacket::bytecodeSize`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L40)

(with the comment of the run above)

### field `redefinition::D3d12CreatePacket::bytecode`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L41)

(with the comment of the run above)

### field `redefinition::D3d12CreatePacket::name`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L42)

(with the comment of the run above)

## struct `redefinition::D3d12DispatchPacket`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L50)

Event 22: one dispatch of a pass. read and write hold Unity's textures
(ID3D11Resource), readCount and writeCount of them; constants the bytes of b0.

### field `redefinition::D3d12DispatchPacket::size`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L53)

Size, magic, the pass handle, kD3d12Dispatch... flags, the thread groups, the counts, then the arrays.

### field `redefinition::D3d12DispatchPacket::magic`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L54)

(with the comment of the run above)

### field `redefinition::D3d12DispatchPacket::pass`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L55)

(with the comment of the run above)

### field `redefinition::D3d12DispatchPacket::flags`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L56)

(with the comment of the run above)

### field `redefinition::D3d12DispatchPacket::groupsX`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L57)

(with the comment of the run above)

### field `redefinition::D3d12DispatchPacket::groupsY`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L58)

(with the comment of the run above)

### field `redefinition::D3d12DispatchPacket::groupsZ`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L59)

(with the comment of the run above)

### field `redefinition::D3d12DispatchPacket::readCount`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L60)

(with the comment of the run above)

### field `redefinition::D3d12DispatchPacket::writeCount`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L61)

(with the comment of the run above)

### field `redefinition::D3d12DispatchPacket::constantsSize`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L62)

(with the comment of the run above)

### field `redefinition::D3d12DispatchPacket::kD3d12MaxTextures`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L63)

(with the comment of the run above)

### field `redefinition::D3d12DispatchPacket::kD3d12MaxTextures(#2)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L64)

(with the comment of the run above)

### field `redefinition::D3d12DispatchPacket::kD3d12MaxConstants`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L65)

(with the comment of the run above)

## struct `redefinition::D3d12HandlePacket`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L69)

Event 21: a pass destroyed; event 23: a texture's shared copy released.

### field `redefinition::D3d12HandlePacket::size`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L72)

Size, magic, the pass handle (event 21) or 0, padding, and the Unity texture (event 23) or null.

### field `redefinition::D3d12HandlePacket::magic`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L73)

(with the comment of the run above)

### field `redefinition::D3d12HandlePacket::pass`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L74)

(with the comment of the run above)

### field `redefinition::D3d12HandlePacket::reserved`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L75)

(with the comment of the run above)

### field `redefinition::D3d12HandlePacket::texture`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L76)

(with the comment of the run above)

## class `redefinition::D3d12Compute`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L108)

The proxy's Direct3D 12 device and queue, offered to other mods
(docs/development/flow-mod-interface.md, "Stage 2").

A compute pass is shader bytecode against one root signature: textures t0-t7,
read-write textures u0-u7, a constant buffer b0 of up to 256 bytes, samplers
s0 point clamp and s1 linear clamp. A dispatch goes the way AMD's upscaler goes
(AmdUpscaler.h). Unity's textures are copied into textures both devices share. The queue waits
on a shared fence for the point after those copies, and the pass runs. The write textures are
then copied back into Unity's. Direct3D 11 waits for the queue in the same frame, or, with
kD3d12DispatchNextFrame, at the pass's next dispatch.

Runs on Unity's render thread, from render events. The capabilities and the status are read
from the main thread.

### function `redefinition::D3d12Compute::Get`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L111)

(documented at its other declaration)

### function `redefinition::D3d12Compute::Attach(const void * owner ,ID3D11Device5 * device11 ,ID3D11DeviceContext4 * context11 ,ID3D12Device * device12 ,ID3D12CommandQueue * queue)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L114)

The swapchain proxy hands over its devices; what was made on earlier ones is released, the passes kept.

### function `redefinition::D3d12Compute::Detach(const void * owner)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L117)

Releases everything and the devices, where owner is the one attached; otherwise nothing.

### field `redefinition::D3d12Compute::Capabilities::featureLevel`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L124)

D3D\_FEATURE\_LEVEL and D3D\_SHADER\_MODEL as numbers, and the tiers of raytracing, mesh shaders and
variable rate shading; 0 where not asked or not supported.

### field `redefinition::D3d12Compute::Capabilities::shaderModel`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L125)

(with the comment of the run above)

### field `redefinition::D3d12Compute::Capabilities::raytracingTier`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L126)

(with the comment of the run above)

### field `redefinition::D3d12Compute::Capabilities::meshShaderTier`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L127)

(with the comment of the run above)

### field `redefinition::D3d12Compute::Capabilities::variableShadingRateTier`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L128)

(with the comment of the run above)

### function `redefinition::D3d12Compute::Available(Capabilities & out)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L132)

False while no swapchain proxy presents through Direct3D 12.

### function `redefinition::D3d12Compute::OnCreatePass(const void * data)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L135)

Event 20: a pass made, or made again, from the packet's bytecode, built where a device is attached.

### function `redefinition::D3d12Compute::OnDestroyPass(const void * data)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L137)

Event 21: a pass and its status gone; copies back it left are dropped.

### function `redefinition::D3d12Compute::OnDispatch(const void * data)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L139)

Event 22: one dispatch of a pass, its textures copied across and back.

### function `redefinition::D3d12Compute::OnReleaseTexture(const void * data)`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L141)

Event 23: the shared copy of a texture the mod lets go released.

### function `redefinition::D3d12Compute::PassStatus(int pass ,char * buffer ,int size)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L144)

1 built, 0 not yet, -1 failed or unknown; the text says what.

### function `redefinition::D3d12Compute::Status(char * buffer ,int size)`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L147)

The service's own line: device, passes, shared textures, the last problem.

### function `redefinition::D3d12Compute::D3d12Compute`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L151)

Only Get makes it.

### field `redefinition::D3d12Compute::Pass::name`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L158)

The name it was made with, its bytecode, and its pipeline on the current device.

### field `redefinition::D3d12Compute::Pass::bytecode`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L159)

(with the comment of the run above)

### field `redefinition::D3d12Compute::Pass::pipeline`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L160)

(with the comment of the run above)

### field `redefinition::D3d12Compute::Pass::builtOn`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L162)

The device the pipeline was built on: a new one rebuilds it.

### field `redefinition::D3d12Compute::Pass::pendingFence`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L163)

(with the comment of the run above)

### field `redefinition::D3d12Compute::Pass::pendingCopies`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L164)

(with the comment of the run above)

### field `redefinition::D3d12Compute::Shared::texture`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L172)

The copy both devices see, and when it was last used, for eviction.

### field `redefinition::D3d12Compute::Shared::lastUse`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L173)

(with the comment of the run above)

### field `redefinition::D3d12Compute::Shared::lastFence`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L176)

The done fence's value after the last list that used the copy: Direct3D 11
waits for it before it copies into the copy again.

### field `redefinition::D3d12Compute::kSlots`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L180)

The slots, so that a dispatch rarely waits for the GPU.

### field `redefinition::D3d12Compute::Slot::allocator`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L185)

Its allocator, descriptor heap, mapped constant buffer, and the done value of its last list.

### field `redefinition::D3d12Compute::Slot::heap`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L186)

(with the comment of the run above)

### field `redefinition::D3d12Compute::Slot::constants`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L187)

(with the comment of the run above)

### field `redefinition::D3d12Compute::Slot::mapped`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L188)

(with the comment of the run above)

### field `redefinition::D3d12Compute::Slot::done`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L189)

(with the comment of the run above)

### field `redefinition::D3d12Compute::Slot::held`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L191)

What the slot's list reads and writes, held until the slot is used again.

### function `redefinition::D3d12Compute::EnsureQueueLocked`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L196)

The two shared fences, the slots' allocators, heaps and constant buffers, and the list, made once per
device.

### function `redefinition::D3d12Compute::EnsureRootSignatureLocked`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L197)

(documented at its other declaration)

### function `redefinition::D3d12Compute::BuildLocked(Pass & pass)`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L199)

The pass's compute pipeline on the current device and root signature; a failure goes into its status.

### function `redefinition::D3d12Compute::SharedForLocked(void * unityTexture ,bool write ,std string & problem)`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L203)

The shared copy of a Unity texture, made or made again for its size and format. It is null
with problem set for a texture that is not one plain 2D level or whose format has no typed
UAV store (or load, to read).

### function `redefinition::D3d12Compute::CompletePendingLocked(Pass & pass)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L205)

The copies back a kD3d12DispatchNextFrame dispatch left: D3D11 waits for its list, then copies them.

### function `redefinition::D3d12Compute::WaitForSlotLocked(Slot & slot)`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L207)

Blocks until the slot's last list has finished, before its allocator is reset.

### function `redefinition::D3d12Compute::WaitForAllLocked`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L209)

Blocks until the queue has finished every list handed to it.

### function `redefinition::D3d12Compute::EvictLocked`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L211)

Shared copies unused for 10 s released, looked at once a second.

### function `redefinition::D3d12Compute::ReleaseLocked`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L212)

(documented at its other declaration)

### function `redefinition::D3d12Compute::SetPassStatus(int pass ,int state ,const std string & text)`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L214)

A pass's state and text for PassStatus; a failure is logged where it changes.

### function `redefinition::D3d12Compute::SetProblem(const std string & text)`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L216)

The problem Status names last, logged where it changes.

### field `redefinition::D3d12Compute::mutex`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L219)

Held by the render events and by Attach and Detach.

### field `redefinition::D3d12Compute::owner`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L222)

The swapchain proxy attached, whether all four of its objects were given, and the objects.

### field `redefinition::D3d12Compute::device11`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L224)

(with the comment of the run above)

### field `redefinition::D3d12Compute::context11`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L225)

(with the comment of the run above)

### field `redefinition::D3d12Compute::device12`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L226)

(with the comment of the run above)

### field `redefinition::D3d12Compute::queue`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L227)

(with the comment of the run above)

### field `redefinition::D3d12Compute::rootSignature`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L230)

t0-t7, u0-u7, b0 and the two samplers, shared by every pass; made with the first pass built.

### field `redefinition::D3d12Compute::copied12`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L235)

A fence per direction, so each carries values of one command stream only and they rise in
the order they complete. Direct3D 11 signals the copies into the shared textures on copied,
which the queue waits for. The queue signals its lists on done, which Direct3D 11 and the
CPU wait for.

### field `redefinition::D3d12Compute::copied11`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L236)

(with the comment of the run above)

### field `redefinition::D3d12Compute::copiedValue`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L237)

(with the comment of the run above)

### field `redefinition::D3d12Compute::fence12`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L238)

(with the comment of the run above)

### field `redefinition::D3d12Compute::fence11`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L239)

(with the comment of the run above)

### field `redefinition::D3d12Compute::fenceEvent`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L240)

(with the comment of the run above)

### field `redefinition::D3d12Compute::fenceValue`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L241)

(with the comment of the run above)

### field `redefinition::D3d12Compute::kSlots(#2)`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L242)

(with the comment of the run above)

### field `redefinition::D3d12Compute::slotIndex`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L243)

(with the comment of the run above)

### field `redefinition::D3d12Compute::list`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L244)

(with the comment of the run above)

### field `redefinition::D3d12Compute::passes`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L246)

(with the comment of the run above)

### field `redefinition::D3d12Compute::textures`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L247)

(with the comment of the run above)

### field `redefinition::D3d12Compute::nextEviction`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L248)

(with the comment of the run above)

### field `redefinition::D3d12Compute::statusLock`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L251)

Under its own lock, read from the main thread: the capabilities and the statuses below.

### field `redefinition::D3d12Compute::capabilities`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L252)

(with the comment of the run above)

### field `redefinition::D3d12Compute::PassState::state`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L257)

1 built, 0 not yet, -1 failed; and the text PassStatus reports.

### field `redefinition::D3d12Compute::PassState::text`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L258)

(with the comment of the run above)

### field `redefinition::D3d12Compute::passStates`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L261)

Each pass's state by handle, the last problem not tied to a pass, and the dispatches run, for Status.

### field `redefinition::D3d12Compute::lastProblem`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L262)

(with the comment of the run above)

### field `redefinition::D3d12Compute::dispatched`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L263)

(with the comment of the run above)

## struct `redefinition::D3d12Compute::Capabilities`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L120)

What the device offers, asked once at Attach.

## struct `redefinition::D3d12Compute::Pass`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L155)

One pass by handle; pendingFence and pendingCopies are the copies back a kD3d12DispatchNextFrame
dispatch left for the pass's next.

## struct `redefinition::D3d12Compute::Shared`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L169)

The shared copy of one of Unity's textures, by its ID3D11Resource.

## struct `redefinition::D3d12Compute::Slot`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L182)

One list in flight per slot, used in turn.

## struct `redefinition::D3d12Compute::PassState`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L254)

What PassStatus reports for one pass.

### variable `redefinition::kD3d12MaxTextures`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L26)

The packets of the Direct3D 12 service, written by the managed side
(D3d12Bridge.cs) and sent through Unity's render thread; each checked by size
and magic, and the two larger ones by KspD3d12CreatePacketSize and
KspD3d12DispatchPacketSize before the first.

### variable `redefinition::kD3d12MaxConstants`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L27)

(with the comment of the run above)

### variable `redefinition::kD3d12CreateMagic`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L29)

The create packet's tag, 'KSDC'

### variable `redefinition::kD3d12DispatchMagic`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L30)

The dispatch packet's tag, 'KSDD'

### variable `redefinition::kD3d12HandleMagic`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L31)

The handle packet's tag, 'KSDH'

### variable `redefinition::kD3d12DispatchNextFrame`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L46)

Dispatch flag: the copies back into Unity's textures wait for the pass's next dispatch, not this frame.

### function `redefinition::CompileComputeShader(const char * source ,int sourceLength ,const wchar_t * path ,const char * entry ,uint8_t * bytecode ,int capacity ,int & written ,char * messages ,int messagesSize)`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/D3d12Compute.h#L92)

HLSL to a compute shader's DXBC (cs\_5\_0) with Windows' d3dcompiler\_47.dll, loaded from
System32 on first use: from source, or from the file at path when source is null, with
#include resolved relative to that file. Thread-safe, needs no device.

Returns 1 with the bytecode in bytecode and its size in written, 0 with the compiler's
errors in messages, -1 when capacity is too small (written the size needed), -2 when
d3dcompiler\_47.dll cannot be loaded. After 1, messages holds the compiler's warnings.

