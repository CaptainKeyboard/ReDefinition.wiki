# tools/cpu_samples.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/cpu_samples.py)

## module `tools/cpu_samples.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/cpu_samples.py#L1)

Reports where the game's main thread spends its time, from the CPU sampler's file
(src/DxgiProxy/Latency/CpuSampler.h, -redefinitionProbeCpuSample).

Each sample is the main thread's instruction pointer and the values on its stack that
point into a module's code. The addresses are named with dbghelp and the symbol
servers of Unity (UnityPlayer.dll, its PhysX) and Microsoft (Windows, D3D11), cached in
%LOCALAPPDATA%/ReDefinition/symbols. The report gives the time by module and by function
where the thread was (self). It also gives the time by function anywhere on its stack
(inclusive, an upper bound: a stale return address left on the stack counts as well).
Code of no module is Mono's compiled C# -- KSP's and the mods' scripts, which the perf
monitor times by method (-redefinitionPerfMonitorAll).

Usage: python tools/cpu\_samples.py &lt;KSP&gt;/ReDefinitionCaptures/&lt;time&gt;-run/cpu-samples.txt [report.txt]

## class `SYMBOL_INFOW`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/cpu_samples.py#L32)

dbghelp's SYMBOL\_INFOW, with room for a name of 512 characters, which SymFromAddrW fills.

### function `load_dbghelp`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/cpu_samples.py#L41)

dbghelp.dll, loaded from the cache's copy beside symsrv.dll; exits where either is not found.

### function `main`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/cpu_samples.py#L58)

Read the samples and modules, name the addresses with dbghelp, and write the report by module and function.

