# src/DxgiProxy/Latency/LoadMonitor.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp)

## struct `redefinition::ThreadClock`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L49)

One thread's share of a core since its last sample; -1 on the first
sample of a handle, or when it could not be read.

### field `redefinition::ThreadClock::sampled`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L52)

The handle last sampled, and its CPU time then.

### field `redefinition::ThreadClock::last`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L53)

(with the comment of the run above)

### function `redefinition::ThreadClock::Sample(HANDLE thread ,bool read ,uint64_t now ,double seconds)`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L57)

The share of a core since the last sample of the same handle, at most 100; -1 where read is false
(and the handle forgotten), on a new handle, or a clock that went back.

## struct `redefinition::Pdh`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L81)

Windows' performance counters, loaded by hand like every optional
system library here: a proxy that cannot find one still has to let
the game start.

### type `redefinition::Pdh::OpenQueryFn`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L84)

PdhOpenQueryW, PdhAddEnglishCounterW, PdhCollectQueryData and PdhGetFormattedCounterArrayW.

### type `redefinition::Pdh::AddEnglishCounterFn`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L85)

(with the comment of the run above)

### type `redefinition::Pdh::CollectFn`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L86)

(with the comment of the run above)

### type `redefinition::Pdh::GetArrayFn`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L87)

(with the comment of the run above)

### field `redefinition::Pdh::openQuery`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L91)

The functions, resolved by Load.

### field `redefinition::Pdh::addEnglishCounter`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L92)

(with the comment of the run above)

### field `redefinition::Pdh::collect`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L93)

(with the comment of the run above)

### field `redefinition::Pdh::getArray`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L94)

(with the comment of the run above)

### function `redefinition::Pdh::Load`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L97)

pdh.dll from the system folder and the four functions; false where one is missing.

## struct `redefinition::Engine`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L112)

One GPU engine's load, in percent.

### field `redefinition::Engine::total`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L115)

Its load summed over every process, and this process' part.

### field `redefinition::Engine::own`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L116)

(with the comment of the run above)

## struct `redefinition::Average`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L202)

The seconds behind one figure of the log line.

### field `redefinition::Average::sum`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L205)

The readings weighted by their seconds, and the seconds.

### field `redefinition::Average::seconds`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L206)

(with the comment of the run above)

### function `redefinition::Average::Add(float value ,double duration)`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L209)

A reading weighted by the seconds it covers; unknown readings (below 0) are left out.

### function `redefinition::Average::Text`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L218)

The average as "42 %", or n/a without a second of it.

### function `redefinition::ToTicks(const FILETIME & time)`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L25)

A FILETIME as one 64-bit count of 100 ns units.

### function `redefinition::CpuTime(HANDLE thread ,uint64_t & ticks)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L34)

The CPU time a thread has used, kernel and user, in 100 ns units.
Windows charges it by clock tick, so one second is a few percent coarse. A thread that
runs in bursts locked to the tick can be off by more. The ten-second log line is the
figure to go by.

### function `redefinition::AdapterOf(const std wstring & engine)`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L121)

"luid\_&lt;adapter&gt;\_phys\_&lt;n&gt;\_eng\_&lt;n&gt;\_engtype\_3D": the adapter is the part
before "\_phys".

### function `redefinition::ReadGpu(const Pdh & pdh ,PDH_HCOUNTER counter ,const std wstring & ownPrefix ,float & busiest ,float & own)`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L134)

One instance per process and engine, named
"pid\_&lt;pid&gt;\_luid\_&lt;adapter&gt;\_phys\_&lt;n&gt;\_eng\_&lt;n&gt;\_engtype\_3D". Summed over
processes per engine -- the name from "luid\_" on -- each engine's
load. The figure is the busiest engine of the adapter this process
uses most -- on a machine with two GPUs not another adapter's -- and
this process's share of that engine. Engines are not added together:
two at half load are not one at full.

### function `redefinition::LoadMonitor::Get`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L230)

The one instance, for the process.

### function `redefinition::LoadMonitor::SetAllowed(bool value)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L236)

(documented at its other declaration)

### function `redefinition::LoadMonitor::SwapHandleLocked(HANDLE & handle ,DWORD id ,bool & failureLogged ,const char * what)`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L244)

On failure the old handle goes as well, and the failure is logged once.
The caller holds mutex, the lock the sampler reads the thread times
under, so the handle it closes is not in use.

### function `redefinition::LoadMonitor::RegisterMainThread`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L269)

(documented at its other declaration)

### function `redefinition::LoadMonitor::NoteRenderThread(int seconds)`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L295)

(documented at its other declaration)

### function `redefinition::LoadMonitor::Latest(LoadSample & sample)`

[line 340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L340)

(documented at its other declaration)

### function `redefinition::LoadMonitor::EnsureStarted`

[line 349](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L349)

The sampling thread, started once.

### function `redefinition::LoadMonitor::ThreadProc(LPVOID self)`

[line 371](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L371)

The sampling thread's entry, which lets nothing escape into the game.

### function `redefinition::LoadMonitor::Run`

[line 385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L385)

Once a second the two threads' CPU time and the GPU engines' counters; the log line every reportSeconds.

### function `redefinition::Gigabytes(unsigned long long bytes)`

[line 524](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L524)

Bytes as gibibytes with one decimal, for the memory line.

### function `redefinition::VideoAdapter`

[line 535](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L535)

The adapter this process renders on. It is the one KSP's swapchain was made on, the first
adapter before that. It is made and released within the call. A static one would be
released at process exit, when DXGI may already be gone, which ends the process in its
own teardown. A factory every ten seconds costs nothing next to that.

### function `redefinition::LoadMonitor::ReportJobLimitOnce`

[line 553](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L553)

Steam and Windows both put a game into a job object at times, and a job can
cap how much its processes may commit. Said once: it does not change.

### function `redefinition::LoadMonitor::ReportMemory`

[line 586](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Latency/LoadMonitor.cpp#L586)

(documented at its other declaration)

