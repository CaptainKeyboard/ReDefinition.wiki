# src/Window/PauseMenuEntry.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs)

## class `ReDefinition.Window.PauseMenuEntry`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L26)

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

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L30)

The Harmony id of the postfix on both menus' draw.

### constant `ReDefinition.Window.PauseMenuEntry.ButtonWidth`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L33)

KSP's own pause menu buttons are this wide and high (PauseMenu.draw).

### constant `ReDefinition.Window.PauseMenuEntry.ButtonHeight`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Window.PauseMenuEntry.SettingsLabels`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L38)

The labels of KSP's own Settings button: in the space centre's menu
(KSCPauseMenu.draw) and in flight's (PauseMenu.draw).

### method `ReDefinition.Window.PauseMenuEntry.Awake`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L41)

Installs the postfix once at startup, then goes; a failure is logged and leaves the menus as KSP builds them.

### method `ReDefinition.Window.PauseMenuEntry.Patch`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L57)

Installs the postfix on PauseMenu's and KSCPauseMenu's draw, both or neither.

### method `ReDefinition.Window.PauseMenuEntry.Draw(Type)`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L72)

The menu class's draw method; an exception where it is missing.

### method `ReDefinition.Window.PauseMenuEntry.DrawPostfix(DialogGUIBase[])`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L83)

Inside KSP's own dialog code: an exception escaping here would take the
pause menu with it, and with it the way out of a flight.

### method `ReDefinition.Window.PauseMenuEntry.Entry(DialogGUIBase)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L129)

The entry goes directly under KSP's own Settings.
In the space centre's menu that button is an entry of the menu's array, one column
(KSCPauseMenu.draw).
In flight's it is in the right of two columns,
a vertical layout inside one entry (PauseMenu.draw), and the entry goes
into that column. The buttons after Settings move down one place.
Without a Settings button the entry goes below the menu's buttons,
above the line with the game's version: both menus end with a space
and that line.

### method `ReDefinition.Window.PauseMenuEntry.Replacing`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L144)

With \*Replace original settings\* on: KSP's own Settings button opens
ReDefinition's window, its callback swapped, and no entry is added.

### method `ReDefinition.Window.PauseMenuEntry.TakeOverSettings(DialogGUIBase[],string[])`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L151)

Makes KSP's own Settings button, wherever it stands, open ReDefinition's window instead.

### method `ReDefinition.Window.PauseMenuEntry.IsSettings(DialogGUIBase,string[])`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L171)

Whether the entry is KSP's Settings button, by its label in the game's language.

### method `ReDefinition.Window.PauseMenuEntry.Holding(DialogGUIBase,string[],DialogGUIBase,int)`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L178)

The layout among the entry's descendants that holds Settings, and where.

### method `ReDefinition.Window.PauseMenuEntry.Inserted(DialogGUIBase[],int,DialogGUIBase)`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L198)

The entries with one inserted at that index.

### method `ReDefinition.Window.PauseMenuEntry.BeforeLastSpace(DialogGUIBase[])`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L208)

The index of the menu's last space, before the version line; the end where it has none.

### method `ReDefinition.Window.PauseMenuEntry.Open`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/PauseMenuEntry.cs#L217)

The window over the pause menu: the menu stays, so Escape still ends
where it did. Closing the window leaves the game exactly as it was.

