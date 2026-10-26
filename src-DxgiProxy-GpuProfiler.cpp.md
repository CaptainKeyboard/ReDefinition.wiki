# src/DxgiProxy/GpuProfiler.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/GpuProfiler.cpp)

### function `redefinition::GpuProfiler::Get`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/GpuProfiler.cpp#L9)

(undocumented)

### function `redefinition::GpuProfiler::Attach(const void * newOwner ,ID3D11Device * newDevice ,ID3D11DeviceContext * newContext)`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/GpuProfiler.cpp#L19)

(undocumented)

### function `redefinition::GpuProfiler::Detach(const void * oldOwner)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/GpuProfiler.cpp#L34)

(undocumented)

### function `redefinition::GpuProfiler::SetEnabled(bool on)`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/GpuProfiler.cpp#L49)

(undocumented)

### function `redefinition::GpuProfiler::EnsureQueries`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/GpuProfiler.cpp#L56)

(undocumented)

### function `redefinition::GpuProfiler::Collect`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/GpuProfiler.cpp#L86)

The oldest pending frames whose disjoint query has its answer: their stamps are
read and the newest of them kept. Never waits: a frame not done yet is asked again
at the next Present.

### function `redefinition::GpuProfiler::BeginFrame`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/GpuProfiler.cpp#L120)

(undocumented)

### function `redefinition::GpuProfiler::OnMarker(int id)`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/GpuProfiler.cpp#L134)

(undocumented)

### function `redefinition::GpuProfiler::OnPresent`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/GpuProfiler.cpp#L158)

(undocumented)

### function `redefinition::GpuProfiler::SetLabel(int id ,const wchar_t * label)`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/GpuProfiler.cpp#L192)

(undocumented)

### function `redefinition::GpuProfiler::Read(int * ids ,float * ms ,int capacity ,int * frameNumber)`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/GpuProfiler.cpp#L202)

(undocumented)

