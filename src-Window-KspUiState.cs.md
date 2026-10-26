# src/Window/KspUiState.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspUiState.cs)

### class `ReDefinition.Window.KspUiState`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspUiState.cs#L20)

Whether KSP's interface shows, as the mods read it.

KSP keeps it in UIMasterController.isUIShowing: false when the game starts, and
set only by GameEvents.onShowUI and onHideUI (decompiled), which F2 and pausing
fire. A mod that fires onHideUI and shows the interface again without onShowUI
leaves it false while the interface is on screen -- QuickIVA, which starts a
flight in IVA. Mods that draw only while it shows then open no window: TUFX asks
UIMasterController.IsUIShowing, Firefly keeps its own flag from the two events
(both decompiled), and ReDefinition's Advanced buttons open nothing.

Where KSP's main canvas is on and the flag says hidden, onShowUI is fired. It
changes nothing on screen and brings the flag and every listener back in step.
With the interface hidden by F2 the canvases are off, and it stays hidden.

### field `ReDefinition.Window.KspUiState.logged`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspUiState.cs#L23)

Whether the resync was logged: once per run.

### method `ReDefinition.Window.KspUiState.ResyncShown`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspUiState.cs#L26)

Fires onShowUI where KSP's main canvas is on but the flag says hidden.

