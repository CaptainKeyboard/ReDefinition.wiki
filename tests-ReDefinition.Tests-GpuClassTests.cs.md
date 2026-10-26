# tests/ReDefinition.Tests/GpuClassTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs)

## class `ReDefinition.Tests.GpuClassTests`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L9)

The class a graphics card falls in (GpuClasses.Of), which a profile's
values are chosen by.

### constant `ReDefinition.Tests.GpuClassTests.Nvidia`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L13)

The PCI vendor ids of NVIDIA, AMD and Intel.

### constant `ReDefinition.Tests.GpuClassTests.Amd`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L14)

(with the comment of the run above)

### constant `ReDefinition.Tests.GpuClassTests.Intel`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L15)

(with the comment of the run above)

### method `ReDefinition.Tests.GpuClassTests.NvidiaCardsByTheirName(string,string)`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L19)

Without NVAPI an NVIDIA card's class comes from its name: the RTX model number's generation, A for
Ampere workstation cards, Ada for Ada's; a GTX is NvidiaOlder.

### method `ReDefinition.Tests.GpuClassTests.NvidiaCardsByNvapisArchitecture(uint,uint,string)`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L37)

Where NVAPI answers, its architecture decides over the name: a Turing implementation DLSS does not run
on (a GTX 16) is NvidiaOlder, Ampere an RTX 30, Ada an RTX 40, Blackwell an RTX 50.

### method `ReDefinition.Tests.GpuClassTests.RadeonCardsByTheirName(string,string)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L52)

A Radeon's class by the first digit of its RX model number; a Radeon without one, an integrated
graphics, is RadeonOlder.

### method `ReDefinition.Tests.GpuClassTests.IntelAndTheRest`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L64)

Any Intel adapter is Intel, another vendor's Other, and no vendor at all Unknown.

### method `ReDefinition.Tests.GpuClassTests.AClassIsReadByItsName`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/GpuClassTests.cs#L73)

A class is read from a profile line by its name in any letter case; another text or a number is Unknown.

