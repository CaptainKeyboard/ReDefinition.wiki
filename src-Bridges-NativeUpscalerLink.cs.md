# src/Bridges/NativeUpscalerLink.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs)

### enum `ReDefinition.Bridges.UpscalerBackend`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L10)

The technique that upscales, in the order the settings row steps through them (Next).

### enum member `ReDefinition.Bridges.UpscalerBackend.Fsr3`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L13)

FSR 3 in the mod's own compute shaders (FSR3Unity), which runs wherever the mod does.

### enum member `ReDefinition.Bridges.UpscalerBackend.Dlss`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L15)

NVIDIA's DLSS in the proxy (DlssBridge).

### enum member `ReDefinition.Bridges.UpscalerBackend.Amd`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L17)

AMD's upscaler from the player's FidelityFX DLL in the proxy (AmdUpscalerBridge).

### enum member `ReDefinition.Bridges.UpscalerBackend.Xess`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L19)

Intel's XeSS from the player's DLL in the proxy (XessUpscalerBridge).

### class `ReDefinition.Bridges.UpscalerBackends`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L23)

What the settings and the rig ask of an UpscalerBackend.

### method `ReDefinition.Bridges.UpscalerBackends.Name(UpscalerBackend)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L26)

The technique as the settings row names it.

### method `ReDefinition.Bridges.UpscalerBackends.WhyNotOffered(UpscalerBackend)`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L39)

Why a technique cannot run in this installation, or null. FSR 3 runs
wherever the mod does.

### method `ReDefinition.Bridges.UpscalerBackends.Next(UpscalerBackend)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L51)

The next technique in order that can run here.

### method `ReDefinition.Bridges.UpscalerBackends.Link(UpscalerBackend)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L61)

The proxy's side of a technique that runs there; null for FSR 3.

### class `ReDefinition.Bridges.NativeUpscalerLink`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L81)

What DLSS (DlssBridge), AMD's upscaler (AmdUpscalerBridge) and XeSS
(XessUpscalerBridge) share in reaching the dxgi.dll proxy: whether it has their
exports in this build's form, a ring of packet slots the render thread reads, the
render events that carry a frame and the release, and the status.

The packets travel through the rig's dispatch buffer, executed from
OnRenderImage -- where a render event sees the frame's drawing (measured in a
Unity 2019.4 player with KSP's native graphics jobs).

### constant `ReDefinition.Bridges.NativeUpscalerLink.FlagHdr`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L84)

The flags the packets carry, as Dlss.h, AmdUpscaler.h and XessUpscaler.h read them.

### constant `ReDefinition.Bridges.NativeUpscalerLink.FlagDepthInverted`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L85)

(with the comment of the run above)

### constant `ReDefinition.Bridges.NativeUpscalerLink.FlagAutoExposure`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L86)

(with the comment of the run above)

### constant `ReDefinition.Bridges.NativeUpscalerLink.FlagReset`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L87)

(with the comment of the run above)

### constant `ReDefinition.Bridges.NativeUpscalerLink.Proxy`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L90)

The proxy's file name, as the DllImport below resolves it in this process.

### method `ReDefinition.Bridges.NativeUpscalerLink.KspFgGetRenderEventFunc`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L93)

The proxy's render event callback, shared by every technique and frame generation.

### field `ReDefinition.Bridges.NativeUpscalerLink.name`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L98)

As the constructor takes them: the technique's name for messages, its packet's type, its exports for
the native packet size and the status, its render events for a frame and the release, and the probe.

### field `ReDefinition.Bridges.NativeUpscalerLink.packetType`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L99)

(with the comment of the run above)

### field `ReDefinition.Bridges.NativeUpscalerLink.nativePacketSize`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L100)

(with the comment of the run above)

### field `ReDefinition.Bridges.NativeUpscalerLink.nativeStatus`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L101)

(with the comment of the run above)

### field `ReDefinition.Bridges.NativeUpscalerLink.packetEvent`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Bridges.NativeUpscalerLink.releaseEvent`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Bridges.NativeUpscalerLink.probe`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L104)

(with the comment of the run above)

### field `ReDefinition.Bridges.NativeUpscalerLink.statusBuffer`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L106)

The text Describe reads the status into, reused.

### field `ReDefinition.Bridges.NativeUpscalerLink.probed`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L110)

Whether Ready has asked the proxy; why the link is not ready, or null; the render event callback; the
ring the packets go through, made once ready.

### field `ReDefinition.Bridges.NativeUpscalerLink.problem`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L111)

(with the comment of the run above)

### field `ReDefinition.Bridges.NativeUpscalerLink.renderEvent`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Bridges.NativeUpscalerLink.ring`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L113)

(with the comment of the run above)

### property `ReDefinition.Bridges.NativeUpscalerLink.PacketSize`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L116)

The packet's size, once Ready.

### constructor `ReDefinition.Bridges.NativeUpscalerLink.NativeUpscalerLink(string,Type,Func<uint>,Func<StringBuilder,int,int>,int,int,Action)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L123)

probe: calls every further export the technique needs, so a proxy
without one is found here, with the reason, rather than on first use.

### property `ReDefinition.Bridges.NativeUpscalerLink.Ready`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L139)

Asked once. Until the proxy has answered in this build's form nothing is
sent, whatever went wrong on the way.

### method `ReDefinition.Bridges.NativeUpscalerLink.NotInstalled`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L188)

Windows' refusal of the proxy first, where it refused it (ProxyLoad).

### property `ReDefinition.Bridges.NativeUpscalerLink.Problem`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L195)

Why the technique cannot run through the proxy, or null where it can.

### method `ReDefinition.Bridges.NativeUpscalerLink.Submit(CommandBuffer,T)`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L201)

This frame's packet, its size and magic already set, into the buffer.

### method `ReDefinition.Bridges.NativeUpscalerLink.Issue(CommandBuffer,int,T)`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L207)

A packet into a slot of the ring and its event into the buffer.

### method `ReDefinition.Bridges.NativeUpscalerLink.Execute(int,T)`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L213)

Outside a frame's buffer, in the order of the frame: a query before a rig.

### method `ReDefinition.Bridges.NativeUpscalerLink.Release`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L224)

The rig is gone: the proxy lets go, in the order of the frame.

### method `ReDefinition.Bridges.NativeUpscalerLink.State`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L236)

1 while the proxy upscales frames, -1 once something stopped it, -2 when
that stands until the GPU, driver or DLL changes, 0 before its first
frame. A frame or two behind with multithreaded rendering.

### method `ReDefinition.Bridges.NativeUpscalerLink.Describe`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/NativeUpscalerLink.cs#L250)

What the proxy's side of the technique reports, as text, or why it cannot be asked.

