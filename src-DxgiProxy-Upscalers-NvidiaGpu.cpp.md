# src/DxgiProxy/Upscalers/NvidiaGpu.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp)

## struct `redefinition::LogicalGpuData`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L28)

A logical GPU's data (NvAPI\_GPU\_GetLogicalGpuInfo): its adapter and physical GPUs.

### field `redefinition::LogicalGpuData::version`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L31)

The version, the adapter's LUID behind a pointer, and the physical GPUs behind the logical one.

### field `redefinition::LogicalGpuData::osAdapterId`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L32)

(with the comment of the run above)

### field `redefinition::LogicalGpuData::physicalGpuCount`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L33)

(with the comment of the run above)

### field `redefinition::LogicalGpuData::kMaxPhysicalGpus`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L34)

(with the comment of the run above)

### field `redefinition::LogicalGpuData::reserved`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L35)

(with the comment of the run above)

## struct `redefinition::ArchInfo`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L39)

A physical GPU's architecture (NvAPI\_GPU\_GetArchInfo).

### field `redefinition::ArchInfo::version`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L42)

The version, then NV\_GPU\_ARCHITECTURE\_ID, NV\_GPU\_ARCH\_IMPLEMENTATION\_ID and the revision.

### field `redefinition::ArchInfo::architecture`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L43)

(with the comment of the run above)

### field `redefinition::ArchInfo::implementation`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L44)

(with the comment of the run above)

### field `redefinition::ArchInfo::revision`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L45)

(with the comment of the run above)

### variable `redefinition::kInitialize`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L17)

Declared from NVIDIA's NVAPI headers (MIT; nvapi.h, nvapi\_lite\_common.h
and nvapi\_interface.h in the Streamline SDK's external/nvapi): the
functions' ids for nvapi64.dll's nvapi\_QueryInterface, and the two
structures used. Versions are MAKE\_NVAPI\_VERSION -- the structure's size
with the version number in the high word.

### variable `redefinition::kEnumPhysicalGpus`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L18)

(with the comment of the run above)

### variable `redefinition::kGetLogicalGpuFromPhysicalGpu`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L19)

(with the comment of the run above)

### variable `redefinition::kGetLogicalGpuInfo`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L20)

(with the comment of the run above)

### variable `redefinition::kGetArchInfo`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L21)

(with the comment of the run above)

### variable `redefinition::kMaxPhysicalGpus`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L22)

NVAPI\_MAX\_PHYSICAL\_GPUS

### variable `redefinition::kNvidiaDeviceNotFound`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L25)

"No NVIDIA display driver, or NVIDIA GPU driving a display, was found"
(nvapi\_lite\_common.h).

### function `redefinition::Version(size_t size ,uint32_t version)`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L49)

MAKE\_NVAPI\_VERSION: the structure's size, and the version above bit 16.

### type `redefinition::QueryInterfaceFn`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L56)

nvapi\_QueryInterface and the NVAPI functions taken through it; each returns an NvAPI\_Status, 0 for
NVAPI\_OK.

### type `redefinition::InitializeFn`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L57)

(with the comment of the run above)

### type `redefinition::EnumPhysicalGpusFn`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L58)

(with the comment of the run above)

### type `redefinition::GetLogicalGpuFromPhysicalGpuFn`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L59)

(with the comment of the run above)

### type `redefinition::GetLogicalGpuInfoFn`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L60)

(with the comment of the run above)

### type `redefinition::GetArchInfoFn`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L61)

(with the comment of the run above)

### function `redefinition::NvapiInterface(uint32_t id)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L64)

(documented at its other declaration)

### function `redefinition::NvidiaDriverVersion`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L76)

(documented at its other declaration)

### function `redefinition::NvidiaGpu(const LUID & adapter ,NvidiaGpuInfo & result)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L91)

The physical GPUs, each one's LUID through its logical GPU, and the architecture of the one with the
adapter's.

### variable `redefinition::kAttempts`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L159)

Attempts while NVAPI does not answer, ten seconds apart.

### variable `redefinition::kAttemptSpacingMs`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L160)

(with the comment of the run above)

### variable `redefinition::g_gpuMutex`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L162)

(with the comment of the run above)

### variable `redefinition::g_adapter`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L163)

(with the comment of the run above)

### variable `redefinition::g_adapterKnown`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L164)

(with the comment of the run above)

### variable `redefinition::g_gpu`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L165)

(with the comment of the run above)

### variable `redefinition::g_answer`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L166)

(with the comment of the run above)

### variable `redefinition::g_attempts`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L167)

(with the comment of the run above)

### variable `redefinition::g_nextAttempt`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L168)

(with the comment of the run above)

### function `redefinition::AskLocked`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L171)

Caller holds g\_gpuMutex. Logged when the answer differs from the last.

### function `redefinition::NoteSwapChainAdapter(const LUID & adapter)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L194)

(documented at its other declaration)

### function `redefinition::SwapChainAdapter(LUID & adapter)`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L206)

(documented at its other declaration)

### function `redefinition::KnownNvidiaGpu(NvidiaGpuInfo & info)`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NvidiaGpu.cpp#L215)

The swapchain adapter's NVIDIA GPU, NVAPI asked again where it did not answer, at most every ten seconds
and kAttempts times.

