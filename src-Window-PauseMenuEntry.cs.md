# src/Window/PauseMenuEntry.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs)

### class `ReDefinition.Window.PauseMenuEntry`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L25)

A ReDefinition button in the menu Escape opens, next to KSP's own.

KSP has two of these menus, and both are patched: PauseMenu in flight and
KSCPauseMenu in the space centre (the two classes that build a dialog named
GamePaused; the editors and the tracking station have none). Each is a
PopupDialog whose contents come from its own draw(), answering a
DialogGUIBase[]. A Harmony postfix appends one button to that array, the way
the settings section appends its rows to the graphics part
(KspSettingsSection). Built from KSP's own dialog elements, so a UI theme
covers it.

The toolbar is hidden while such a menu stands, so without this the window
can only be reached by a hotkey the player has bound.

Harmony is a requirement (src/KspAssemblyInfo.cs).

### constant `ReDefinition.Window.PauseMenuEntry.HarmonyId`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L29)

The Harmony id of the postfix on both menus' draw.

### constant `ReDefinition.Window.PauseMenuEntry.ButtonWidth`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L32)

KSP's own pause menu buttons are this wide and high (PauseMenu.draw).

### constant `ReDefinition.Window.PauseMenuEntry.ButtonHeight`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Window.PauseMenuEntry.SettingsLabels`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L37)

The labels of KSP's own Settings button: in the space centre's menu
(KSCPauseMenu.draw) and in flight's (PauseMenu.draw).

### method `ReDefinition.Window.PauseMenuEntry.Awake`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L40)

Installs the postfix once at startup, then goes; a failure is logged and leaves the menus as KSP builds them.

### method `ReDefinition.Window.PauseMenuEntry.Patch`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L56)

Installs the postfix on PauseMenu's and KSCPauseMenu's draw, both or neither.

### method `ReDefinition.Window.PauseMenuEntry.Draw(Type)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L71)

The menu class's draw method; an exception where it is missing.

### method `ReDefinition.Window.PauseMenuEntry.DrawPostfix(DialogGUIBase[])`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L82)

Inside KSP's own dialog code: an exception escaping here would take the
pause menu with it, and with it the way out of a flight.

### method `ReDefinition.Window.PauseMenuEntry.Entry(DialogGUIBase)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L127)

The entry goes directly under KSP's own Settings. In the space centre's
menu that button is an entry of the menu's array, one column
(KSCPauseMenu.draw); in flight's it is in the right of two columns,
a vertical layout inside one entry (PauseMenu.draw), and the entry goes
into that column. The buttons after Settings move down one place.
Without a Settings button the entry goes below the menu's buttons,
above the line with the game's version: both menus end with a space
and that line.

### method `ReDefinition.Window.PauseMenuEntry.Replacing`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L142)

With \*Replace original settings\* on: KSP's own Settings button opens
ReDefinition's window, its callback swapped, and no entry is added.

### method `ReDefinition.Window.PauseMenuEntry.TakeOverSettings(DialogGUIBase[],string[])`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L149)

Makes KSP's own Settings button, wherever it stands, open ReDefinition's window instead.

### method `ReDefinition.Window.PauseMenuEntry.IsSettings(DialogGUIBase,string[])`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L169)

Whether the entry is KSP's Settings button, by its label in the game's language.

### method `ReDefinition.Window.PauseMenuEntry.Holding(DialogGUIBase,string[],DialogGUIBase,int)`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L176)

The layout among the entry's descendants that holds Settings, and where.

### method `ReDefinition.Window.PauseMenuEntry.Inserted(DialogGUIBase[],int,DialogGUIBase)`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L196)

The entries with one inserted at that index.

### method `ReDefinition.Window.PauseMenuEntry.BeforeLastSpace(DialogGUIBase[])`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L206)

The index of the menu's last space, before the version line; the end where it has none.

### method `ReDefinition.Window.PauseMenuEntry.Open`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L215)

The window over the pause menu: the menu stays, so Escape still ends
where it did. Closing the window leaves the game exactly as it was.

