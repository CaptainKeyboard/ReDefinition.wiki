# src/Window/ModWindowsAddon.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs)

### class `ReDefinition.Window.ModWindowsAddon`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L12)

The windows around the bundled settings: close buttons on the mods' own
windows (ModWindowClose), the toolbar buttons taken over (ToolbarTakeover),
and the open settings window following a change made in another window.
The toolbar is looked at once a scene's GUI is ready, once the launcher is,
and on a tick for buttons a mod adds later.

### constant `ReDefinition.Window.ModWindowsAddon.TickInterval`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L16)

Seconds between two looks at the toolbar for buttons a mod added later.

### constant `ReDefinition.Window.ModWindowsAddon.SyncInterval`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L18)

How often the open settings window looks for changes made in another.

### field `ReDefinition.Window.ModWindowsAddon.nextSync`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Window.ModWindowsAddon.nextTick`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L20)

(with the comment of the run above)

### method `ReDefinition.Window.ModWindowsAddon.Awake`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L23)

Kept across scenes: the close buttons' hooks installed, and the scene and launcher events followed.

### method `ReDefinition.Window.ModWindowsAddon.OnDestroy`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L41)

Stops following the scene and launcher events.

### method `ReDefinition.Window.ModWindowsAddon.OnLevelLoaded(GameScenes)`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L49)

A new scene: the mods' windows of the last one are forgotten.

### method `ReDefinition.Window.ModWindowsAddon.OnLevelReady(GameScenes)`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L55)

A scene's GUI is ready: the settings window's waiting changes of the last scene drop, and the toolbar is looked at.

### method `ReDefinition.Window.ModWindowsAddon.OnLauncherReady`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L63)

The launcher is ready: the toolbar is looked at.

### method `ReDefinition.Window.ModWindowsAddon.KeepOurButtonFirst`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L72)

A mod that adds its button after this scene's launcher was ready puts
itself behind ours, but one that rebuilds the row can move ours along,
so the front is asked for again whenever the toolbar is looked at.

### method `ReDefinition.Window.ModWindowsAddon.Update`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs#L80)

Four times a second the open settings window follows changes made elsewhere; the openings are reported; and the
toolbar is looked at on its tick.

