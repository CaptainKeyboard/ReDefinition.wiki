# src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs)

## class `ReDefinition.ReDefinitionAddon`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs#L16)

The diagnostics window's options as data (DebugOption): what each is, where it is
shown, how it is read and set, where it does not apply and whether it is saved.
The setters are the ones the settings views use, so a click here does what it
always did, log line included.

### field `ReDefinition.ReDefinitionAddon.debugOptions`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs#L19)

Every option of the window, made on its first draw, and the options pinned to its foot.

### field `ReDefinition.ReDefinitionAddon.pins`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs#L20)

(with the comment of the run above)

### field `ReDefinition.ReDefinitionAddon.optionReasons`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs#L23)

Why a row is greyed out, as the last layout pass found it: the rows must stay the
ones that pass counted, whatever a click changes meanwhile.

### field `ReDefinition.ReDefinitionAddon.changedCount`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs#L24)

(with the comment of the run above)

### constant `ReDefinition.ReDefinitionAddon.NeedsProfileText`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs#L27)

Why a row is greyed out: no graphics profile chosen, or a technique that takes no masks running.

### constant `ReDefinition.ReDefinitionAddon.NeedsMasksText`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs#L28)

(with the comment of the run above)

### method `ReDefinition.ReDefinitionAddon.EnsureOptions`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs#L31)

Makes the options on the window's first draw, with the pins, the page and the place it had last session.

### method `ReDefinition.ReDefinitionAddon.RefreshOptionStates`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs#L44)

At the start of each layout pass.

### property `ReDefinition.ReDefinitionAddon.RunningBackend`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs#L56)

The technique the rig runs, the chosen one where no rig runs.

### property `ReDefinition.ReDefinitionAddon.TakesMasks`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs#L63)

FSR 3 and AMD's upscaler take the masks (UpscalerRig.Native, the AMD packet); DLSS and
XeSS none.

### method `ReDefinition.ReDefinitionAddon.Switch(string,DebugCategory,string,string,DebugPersistence,bool,Func<bool>,Action<bool>)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs#L73)

An on/off option.

### method `ReDefinition.ReDefinitionAddon.Choice(string,DebugCategory,string,string,DebugPersistence,string[],int,Func<int>,Action<int>)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs#L86)

An option of several values, the index of the chosen one its value.

### method `ReDefinition.ReDefinitionAddon.Button(string,DebugCategory,string,string,string,Action)`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs#L101)

A button that runs an action; nothing to save.

### method `ReDefinition.ReDefinitionAddon.BuildDebugOptions`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs#L113)

Every option of every page: the switches, choices and buttons, each with its setter, default, saving and the
reason it may be greyed out.

