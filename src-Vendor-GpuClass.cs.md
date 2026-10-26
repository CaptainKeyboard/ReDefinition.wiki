# src/Vendor/GpuClass.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs)

## enum `ReDefinition.Vendor.GpuClass`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L10)

The classes of graphics card the profiles' values differ by: what the card
can run, not a model. A profile line "K (Rtx20 Rtx30), L" gives K to the
first two and L to the rest (ProfileValue).

### enum member `ReDefinition.Vendor.GpuClass.Unknown`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L13)

Not asked yet, or the adapter did not say.

### enum member `ReDefinition.Vendor.GpuClass.Rtx20`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L15)

GeForce RTX 20 (Turing) and the cards of that generation.

### enum member `ReDefinition.Vendor.GpuClass.Rtx30`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L17)

GeForce RTX 30 and RTX A (Ampere).

### enum member `ReDefinition.Vendor.GpuClass.Rtx40`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L19)

GeForce RTX 40 and RTX Ada (Ada Lovelace).

### enum member `ReDefinition.Vendor.GpuClass.Rtx50`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L21)

GeForce RTX 50 (Blackwell).

### enum member `ReDefinition.Vendor.GpuClass.NvidiaOlder`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L23)

An NVIDIA card without DLSS: GeForce GTX, or older.

### enum member `ReDefinition.Vendor.GpuClass.Radeon7000`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L25)

Radeon RX 7000 (RDNA 3) and newer but the RX 9000: FSR 4 where AMD's DLL has it.

### enum member `ReDefinition.Vendor.GpuClass.Radeon9000`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L27)

Radeon RX 9000 (RDNA 4): FSR 4 and FSR Ray Regeneration.

### enum member `ReDefinition.Vendor.GpuClass.RadeonOlder`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L29)

A Radeon before the RX 7000, or an APU graphics core.

### enum member `ReDefinition.Vendor.GpuClass.Intel`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L31)

Intel Arc and the other Intel adapters.

### enum member `ReDefinition.Vendor.GpuClass.Other`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L33)

Anything else: an adapter of another vendor, or an AMD one that is no Radeon.

## class `ReDefinition.Vendor.GpuClasses`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L37)

The GpuClass of the card KSP renders on, and what the profiles and settings ask of one.

### constant `ReDefinition.Vendor.GpuClasses.Nvidia`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L40)

The PCI vendor ids of NVIDIA, AMD and Intel.

### constant `ReDefinition.Vendor.GpuClasses.Amd`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L41)

(with the comment of the run above)

### constant `ReDefinition.Vendor.GpuClasses.IntelVendor`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L42)

(with the comment of the run above)

### constant `ReDefinition.Vendor.GpuClasses.Ampere`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L46)

NVAPI's architecture ids (nvapi.h): Turing 0x160, Ampere 0x170, Ada 0x190,
Blackwell 0x1B0.

### constant `ReDefinition.Vendor.GpuClasses.Blackwell`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Vendor.GpuClasses.current`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L50)

The class once it is certain; Unknown until then, so that Current asks again.

### property `ReDefinition.Vendor.GpuClasses.Current`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L54)

The card KSP renders on. Asked once the proxy has answered (NVAPI's architecture),
by the adapter's name before.

### method `ReDefinition.Vendor.GpuClasses.Spoofed`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L83)

Whether the package that makes an RTX 30 or 20 pass for a newer card lies next to KSP\_x64.exe.

### method `ReDefinition.Vendor.GpuClasses.Of(int,string,uint,uint)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L97)

The class of an adapter. For NVIDIA the architecture NVAPI gave, if it did (0 if not);
otherwise the name.

### method `ReDefinition.Vendor.GpuClasses.OfNvidia(string,uint,uint)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L108)

An NVIDIA card's class: by NVAPI's architecture where it answered, else by the RTX and model number in
its name; Unknown for a name it cannot place.

### method `ReDefinition.Vendor.GpuClasses.OfAmd(string)`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L141)

A Radeon's class by the first digit of its RX model number; RadeonOlder for a Radeon without one.

### method `ReDefinition.Vendor.GpuClasses.IsRtx(GpuClass)`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L154)

Whether the card is a GeForce RTX or an NVIDIA RTX workstation card, Turing or newer.

### method `ReDefinition.Vendor.GpuClasses.IsRtx20Or30(GpuClass)`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L161)

Whether the card is one of an RTX 20 or 30: the generations NVIDIA gives neither
multi frame generation nor Dynamic.

### method `ReDefinition.Vendor.GpuClasses.Parse(string)`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Vendor/GpuClass.cs#L167)

The class by the name a profile line writes, or Unknown.

