# src/Window/SettingsWindow/SettingsWindow.Layout.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Layout.cs)

## class `ReDefinition.Window.SettingsWindow`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Layout.cs#L18)

KSP's keyboard layout, above the Keys tab's bindings as in KSP's input
screen, and as that screen offers it (SettingsLayoutConfig,
SettingsKeyboardLayoutOs, SettingsKeyboardLayoutInput, decompiled).
It offers the system's layout as a line, the layout chosen among
GameSettings.KeyboardLayouts, and binding the keys to that layout's preset.
KSP's Apply keeps the chosen layout (CURRENT\_LAYOUT\_SETTINGS) and loads it
(LoadLayoutKeyBindings); rebinding sets every key to the preset's. Here both
wait for Apply like every other row.

### field `ReDefinition.Window.SettingsWindow.layoutPending`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Layout.cs#L22)

The layout chosen in the window, and whether the keys are to be bound
to its preset; null and false while nothing waits.

### field `ReDefinition.Window.SettingsWindow.rebindPending`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Layout.cs#L23)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.LayoutNames`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Layout.cs#L26)

The layouts KSP has presets for (GameSettings.KeyboardLayouts); none where it has none.

### method `ReDefinition.Window.SettingsWindow.LayoutNow`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Layout.cs#L41)

The layout KSP holds: the one chosen, else the one it detects.

### method `ReDefinition.Window.SettingsWindow.LayoutShown`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Layout.cs#L58)

The layout the row shows: the one chosen in the window, else KSP's.

### method `ReDefinition.Window.SettingsWindow.LayoutTitle(string)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Layout.cs#L64)

What KSP calls a layout: its KEYBOARD\_LAYOUT node's name.

### method `ReDefinition.Window.SettingsWindow.LayoutRows`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Layout.cs#L84)

The Keys tab's layout rows: the system's keyboard, the layout to choose, and the rebind button.

### method `ReDefinition.Window.SettingsWindow.StepLayout(int)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Layout.cs#L126)

Shows the next or the previous layout; KSP's own one shown again waits for nothing.

### method `ReDefinition.Window.SettingsWindow.ConfirmRebind`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Layout.cs#L138)

KSP asks before it rebinds (#autoLOC\_6001211).

### method `ReDefinition.Window.SettingsWindow.ApplyLayout`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Layout.cs#L158)

Before KSP's keys from the Keys tab: a rebind sets them all to the
preset, and a key changed by hand in the same Apply comes after it. True
where the layout was set, for KSP's save at the end of Apply.

### field `ReDefinition.Window.SettingsWindow.detectedLayout`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Layout.cs#L172)

The layout KSP detected, asked for once per window build and again after Cancel or Reset.

### method `ReDefinition.Window.SettingsWindow.ClearLayoutPending`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Layout.cs#L175)

Forgets what the layout rows wait for, and the detected layout.

