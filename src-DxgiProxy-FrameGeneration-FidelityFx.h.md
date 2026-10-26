# src/DxgiProxy/FrameGeneration/FidelityFx.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FidelityFx.h)

## class `redefinition::FidelityFx`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FidelityFx.h#L24)

The FidelityFX runtime, loaded at run time rather than linked.

The whole API is five exports -- CreateContext, DestroyContext, Configure,
Query, Dispatch -- reached through a function table, so nothing has to be
linked and a missing DLL is a logged line rather than a process that will
not start. The headers are MIT and vendored under extern/; the DLL is
AMD's redistributable, which the player package puts next to KSP\_x64.exe.

Loaded on first use, not from DllMain: Microsoft forbids LoadLibrary under
the loader lock ("Dynamic-Link Library Best Practices"). From next to the
executable only -- a bare name would be searched for in the working
directory and PATH too.

### function `redefinition::FidelityFx::Get`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FidelityFx.h#L28)

The one instance, made on first use.

### function `redefinition::FidelityFx::Ready`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FidelityFx.h#L33)

Loads the runtime the first time it is asked, on any thread. Never
throws and never fails hard: if the DLL is absent the proxy carries on
presenting without frame generation.

### function `redefinition::FidelityFx::Api`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FidelityFx.h#L35)

Only after Ready() has answered true, or from a context made through it.

### function `redefinition::FidelityFx::FidelityFx`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FidelityFx.h#L39)

Only Get makes it.

### function `redefinition::FidelityFx::Load`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FidelityFx.h#L41)

Loads amd\_fidelityfx\_framegeneration\_dx12.dll from beside the executable and fills the table; logs why not.

### field `redefinition::FidelityFx::module`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FidelityFx.h#L44)

The DLL once loaded, its function table, whether every export was found, and the once-flag of Load.

### field `redefinition::FidelityFx::api`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FidelityFx.h#L45)

(with the comment of the run above)

### field `redefinition::FidelityFx::ready`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FidelityFx.h#L46)

(with the comment of the run above)

### field `redefinition::FidelityFx::loadOnce`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FidelityFx.h#L47)

(with the comment of the run above)

### function `redefinition::FfxDebugMessage(uint32_t type ,const wchar_t * message)`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FidelityFx.h#L53)

AMD's debug checker's messages (Config::vendorDiagnostics) into the log: an
ffxApiMessage for frame generation's and the upscaler's contexts. Each text
goes in a few times at most, and all of them together a few hundred.

