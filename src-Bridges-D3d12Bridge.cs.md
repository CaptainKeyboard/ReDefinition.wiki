# src/Bridges/D3d12Bridge.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs)

### class `ReDefinition.Bridges.D3d12Bridge`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L17)

Direct3D 12 for other mods (ReDefinition.Api.D3D12): the dxgi.dll proxy's
D3d12Compute, reached like the upscalers there (NativeUpscalerLink) -- packets for
render events on Unity's render thread, the status read from the main thread.
Dispatches go through a ring, within a cap per frame; creates, destroys and
releases, of which a mod may send any number in one frame, each in memory of its
own, freed once the render thread is past it. docs/development/shared-foundation.md,
"Stage 2".

### constant `ReDefinition.Bridges.D3d12Bridge.Proxy`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L20)

The proxy's file name, as the DllImports below resolve it in this process.

### constant `ReDefinition.Bridges.D3d12Bridge.CreateEvent`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L23)

The proxy's render events: a pass created, destroyed, dispatched, a texture's shared copy released.

### constant `ReDefinition.Bridges.D3d12Bridge.DestroyEvent`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L24)

(with the comment of the run above)

### constant `ReDefinition.Bridges.D3d12Bridge.DispatchEvent`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L25)

(with the comment of the run above)

### constant `ReDefinition.Bridges.D3d12Bridge.ReleaseEvent`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L26)

(with the comment of the run above)

### constant `ReDefinition.Bridges.D3d12Bridge.MaxTextures`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L30)

A dispatch's most read and write textures each, and bytes of constants (b0): kD3d12MaxTextures and
kD3d12MaxConstants.

### constant `ReDefinition.Bridges.D3d12Bridge.MaxConstants`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L31)

(with the comment of the run above)

### constant `ReDefinition.Bridges.D3d12Bridge.MaxDispatchesPerFrame`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L35)

Dispatches a frame; the ring holds eight frames of them, more than the main
thread runs ahead of the render thread (PacketRing).

### constant `ReDefinition.Bridges.D3d12Bridge.FramesBehind`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L38)

Frames after which the render thread has read a packet.

### constant `ReDefinition.Bridges.D3d12Bridge.CreateMagic`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L41)

The packets' magics, as D3d12Compute.h has them, and the dispatch's flag kD3d12DispatchNextFrame.

### constant `ReDefinition.Bridges.D3d12Bridge.DispatchMagic`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L42)

'KSDD', the dispatch packet's magic

### constant `ReDefinition.Bridges.D3d12Bridge.HandleMagic`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L43)

'KSDH', the handle packet's magic

### constant `ReDefinition.Bridges.D3d12Bridge.FlagNextFrame`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L44)

(with the comment of the run above)

### struct `ReDefinition.Bridges.D3d12Bridge.CreatePacket`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L47)

As D3d12Compute.h lays them out.

### field `ReDefinition.Bridges.D3d12Bridge.CreatePacket.Size`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L51)

The packet's size and CreateMagic, checked by the proxy.

### field `ReDefinition.Bridges.D3d12Bridge.CreatePacket.Magic`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.CreatePacket.Pass`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L54)

The pass's handle, the bytecode's size and the unmanaged copy of it, kept until the pass is destroyed.

### field `ReDefinition.Bridges.D3d12Bridge.CreatePacket.BytecodeSize`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.CreatePacket.Bytecode`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.CreatePacket.Name`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L58)

The pass's name for the proxy's log, ASCII, at most 63 characters and a terminating zero.

### struct `ReDefinition.Bridges.D3d12Bridge.DispatchPacket`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L62)

Event 22: one dispatch of a pass, as D3d12DispatchPacket lays it out.

### field `ReDefinition.Bridges.D3d12Bridge.DispatchPacket.Size`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L66)

The packet's size and DispatchMagic, checked by the proxy.

### field `ReDefinition.Bridges.D3d12Bridge.DispatchPacket.Magic`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.DispatchPacket.Pass`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L69)

The pass's handle, and FlagNextFrame where its results come back at the pass's next dispatch.

### field `ReDefinition.Bridges.D3d12Bridge.DispatchPacket.Flags`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.DispatchPacket.GroupsX`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L72)

The thread groups in each dimension, each at least one.

### field `ReDefinition.Bridges.D3d12Bridge.DispatchPacket.GroupsY`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.DispatchPacket.GroupsZ`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L74)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.DispatchPacket.ReadCount`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L76)

