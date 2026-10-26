# src/DxgiProxy/Upscalers/NvidiaGpu.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h)

## struct `redefinition::NvidiaGpuInfo`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h#L10)

An NVIDIA GPU as NVAPI names it.

### field `redefinition::NvidiaGpuInfo::architecture`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h#L13)

NV\_GPU\_ARCHITECTURE\_ID and NV\_GPU\_ARCH\_IMPLEMENTATION\_ID (nvapi.h).

### field `redefinition::NvidiaGpuInfo::implementation`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h#L14)

(with the comment of the run above)

## enum `redefinition::NvidiaGpuAnswer`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h#L25)

The NVIDIA GPU architecture of an adapter, through NVAPI (nvapi64.dll, part of NVIDIA's
driver). It finds it as Streamline does itself (sl.common's commonInterface.cpp). It takes the
physical GPUs and each one's LUID through its logical GPU. It returns the architecture of the
one with the adapter's LUID. The answer is not Found where the adapter is not NVIDIA's, or
NVAPI is not there or fails.

What decides whether NVIDIA's DLLs are offered for download before they
exist, and so before Streamline or NGX could be asked (NvidiaFiles.cs).

### enum member `redefinition::NvidiaGpuAnswer::Found`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h#L28)

The adapter is an NVIDIA GPU, its architecture known.

### enum member `redefinition::NvidiaGpuAnswer::NotNvidia`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h#L31)

No NVIDIA driver, or none of NVIDIA's GPUs is the adapter: asking again
changes nothing.

### enum member `redefinition::NvidiaGpuAnswer::NoAnswer`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h#L33)

NVAPI is there but did not answer this time.

### enum member `redefinition::NvidiaGpuAnswer::Incomplete`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h#L36)

NVAPI is there without a function asked for: a driver older than the
headers. Not asked again either.

### function `redefinition::NvidiaGpu(const LUID & adapter ,NvidiaGpuInfo & info)`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h#L39)

The adapter's architecture into info where the answer is Found.

### function `redefinition::NoteSwapChainAdapter(const LUID & adapter)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h#L45)

Records the adapter KSP creates its swapchain on, told by the factory hook whatever the proxy
does with the swapchain. It also asks NVAPI for the adapter's NVIDIA GPU there, at the game's
start. Only where NVAPI did not answer is it asked again from KnownNvidiaGpu, at most every
ten seconds and a few times.

### function `redefinition::KnownNvidiaGpu(NvidiaGpuInfo & info)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h#L47)

That adapter's NVIDIA GPU into info; false where it is none or NVAPI has not answered yet.

### function `redefinition::NvapiInterface(uint32_t id)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h#L51)

A function of NVAPI by its id (nvapi\_interface.h), NVAPI initialised; null
without NVIDIA's driver or where the driver lacks it.

### function `redefinition::NvidiaDriverVersion`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h#L55)

NVIDIA's display driver version, through NVAPI, as NVIDIA numbers it: 59716 for
597.16; 0 without NVIDIA's driver or where NVAPI does not answer.

### function `redefinition::SwapChainAdapter(LUID & adapter)`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.h#L58)

That adapter's LUID; false before a swapchain was made.

