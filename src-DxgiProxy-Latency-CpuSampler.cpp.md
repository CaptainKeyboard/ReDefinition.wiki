# src/DxgiProxy/Latency/CpuSampler.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp)

## struct `redefinition::Module`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L26)

A loaded module's address range, for telling return addresses from other values.

### field `redefinition::Module::base`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L29)

Where its image begins and ends, and its path.

### field `redefinition::Module::end`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L30)

(with the comment of the run above)

### field `redefinition::Module::name`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L31)

(with the comment of the run above)

## struct `redefinition::BasicInformation`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L53)

THREAD\_BASIC\_INFORMATION as NtQueryInformationThread fills it: only the TEB's address is read.

### field `redefinition::BasicInformation::exitStatus`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L56)

In the layout ntdll writes, the TEB's address second.

### field `redefinition::BasicInformation::tebBase`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L57)

(with the comment of the run above)

### field `redefinition::BasicInformation::clientId`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L58)

(with the comment of the run above)

### field `redefinition::BasicInformation::affinity`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L59)

(with the comment of the run above)

### field `redefinition::BasicInformation::priority`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L60)

(with the comment of the run above)

### field `redefinition::BasicInformation::basePriority`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L61)

(with the comment of the run above)

### variable `redefinition::kStackCopy`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L22)

The bytes of the stack copied from its top a sample, and the most module addresses kept from them.

### variable `redefinition::kCallers`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L23)

(with the comment of the run above)

### function `redefinition::CopyStack(void * into ,const void * from ,size_t size)`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L36)

A plain copy, guarded: the thread is stopped, its stack is there, but the
bound is only as good as the TEB's.

### type `redefinition::PULONG`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L50)

NtQueryInformationThread's signature, the function looked up in ntdll.dll by name.

### function `redefinition::StackBase(HANDLE thread)`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L65)

The top of the thread's stack, from its TEB (NT\_TIB::StackBase).

### function `redefinition::Modules`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L79)

The process's loaded modules with their address ranges and paths, sorted by base.

### function `redefinition::InModule(const std vector Module & modules ,uint64_t address)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L102)

Whether the address lies in one of the modules, which are sorted by base.

### function `redefinition::CpuSampler::Get`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L114)

The one instance, for the process.

### function `redefinition::CpuSampler::Start(int forSeconds ,const std wstring & into)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L120)

(documented at its other declaration)

### function `redefinition::CpuSampler::ThreadProc(LPVOID self)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L145)

The sampling thread's entry.

### function `redefinition::CpuSampler::Run`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.cpp#L153)

The sampling: about a thousand stops of the main thread a second, each its instruction pointer and the
values on its stack that point into a module, then the file; the handle closed and the sampler free again.