How many of Read and Write hold textures, and how many bytes of Constants count.

### field `ReDefinition.Bridges.D3d12Bridge.DispatchPacket.WriteCount`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L77)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.DispatchPacket.ConstantsSize`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.DispatchPacket.Read`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L80)

Unity's native textures for t0 onwards and u0 onwards, and the bytes of b0.

### field `ReDefinition.Bridges.D3d12Bridge.DispatchPacket.Write`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.DispatchPacket.Constants`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L82)

(with the comment of the run above)

### method `ReDefinition.Bridges.D3d12Bridge.DispatchPacket.CopyFrom(DispatchPacket)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L85)

Into the ring's boxed copy, so a dispatch is marshalled without a new box.

### struct `ReDefinition.Bridges.D3d12Bridge.HandlePacket`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L93)

Event 21, a pass destroyed, and event 23, a texture's shared copy released, as D3d12HandlePacket lays
them out.

### field `ReDefinition.Bridges.D3d12Bridge.HandlePacket.Size`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L98)

The packet's size and HandleMagic; the pass destroyed (event 21); padding; the texture whose shared
copy goes (event 23).

### field `ReDefinition.Bridges.D3d12Bridge.HandlePacket.Magic`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L99)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.HandlePacket.Pass`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L100)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.HandlePacket.Reserved`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L101)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.HandlePacket.Texture`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L102)

(with the comment of the run above)

### method `ReDefinition.Bridges.D3d12Bridge.KspFgGetRenderEventFunc`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L106)

The proxy's render event callback, shared with frame generation and the upscalers.

### method `ReDefinition.Bridges.D3d12Bridge.KspD3d12Capabilities(int,int,int,int,int)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L110)

What the device supports, each in Direct3D's own encoding; 0 while the proxy has no Direct3D 12 device.

### method `ReDefinition.Bridges.D3d12Bridge.KspD3d12CreatePacketSize`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L115)

The native create packet's size in bytes, checked against this one's.

### method `ReDefinition.Bridges.D3d12Bridge.KspD3d12DispatchPacketSize`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L119)

The native dispatch packet's size in bytes, checked against this one's.

### method `ReDefinition.Bridges.D3d12Bridge.KspD3d12PassStatus(int,StringBuilder,int)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L123)

A pass's state, 1 built, 0 not yet, -1 failed or unknown, with the text into the buffer.

### method `ReDefinition.Bridges.D3d12Bridge.KspD3d12Compile(byte[],int,string,string,byte[],int,int,StringBuilder,int)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L128)

HLSL to DXBC: 1 compiled, 0 the compiler's errors in messages, -1 capacity too small (written the size
needed), -2 no d3dcompiler\_47.dll.

### constant `ReDefinition.Bridges.D3d12Bridge.BytecodeCapacity`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L135)

A compute shader's DXBC is rarely larger; a larger one is compiled again at its size.

### constant `ReDefinition.Bridges.D3d12Bridge.MessagesCapacity`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L136)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.probed`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L140)

Whether Ready has asked the proxy; why it is not ready, or null; the render event callback; the ring
dispatches go through, made once the proxy is found ready.

### field `ReDefinition.Bridges.D3d12Bridge.problem`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L141)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.renderEvent`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L142)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.dispatchRing`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L143)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.nextPass`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L146)

The handle the next pass gets, and each live pass's bytecode in unmanaged memory by handle.

### field `ReDefinition.Bridges.D3d12Bridge.bytecodes`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L147)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.retired`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L151)

Memory the render thread may still read -- bytecode of destroyed passes, the
packets of creates, destroys and releases --, with the frame it was last
handed over in, freed once the render thread is past it.

### field `ReDefinition.Bridges.D3d12Bridge.countedFrame`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L154)

The frame dispatchesThisFrame counts for, against MaxDispatchesPerFrame.

### field `ReDefinition.Bridges.D3d12Bridge.dispatchesThisFrame`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L155)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.readTextures`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L158)

The packet's arrays, reused: dispatches come from the main thread only.

### field `ReDefinition.Bridges.D3d12Bridge.writeTextures`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L159)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.constantBytes`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L160)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.statusBuffer`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L161)

(with the comment of the run above)

### property `ReDefinition.Bridges.D3d12Bridge.Ready`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L164)

Whether the proxy has Direct3D 12 for mods in this build's form; asked once.

