# src/Bridges/AmdUpscalerBridge.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs)

### class `ReDefinition.Bridges.AmdUpscalerBridge`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L15)

The managed half of AMD's upscaler; the native half is AmdUpscaler.h in the
dxgi.dll proxy, which runs AMD's DLL on its D3D12 device and copies the result
back into Unity's texture (NativeUpscalerLink).

Which upscaler that is, is the DLL's choice for the GPU: FSR 4 where the DLL
and the GPU have it, otherwise the FSR 3.1 the DLL carries; the proxy's status
names it. amd\_fidelityfx\_upscaler\_dx12.dll is the player's.

### constant `ReDefinition.Bridges.AmdUpscalerBridge.Proxy`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L18)

The proxy's file name, as the DllImports below resolve it in this process.

### struct `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L21)

Field order and types as AmdUpscalerPacket in AmdUpscaler.h.

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.Size`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L25)

The packet's size and PacketMagic, set by Submit.

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.Magic`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.Colour`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L29)

Unity's native textures: the frame at render size, what the upscaler writes at output size, depth
and motion vectors.

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.Output`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.Depth`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.MotionVectors`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.RenderWidth`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L34)

The render and the output size in pixels.

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.RenderHeight`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.OutputWidth`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.OutputHeight`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.Flags`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L39)

NativeUpscalerLink's flags: HDR, inverted depth, auto exposure, reset.

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.JitterX`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L41)

The frame's subpixel jitter, and what turns the motion vectors into pixels.

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.JitterY`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.MotionVectorScaleX`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.MotionVectorScaleY`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.Sharpness`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L46)

RCAS after the upscaler, 0 to 1; 0 switches it off.

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.FrameTimeDeltaMs`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L48)

The time since the last frame in milliseconds, the camera's clip planes and vertical field of view.

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.CameraNear`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.CameraFar`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.VerticalFovRadians`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.Reactive`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L53)

The optional reactive and transparency-and-composition masks at render size; zero for none.

### field `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.TransparencyAndComposition`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L54)

(with the comment of the run above)

### method `ReDefinition.Bridges.AmdUpscalerBridge.AmdPacket.CopyFrom(AmdPacket)`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L57)

Into the ring's boxed copy, so a frame's packet is marshalled without a new box.

### constant `ReDefinition.Bridges.AmdUpscalerBridge.PacketMagic`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L64)

The proxy's magic for this packet, checked on every one.

### method `ReDefinition.Bridges.AmdUpscalerBridge.KspAmdUpscalerPacketSize`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L67)

The native packet's size in bytes, checked against this one's.

### method `ReDefinition.Bridges.AmdUpscalerBridge.KspAmdUpscalerStatus(StringBuilder,int)`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L72)

What the native side sees, as text: 1 running, -1 stopped, -2 stopped for a reason that stands, 0 not
yet.

### method `ReDefinition.Bridges.AmdUpscalerBridge.KspAmdUpscalerReady`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L76)

1 while the proxy presents through Direct3D 12 and AMD's upscaler has its devices.

### method `ReDefinition.Bridges.AmdUpscalerBridge.KspAmdUpscalerProvider(StringBuilder,int)`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L81)

Which FSR runs, as text: 1 FSR 4, 2 the DLL's FSR 3 on a GPU it offers no FSR 4, 3 an earlier DLL's FSR,
0 before a context.

### field `ReDefinition.Bridges.AmdUpscalerBridge.providerBuffer`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L85)

The text KspAmdUpscalerProvider answers into, reused.

### field `ReDefinition.Bridges.AmdUpscalerBridge.shownKind`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L88)

The name as last made, made anew only when the proxy's answer changes: the
row asks every frame.

### field `ReDefinition.Bridges.AmdUpscalerBridge.shownSource`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L89)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmdUpscalerBridge.shownName`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L90)

(with the comment of the run above)

### field `ReDefinition.Bridges.AmdUpscalerBridge.providerMissing`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L92)

A proxy older than the export says nothing, once found out.

### method `ReDefinition.Bridges.AmdUpscalerBridge.RunningName`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L98)

Which FSR the DLL runs, for the settings row: "FSR 4.1.1", or "FSR 3.1.5
fallback" where the DLL is FSR 4's but offers this GPU only the FSR 3 it
carries (AmdUpscaler::Provider); null before it made a context, or without
the proxy's export.

### method `ReDefinition.Bridges.AmdUpscalerBridge.Same(StringBuilder,string)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L123)

Whether the builder holds the same text, compared without making a string of it.

### field `ReDefinition.Bridges.AmdUpscalerBridge.link`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L135)

The link to the proxy's AMD upscaler: render events 4 (a frame) and 5 (the rig gone), probed through
KspAmdUpscalerReady.

### property `ReDefinition.Bridges.AmdUpscalerBridge.Link`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L140)

The link, for the rig's state and teardown.

### property `ReDefinition.Bridges.AmdUpscalerBridge.Offered`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L148)

Offered where the proxy has it and presents through Direct3D 12, which
AMD's API needs. Whether the DLL is there, and which version it runs, the
proxy says once frames arrive (State).

### method `ReDefinition.Bridges.AmdUpscalerBridge.WhyNotOffered`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L154)

Why AMD's upscaler is not offered, for the settings row's tooltip; null where it is.

### method `ReDefinition.Bridges.AmdUpscalerBridge.Submit(CommandBuffer,AmdPacket)`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/AmdUpscalerBridge.cs#L174)

A frame for AMD's upscaler, recorded into the upscaler's buffer with its size and magic set; false where
the link is not ready or the ring refused it.

