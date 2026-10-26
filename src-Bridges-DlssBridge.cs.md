# src/Bridges/DlssBridge.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs)

### enum `ReDefinition.Bridges.DlssPreset`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L13)

NGX's render preset hints as the proxy passes them on (Dlss.h): Default lets
the DLSS library choose for each mode. The numbers are NGX's; NGX's own log
shows K = 11 ("Using App hint Preset K").

### enum member `ReDefinition.Bridges.DlssPreset.Default`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L16)

No hint: the DLSS library's own preset for the mode.

### enum member `ReDefinition.Bridges.DlssPreset.J`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L18)

The presets J to M, by NGX's numbers.

### enum member `ReDefinition.Bridges.DlssPreset.K`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L19)

(with the comment of the run above)

### enum member `ReDefinition.Bridges.DlssPreset.L`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L20)

(with the comment of the run above)

### enum member `ReDefinition.Bridges.DlssPreset.M`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L21)

(with the comment of the run above)

### enum `ReDefinition.Bridges.DlssModel`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L31)

The DLSS model the player chooses, in every mode, or DLSS's own choice for each mode.
NVIDIA's DLSS Programming Guide (31 March 2026, 3.12): Preset K is the transformer
model before L and M; Preset L "Delivers a sharper, more stable image with less
ghosting than Preset J, K but are more expensive performance wise"; Preset M
"Delivers similar image quality improvements as Preset L but closer in speed to
Presets J, K". With Default, nvngx\_dlss.dll 310.9.1 takes K for DLAA, quality and
balanced, M for performance and L for ultra performance (NGX's log).

### enum member `ReDefinition.Bridges.DlssModel.Default`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L34)

DLSS's own choice for each mode.

### enum member `ReDefinition.Bridges.DlssModel.K`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L36)

Preset K, M or L in every mode, in the order the settings row lists them.

### enum member `ReDefinition.Bridges.DlssModel.M`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L37)

(with the comment of the run above)

### enum member `ReDefinition.Bridges.DlssModel.L`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L38)

(with the comment of the run above)

### class `ReDefinition.Bridges.DlssModels`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L42)

DlssModel as the proxy and the settings row take it.

### method `ReDefinition.Bridges.DlssModels.Preset(DlssModel)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L45)

The preset hint the packet carries for the model; a probe's preset overrides it.

### field `ReDefinition.Bridges.DlssModels.probePreset`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L58)

-redefinitionProbeDlssPreset J|K|L|M: that preset in every mode, for a probe's run.

### method `ReDefinition.Bridges.DlssModels.ProbePreset`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L61)

The preset named after -redefinitionProbeDlssPreset on the command line; null without one.

### method `ReDefinition.Bridges.DlssModels.Name(DlssModel)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L70)

The model as the settings row and the log show it: "Default" or "Preset K".

### class `ReDefinition.Bridges.DlssBridge`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L80)

The managed half of DLSS; the native half is Dlss.h in the dxgi.dll proxy, which
evaluates DLSS on Unity's own D3D11 device (NativeUpscalerLink).

nvngx\_dlss.dll comes from NVIDIA's release (NvidiaDownloader).

### constant `ReDefinition.Bridges.DlssBridge.Proxy`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L83)

The proxy's file name, as the DllImports below resolve it in this process.

### struct `ReDefinition.Bridges.DlssBridge.DlssPacket`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L87)

Field order and types as DlssPacket in Dlss.h; size and magic are checked
on both sides.

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.Size`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L91)

The packet's size and PacketMagic, set by Submit.

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.Magic`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L92)

(with the comment of the run above)

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.Colour`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L95)

Unity's native textures: the frame at render size, what DLSS writes at output size, depth and
motion vectors.

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.Output`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L96)

(with the comment of the run above)

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.Depth`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L97)

(with the comment of the run above)

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.MotionVectors`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L98)

(with the comment of the run above)

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.RenderWidth`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L100)

The render and the output size in pixels.

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.RenderHeight`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L101)

(with the comment of the run above)

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.OutputWidth`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.OutputHeight`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.Quality`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L105)

NGX's quality value (Quality) and preset hint (DlssPreset).

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.Preset`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L106)

(with the comment of the run above)

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.Flags`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L108)

NativeUpscalerLink's flags: HDR, inverted depth, auto exposure, reset.

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.JitterX`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L110)

