# src/Bridges/GpuClass.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs)

### enum `ReDefinition.Bridges.GpuClass`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L9)

The classes of graphics card the profiles' values differ by: what the card
can run, not a model. A profile line "K (Rtx20 Rtx30), L" gives K to the
first two and L to the rest (ProfileValue).

### enum member `ReDefinition.Bridges.GpuClass.Unknown`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L12)

Not asked yet, or the adapter did not say.

### enum member `ReDefinition.Bridges.GpuClass.Rtx20`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L14)

GeForce RTX 20 (Turing) and the cards of that generation.

### enum member `ReDefinition.Bridges.GpuClass.Rtx30`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L16)

GeForce RTX 30 and RTX A (Ampere).

### enum member `ReDefinition.Bridges.GpuClass.Rtx40`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L18)

GeForce RTX 40 and RTX Ada (Ada Lovelace).

### enum member `ReDefinition.Bridges.GpuClass.Rtx50`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L20)

GeForce RTX 50 (Blackwell).

### enum member `ReDefinition.Bridges.GpuClass.NvidiaOlder`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L22)

An NVIDIA card without DLSS: GeForce GTX, or older.

### enum member `ReDefinition.Bridges.GpuClass.Radeon7000`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L24)

Radeon RX 7000 (RDNA 3) and newer but the RX 9000: FSR 4 where AMD's DLL has it.

### enum member `ReDefinition.Bridges.GpuClass.Radeon9000`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L26)

Radeon RX 9000 (RDNA 4): FSR 4 and FSR Ray Regeneration.

### enum member `ReDefinition.Bridges.GpuClass.RadeonOlder`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L28)

A Radeon before the RX 7000, or an APU graphics core.

### enum member `ReDefinition.Bridges.GpuClass.Intel`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L30)

Intel Arc and the other Intel adapters.

### enum member `ReDefinition.Bridges.GpuClass.Other`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L32)

Anything else: an adapter of another vendor, or an AMD one that is no Radeon.

### class `ReDefinition.Bridges.GpuClasses`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L36)

The GpuClass of the card KSP renders on, and what the profiles and settings ask of one.

### constant `ReDefinition.Bridges.GpuClasses.Nvidia`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L39)

The PCI vendor ids of NVIDIA, AMD and Intel.

### constant `ReDefinition.Bridges.GpuClasses.Amd`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L40)

(with the comment of the run above)

### constant `ReDefinition.Bridges.GpuClasses.IntelVendor`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L41)

(with the comment of the run above)

### constant `ReDefinition.Bridges.GpuClasses.Ampere`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L45)

NVAPI's architecture ids (nvapi.h): Turing 0x160, Ampere 0x170, Ada 0x190,
Blackwell 0x1B0.

### constant `ReDefinition.Bridges.GpuClasses.Blackwell`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Bridges.GpuClasses.current`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L49)

The class once it is certain; Unknown until then, so that Current asks again.

### property `ReDefinition.Bridges.GpuClasses.Current`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L53)

The card KSP renders on. Asked once the proxy has answered (NVAPI's architecture),
by the adapter's name before.

### method `ReDefinition.Bridges.GpuClasses.Spoofed`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L82)

Whether the package that makes an RTX 30 or 20 pass for a newer card lies next to KSP\_x64.exe.

### method `ReDefinition.Bridges.GpuClasses.Of(int,string,uint,uint)`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L96)

The class of an adapter. For NVIDIA the architecture NVAPI gave, if it did (0 if not);
otherwise the name.

### method `ReDefinition.Bridges.GpuClasses.OfNvidia(string,uint,uint)`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L107)

An NVIDIA card's class: by NVAPI's architecture where it answered, else by the RTX and model number in
its name; Unknown for a name it cannot place.

### method `ReDefinition.Bridges.GpuClasses.OfAmd(string)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L140)

A Radeon's class by the first digit of its RX model number; RadeonOlder for a Radeon without one.

### method `ReDefinition.Bridges.GpuClasses.IsRtx(GpuClass)`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L153)

Whether the card is a GeForce RTX or an NVIDIA RTX workstation card, Turing or newer.

### method `ReDefinition.Bridges.GpuClasses.IsRtx20Or30(GpuClass)`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L160)

Whether the card is one of an RTX 20 or 30: the generations NVIDIA gives neither
multi frame generation nor Dynamic.

### method `ReDefinition.Bridges.GpuClasses.Parse(string)`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Bridges/GpuClass.cs#L166)

The class by the name a profile line writes, or Unknown.

