# src/Bridges/XessUpscalerBridge.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs)

### class `ReDefinition.Bridges.XessUpscalerBridge`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L16)

The managed half of XeSS; the native half is XessUpscaler.h in the dxgi.dll
proxy, which runs Intel's libxess.dll on its D3D12 device and copies the result
back into Unity's texture (NativeUpscalerLink).

XeSS on Direct3D 12 runs on "Other vendor GPU supporting SM 6.4 and with hardware
acceleration for DP4a", XMX on Intel Arc (xess\_sr\_developer\_guide\_english.md,
Requirements). libxess.dll is the player's. The packet is AMD's
(AmdUpscalerBridge.AmdPacket) with a magic of its own.

### constant `ReDefinition.Bridges.XessUpscalerBridge.Proxy`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L19)

The proxy's file name, as the DllImports below resolve it in this process.

### constant `ReDefinition.Bridges.XessUpscalerBridge.PacketMagic`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L22)

The proxy's magic for a XeSS packet, which tells it from one for AMD's upscaler.

### method `ReDefinition.Bridges.XessUpscalerBridge.KspXessUpscalerPacketSize`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L25)

The native packet's size in bytes, checked against AmdPacket's.

### method `ReDefinition.Bridges.XessUpscalerBridge.KspXessUpscalerStatus(StringBuilder,int)`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L29)

What the native side sees, as text, with the state AMD's upscaler reports it in.

### method `ReDefinition.Bridges.XessUpscalerBridge.KspXessUpscalerReady`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L33)

1 while the proxy presents through Direct3D 12 and XeSS has its devices.

### method `ReDefinition.Bridges.XessUpscalerBridge.KspXessUpscalerVersion(StringBuilder,int)`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L37)

The version libxess.dll reports, as text; 0 before the DLL is loaded.

### field `ReDefinition.Bridges.XessUpscalerBridge.versionBuffer`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L41)

The text KspXessUpscalerVersion answers into, reused.

### field `ReDefinition.Bridges.XessUpscalerBridge.shownName`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L44)

The name as last made, made anew only when the proxy's answer changes: the
row asks every frame.

### method `ReDefinition.Bridges.XessUpscalerBridge.RunningName`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L48)

Which XeSS libxess.dll reports, for the settings row: "XeSS 2.0.2"; null
before the DLL is loaded.

### method `ReDefinition.Bridges.XessUpscalerBridge.Same(StringBuilder,string)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L67)

Whether the builder holds the same text, compared without making a string of it.

### field `ReDefinition.Bridges.XessUpscalerBridge.link`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L79)

The link to the proxy's XeSS: render events 7 (a frame) and 8 (the rig gone), probed through
KspXessUpscalerReady and KspXessUpscalerVersion.

### property `ReDefinition.Bridges.XessUpscalerBridge.Link`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L89)

The link, for the rig's state and teardown.

### property `ReDefinition.Bridges.XessUpscalerBridge.Offered`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L97)

Offered where the proxy has it and presents through Direct3D 12, which
XeSS needs on a GPU that is not Intel's. Whether the DLL is there and the
GPU runs it, the proxy says once frames arrive (State).

### method `ReDefinition.Bridges.XessUpscalerBridge.WhyNotOffered`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L103)

Why XeSS is not offered, for the settings row's tooltip; null where it is.

### method `ReDefinition.Bridges.XessUpscalerBridge.Submit(CommandBuffer,AmdUpscalerBridge.AmdPacket)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/XessUpscalerBridge.cs#L123)

A frame for XeSS, recorded into the upscaler's buffer with its size and magic set; false where the link
is not ready or the ring refused it.

