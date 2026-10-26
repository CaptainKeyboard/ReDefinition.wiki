# src/DxgiProxy/Latency/LoadMonitor.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h)

## struct `redefinition::LoadSample`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L18)

One second's load: the two threads' share of a core, the GPU engine's and this process' part of it.

### field `redefinition::LoadSample::mainThread`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L20)

percent of one core; -1 when unknown

### field `redefinition::LoadSample::renderThread`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L21)

(with the comment of the run above)

### field `redefinition::LoadSample::gpu`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L22)

the busiest 3D engine of this process's adapter

### field `redefinition::LoadSample::gpuThisProcess`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L23)

this process's share of that engine

## class `redefinition::LoadMonitor`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L27)

The sampler of the main and render threads' CPU time and the GPU's load, described above.

### function `redefinition::LoadMonitor::Get`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L31)

The one instance, for the process.

### function `redefinition::LoadMonitor::SetAllowed(bool allowed)`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L35)

From DllMain, with enabled from the ini: with enabled=0 the proxy
does nothing at all, and this monitor neither.

### function `redefinition::LoadMonitor::Allowed`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L37)

Whether the ini lets the monitor run (SetAllowed).

### function `redefinition::LoadMonitor::ReportMemory`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L41)

Into the log with every report: what the game holds, what Windows has
left, and this process's video memory against its budget.

### function `redefinition::LoadMonitor::ReportJobLimitOnce`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L44)

Whether a job object caps what the game may commit, said once.

### function `redefinition::LoadMonitor::RegisterMainThread`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L47)

The game's main thread, named by the mod from that thread.

### function `redefinition::LoadMonitor::NoteRenderThread(int reportSeconds)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L52)

The thread that presents, noted by the proxy on every Present, with
the report interval -- read there, on the thread that also reloads
the ini, so it cannot race the reload.

### function `redefinition::LoadMonitor::Latest(LoadSample & sample)`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L55)

The last completed second. False before one has completed.

### function `redefinition::LoadMonitor::LoadMonitor`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L59)

Only Get makes it.

### function `redefinition::LoadMonitor::SwapHandleLocked(HANDLE & handle ,DWORD id ,bool & failureLogged ,const char * what)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L63)

Opens a handle to the thread and puts it in place of the old one,
which it closes. Caller holds mutex.

### function `redefinition::LoadMonitor::EnsureStarted`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L66)

The sampling thread started once, from the game's threads, never from DllMain.

### function `redefinition::LoadMonitor::ThreadProc(LPVOID self)`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L68)

The sampling thread's entry, which lets nothing escape into the game.

### function `redefinition::LoadMonitor::Run`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L71)

The sampling thread: once a second the two threads' CPU time and the GPU engines' counters, the log
line every reportSeconds.

### field `redefinition::LoadMonitor::mutex`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L77)

Guards the handles, and is held while the sampler reads the thread
times through them, so a handle is never closed under it.

### field `redefinition::LoadMonitor::mainThread`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L78)

(with the comment of the run above)

### field `redefinition::LoadMonitor::mainThreadId`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L79)

(with the comment of the run above)

### field `redefinition::LoadMonitor::mainThreadFailed`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L80)

(with the comment of the run above)

### field `redefinition::LoadMonitor::renderThread`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L81)

(with the comment of the run above)

### field `redefinition::LoadMonitor::renderThreadFailed`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L82)

(with the comment of the run above)

### field `redefinition::LoadMonitor::latest`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L90)

(with the comment of the run above)

### field `redefinition::LoadMonitor::haveLatest`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L91)

(with the comment of the run above)

### field `redefinition::LoadMonitor::started`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.h#L92)

(with the comment of the run above)

