# src/DxgiProxy/Latency/CpuSampler.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.h)

## class `redefinition::CpuSampler`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.h#L20)

The main thread's sampler described above, one run at a time.

### function `redefinition::CpuSampler::Get`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.h#L24)

The one instance, for the process.

### function `redefinition::CpuSampler::Start(int seconds ,const std wstring & path)`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.h#L28)

From the main thread: samples it for seconds into path, then stops. False if
a run is going on or the thread cannot be opened.

### function `redefinition::CpuSampler::CpuSampler`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.h#L32)

Only Get makes it.

### function `redefinition::CpuSampler::ThreadProc(LPVOID self)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.h#L34)

The sampling thread's entry.

### function `redefinition::CpuSampler::Run`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.h#L36)

Samples the thread for the seconds asked, writes the file and lets go of the handle.

### field `redefinition::CpuSampler::target`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.h#L39)

The main thread's handle, the seconds and the file of the run, and whether one is going on.

### field `redefinition::CpuSampler::seconds`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.h#L40)

(with the comment of the run above)

### field `redefinition::CpuSampler::path`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.h#L41)

(with the comment of the run above)

### field `redefinition::CpuSampler::running`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/CpuSampler.h#L42)

(with the comment of the run above)

