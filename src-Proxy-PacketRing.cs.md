# src/Proxy/PacketRing.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/PacketRing.cs)

## interface `ReDefinition.Proxy.IRingPacket1`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/PacketRing.cs#L10)

A packet a ring sends: copied into the one boxed copy the ring keeps of its type
(PacketRing.Issue), as this = packet. Marshal.StructureToPtr takes an object, and
boxing every packet anew would allocate with each of them, in every frame.

## class `ReDefinition.Proxy.PacketRing`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/PacketRing.cs#L23)

Packets for a render event of the dxgi.dll proxy, each in a slot of its own:
the render thread reads a packet some frames after the main thread wrote it.
Eight slots exceed how far the main thread runs ahead for one packet a frame;
more for more. Never freed: the render thread may still read a slot after the
rig is gone. For frame generation's packets (FrameGenerationBridge), the
upscalers' in the proxy (NativeUpscalerLink) and Direct3D 12 for mods
(D3d12Bridge).

### field `ReDefinition.Proxy.PacketRing.memory`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/PacketRing.cs#L26)

The slots' unmanaged memory, how many slots there are, and the slot the next packet goes into.

### field `ReDefinition.Proxy.PacketRing.slots`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/PacketRing.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Proxy.PacketRing.next`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/PacketRing.cs#L28)

(with the comment of the run above)

### constructor `ReDefinition.Proxy.PacketRing.PacketRing(int,int)`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/PacketRing.cs#L31)

Slots of packetSize bytes each, allocated at once.

### property `ReDefinition.Proxy.PacketRing.PacketSize`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/PacketRing.cs#L39)

A slot's size in bytes: the largest packet the ring sends.

### method `ReDefinition.Proxy.PacketRing.Issue(CommandBuffer,IntPtr,int,T)`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/PacketRing.cs#L43)

The packet into the next slot, and the event with the slot into the
buffer. One larger than the slots is not sent.

### field `ReDefinition.Proxy.PacketRing.Boxed.Value`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/PacketRing.cs#L61)

The one boxed copy of the type, made at its first packet.

## class `ReDefinition.Proxy.PacketRing.Boxed1`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/PacketRing.cs#L58)

Per packet type, for every ring: the main thread's only, as Issue is.

### method `ReDefinition.Proxy.IRingPacket.CopyFrom(T)`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/PacketRing.cs#L13)

This packet becomes a copy of the one given.