### property `ReDefinition.Bridges.D3d12Bridge.NotInstalled`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L208)

Windows' refusal of the proxy first, where it refused it (ProxyLoad).

### property `ReDefinition.Bridges.D3d12Bridge.Problem`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L219)

Why Direct3D 12 is not available, or null.

### struct `ReDefinition.Bridges.D3d12Bridge.Capabilities`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L234)

What the proxy's Direct3D 12 device supports, as KspD3d12Capabilities gives it.

### field `ReDefinition.Bridges.D3d12Bridge.Capabilities.FeatureLevel`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L238)

D3D\_FEATURE\_LEVEL, D3D\_SHADER\_MODEL, D3D12\_RAYTRACING\_TIER, D3D12\_MESH\_SHADER\_TIER and
D3D12\_VARIABLE\_SHADING\_RATE\_TIER, as Direct3D encodes them.

### field `ReDefinition.Bridges.D3d12Bridge.Capabilities.ShaderModel`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L239)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.Capabilities.RaytracingTier`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L240)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.Capabilities.MeshShaderTier`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L241)

(with the comment of the run above)

### field `ReDefinition.Bridges.D3d12Bridge.Capabilities.VariableShadingRateTier`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L242)

(with the comment of the run above)

### method `ReDefinition.Bridges.D3d12Bridge.Query(Capabilities)`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L246)

The device's capabilities; false, and all of them 0, while the proxy has no Direct3D 12 device.

### constant `ReDefinition.Bridges.D3d12Bridge.Compiled`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L263)

What Compile answers: compiled, the compiler's errors, or no compiler reached.

### constant `ReDefinition.Bridges.D3d12Bridge.CompilerErrors`

[line 264](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L264)

(with the comment of the run above)

### constant `ReDefinition.Bridges.D3d12Bridge.NotCompiled`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L265)

(with the comment of the run above)

### method `ReDefinition.Bridges.D3d12Bridge.Compile(string,string,string,byte[],string)`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L271)

HLSL to DXBC in the proxy (CompileComputeShader in D3d12Compute.h): from source, or
from the file at path when source is null. Compiled with the bytecode, and messages
the compiler's warnings; CompilerErrors with its errors in messages; NotCompiled when
no compiler was reached -- no proxy, no d3dcompiler\_47.dll --, with the reason.

### method `ReDefinition.Bridges.D3d12Bridge.CreateComputePass(string,byte[],string)`

[line 312](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L312)

A handle above 0, or 0 when the pass cannot be sent. The pipeline is built
on the render thread, or at the first dispatch once the proxy has its device.

### method `ReDefinition.Bridges.D3d12Bridge.PassState(int,string)`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L347)

1 built, 0 not yet -- the render thread has not come to it, or the proxy has
no device yet --, -1 failed or unknown.

### method `ReDefinition.Bridges.D3d12Bridge.Dispatch(CommandBuffer,int,RenderTexture[],RenderTexture[],byte[],int,int,int,bool,string)`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L377)

One dispatch of a pass, recorded into the buffer, or executed at once without one. With nextFrame its
results are copied back at the pass's next dispatch. False, with the reason, where the pass is unknown, the
limits are passed, a texture is not created, or the ring is full.

### field `ReDefinition.Bridges.D3d12Bridge.ownDispatch`

[line 447](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L447)

The buffer a dispatch executed at once is recorded into, kept: a mod may
dispatch in every frame.

### method `ReDefinition.Bridges.D3d12Bridge.DestroyComputePass(int)`

[line 450](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L450)

The pass goes on the render thread; its bytecode is freed once the render thread is past it.

### method `ReDefinition.Bridges.D3d12Bridge.ReleaseTexture(RenderTexture)`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L466)

The proxy releases its shared copy of the texture, as a mod asks before it destroys the texture.

### method `ReDefinition.Bridges.D3d12Bridge.Native(RenderTexture,string,int,IntPtr,string)`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L480)

The texture's name in the refusal put together only where there is one: every
dispatch asks for each of its textures.

### method `ReDefinition.Bridges.D3d12Bridge.ExecuteOwned(int,T)`

[line 493](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L493)

A packet in memory of its own, its event executed at once.

### method `ReDefinition.Bridges.D3d12Bridge.FreeRetired`

[line 506](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/D3d12Bridge.cs#L506)

Frees the retired memory FramesBehind frames or more old, which the render thread has read.

