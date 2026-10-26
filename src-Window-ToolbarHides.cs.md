# src/Window/ToolbarHides.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarHides.cs)

### class `ReDefinition.Window.ToolbarHides`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarHides.cs#L13)

Toolbar buttons ReDefinition hides for good, whatever the bundling, where its
settings window holds what the button did (ToolbarTakeover.KeepOwn).

Persistent Rotation's button only shows and hides its window
(Interface.OnClick toggles disabled; its source read at 1.9.2.1), which the
row "Persistent Rotation window" does here (Mods/PersistentRotation.cfg).

### constant `ReDefinition.Window.ToolbarHides.PersistentRotation`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarHides.cs#L17)

Its ToolbarControl namespace (Interface.MODID).

### constant `ReDefinition.Window.ToolbarHides.WindowRow`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarHides.cs#L19)

The row in its registration that shows and hides the window.

### method `ReDefinition.Window.ToolbarHides.Awake`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarHides.cs#L22)

Hides Persistent Rotation's button while the row that takes its place is registered, where the mod is installed.

