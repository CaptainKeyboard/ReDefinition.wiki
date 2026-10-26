# src/Window/LoadingScreenWindows.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/LoadingScreenWindows.cs)

### class `ReDefinition.Window.LoadingScreenWindows`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/LoadingScreenWindows.cs#L15)

Keeps the Toolbar's buttons and MechJeb's menu off KSP's black screen between
scenes. KSP shows it with a camera of its own and hides only its uGUI
(LoadingBufferMask.Show: camera.enabled, UIMasterController.HideUI;
decompiled); the two draw with OnGUI and stayed on the black. Their OnGUI is
skipped while that camera is on (ToolbarManager.OnGUI, MechJebCore.OnGUI,
decompiled from the installed DLLs), and nothing else: other mods, and what
a mod wants to show on the loading screen, draw as they do.

### constant `ReDefinition.Window.LoadingScreenWindows.Instance`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/LoadingScreenWindows.cs#L19)

Every instance method, public or not: what the two OnGUI lookups ask for.

### field `ReDefinition.Window.LoadingScreenWindows.mask`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/LoadingScreenWindows.cs#L22)

KSP's loading screen, once found, and the frame it was last looked for in.

### field `ReDefinition.Window.LoadingScreenWindows.lookedAt`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/LoadingScreenWindows.cs#L23)

(with the comment of the run above)

### method `ReDefinition.Window.LoadingScreenWindows.Awake`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/LoadingScreenWindows.cs#L26)

Kept across scenes; installs the prefix on each of the two mods that is installed.

### method `ReDefinition.Window.LoadingScreenWindows.Skip(string,string)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/LoadingScreenWindows.cs#L34)

Installs the prefix on the type's OnGUI where the mod is installed; a failure is a warning.

### method `ReDefinition.Window.LoadingScreenWindows.DrawUnlessLoading`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/LoadingScreenWindows.cs#L49)

Harmony prefix: false skips the mod's OnGUI.

