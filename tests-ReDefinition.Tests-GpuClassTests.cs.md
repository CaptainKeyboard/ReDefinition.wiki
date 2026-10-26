# tests/ReDefinition.Tests/GpuClassTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs)

### class `ReDefinition.Tests.GpuClassTests`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L8)

The class a graphics card falls in (GpuClasses.Of), which a profile's
values are chosen by.

### constant `ReDefinition.Tests.GpuClassTests.Nvidia`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L12)

The PCI vendor ids of NVIDIA, AMD and Intel.

### constant `ReDefinition.Tests.GpuClassTests.Amd`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L13)

(with the comment of the run above)

### constant `ReDefinition.Tests.GpuClassTests.Intel`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L14)

(with the comment of the run above)

### method `ReDefinition.Tests.GpuClassTests.NvidiaCardsByTheirName(string,string)`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L18)

Without NVAPI an NVIDIA card's class comes from its name: the RTX model number's generation, A for
Ampere workstation cards, Ada for Ada's; a GTX is NvidiaOlder.

### method `ReDefinition.Tests.GpuClassTests.NvidiaCardsByNvapisArchitecture(uint,uint,string)`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L36)

Where NVAPI answers, its architecture decides over the name: a Turing implementation DLSS does not run
on (a GTX 16) is NvidiaOlder, Ampere an RTX 30, Ada an RTX 40, Blackwell an RTX 50.

### method `ReDefinition.Tests.GpuClassTests.RadeonCardsByTheirName(string,string)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L51)

A Radeon's class by the first digit of its RX model number; a Radeon without one, an integrated
graphics, is RadeonOlder.

### method `ReDefinition.Tests.GpuClassTests.IntelAndTheRest`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L63)

Any Intel adapter is Intel, another vendor's Other, and no vendor at all Unknown.

### method `ReDefinition.Tests.GpuClassTests.AClassIsReadByItsName`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L72)

A class is read from a profile line by its name in any letter case; another text or a number is Unknown.

