# src/Window/ModWindowsAddon.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs)

## class `ReDefinition.Window.ModWindowsAddon`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L13)

The windows around the bundled settings: close buttons on the mods' own
windows (ModWindowClose), the toolbar buttons taken over (ToolbarTakeover),
and the open settings window following a change made in another window.
The toolbar is looked at once a scene's GUI is ready, once the launcher is,
and on a tick for buttons a mod adds later.

### constant `ReDefinition.Window.ModWindowsAddon.TickInterval`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L17)

Seconds between two looks at the toolbar for buttons a mod added later.

### constant `ReDefinition.Window.ModWindowsAddon.SyncInterval`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L19)

How often the open settings window looks for changes made in another.

### field `ReDefinition.Window.ModWindowsAddon.nextSync`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Window.ModWindowsAddon.nextTick`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L21)

(with the comment of the run above)

### method `ReDefinition.Window.ModWindowsAddon.Awake`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L24)

Kept across scenes: the close buttons' hooks installed, and the scene and launcher events followed.

### method `ReDefinition.Window.ModWindowsAddon.OnDestroy`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L42)

Stops following the scene and launcher events.

### method `ReDefinition.Window.ModWindowsAddon.OnLevelLoaded(GameScenes)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L50)

A new scene: the mods' windows of the last one are forgotten.

### method `ReDefinition.Window.ModWindowsAddon.OnLevelReady(GameScenes)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L56)

A scene's GUI is ready: the settings window's waiting changes of the last scene drop, and the toolbar is looked at.

### method `ReDefinition.Window.ModWindowsAddon.OnLauncherReady`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L64)

The launcher is ready: the toolbar is looked at.

### method `ReDefinition.Window.ModWindowsAddon.KeepOurButtonFirst`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L73)

A mod that adds its button after this scene's launcher was ready puts
itself behind ours, but one that rebuilds the row can move ours along,
so the front is asked for again whenever the toolbar is looked at.

### method `ReDefinition.Window.ModWindowsAddon.Update`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L81)

Four times a second the open settings window follows changes made elsewhere; the openings are reported; and the
toolbar is looked at on its tick.