The frame's subpixel jitter, and what turns the motion vectors into pixels.

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.JitterY`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L111)

(with the comment of the run above)

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.MotionVectorScaleX`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Bridges.DlssBridge.DlssPacket.MotionVectorScaleY`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L113)

(with the comment of the run above)

### method `ReDefinition.Bridges.DlssBridge.DlssPacket.CopyFrom(DlssPacket)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L116)

Into the ring's boxed copy, so a frame's packet is marshalled without a new box.

### constant `ReDefinition.Bridges.DlssBridge.PacketMagic`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L123)

The proxy's kDlssPacketMagic, checked on every packet.

### method `ReDefinition.Bridges.DlssBridge.KspDlssPacketSize`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L126)

The native DlssPacket's size in bytes, checked against this one's.

### method `ReDefinition.Bridges.DlssBridge.KspDlssStatus(StringBuilder,int)`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L131)

What the native side sees, as text: 1 running, -1 stopped, -2 stopped for a reason that stands, 0 not
yet.

### method `ReDefinition.Bridges.DlssBridge.KspDlssRenderSizes(uint,uint,int,uint[],uint[],uint[])`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L136)

The optimal render size and the range DLSS asked for at an output size and quality, width and height
each; 0 before a feature or a query was made for them.

### field `ReDefinition.Bridges.DlssBridge.link`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L142)

The link to the proxy's DLSS: render events 2 (a frame) and 3 (the rig gone), probed through
KspDlssRenderSizes2 so a proxy of another layout is not sent anything.

### property `ReDefinition.Bridges.DlssBridge.Link`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L147)

The link, for the rig's state and teardown.

### struct `ReDefinition.Bridges.DlssBridge.SizeQuery`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L153)

Field order and types as DlssSizeQuery in Dlss.h.

### field `ReDefinition.Bridges.DlssBridge.SizeQuery.Size`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L157)

The query's size and SizeQueryMagic, any of Unity's textures for its device, and the output size.

### field `ReDefinition.Bridges.DlssBridge.SizeQuery.Magic`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L158)

(with the comment of the run above)

### field `ReDefinition.Bridges.DlssBridge.SizeQuery.Texture`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L159)

(with the comment of the run above)

### field `ReDefinition.Bridges.DlssBridge.SizeQuery.OutputWidth`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L160)

(with the comment of the run above)

### field `ReDefinition.Bridges.DlssBridge.SizeQuery.OutputHeight`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L161)

(with the comment of the run above)

### method `ReDefinition.Bridges.DlssBridge.SizeQuery.CopyFrom(SizeQuery)`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L164)

Into the ring's boxed copy, as the packets' own.

### constant `ReDefinition.Bridges.DlssBridge.SizeQueryMagic`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L171)

The query's magic and the render event the proxy answers it in (Dlss::OnSizeQuery).

### constant `ReDefinition.Bridges.DlssBridge.SizeQueryEvent`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L172)

(with the comment of the run above)

### property `ReDefinition.Bridges.DlssBridge.Offered`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L177)

Whether to offer DLSS: the proxy has it, and KSP renders on an NVIDIA GPU.
Whether that GPU is an RTX one, and whether a player's nvngx\_dlss.dll is
there, only NGX can say (State).

### method `ReDefinition.Bridges.DlssBridge.WhyNotOffered`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L183)

Why DLSS is not offered, for the settings row's tooltip; null where it is.

### method `ReDefinition.Bridges.DlssBridge.Submit(CommandBuffer,DlssPacket)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L193)

A frame for DLSS, recorded into the upscaler's buffer with its size and magic set; false where the link
is not ready or the ring refused it.

### method `ReDefinition.Bridges.DlssBridge.RequestRenderSizes(IntPtr,Vector2Int)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L205)

Asks the proxy for every mode's render size at this output size, before a
rig is built at one of them: answered on the render thread and readable
through RenderSize a frame or two later. The texture is any of Unity's,
for its device.

### method `ReDefinition.Bridges.DlssBridge.RenderSize(Vector2Int,int,Vector2Int)`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L222)

The render size DLSS asked for at this output size and quality value
(guide 5.2.8), once the proxy has made a feature or answered a query for
them; false before.

### method `ReDefinition.Bridges.DlssBridge.Quality(Fsr3Upscaler.QualityMode)`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/DlssBridge.cs#L242)

ReDefinition's modes as NGX's quality values: performance 0, balanced 1,
quality 2, ultra performance 3, DLAA 5. The guide's modes (3.2.1) have no
ultra quality; that mode runs as quality.

