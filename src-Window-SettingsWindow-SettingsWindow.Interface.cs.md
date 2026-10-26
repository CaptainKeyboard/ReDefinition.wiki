# src/Window/SettingsWindow/SettingsWindow.Interface.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs)

## class `ReDefinition.Window.SettingsWindow`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L13)

The Mods / Toolbar tab: Replace original settings, the bundling switch,
the toolbar buttons, Restore, and what the window cannot show.

### method `ReDefinition.Window.SettingsWindow.ButtonStates`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L18)

The mods whose toolbar button ReDefinition can hide, with what it does
with it now. A mod without a button of its own, or without a window or a
dialog to open in its place, has nothing to choose here.

### method `ReDefinition.Window.SettingsWindow.ButtonMods`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L26)

The installed mods whose toolbar button ReDefinition can hide.

### method `ReDefinition.Window.SettingsWindow.ReplaceRow`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L37)

Whether KSP's own Settings buttons -- in the main menu and the pause
menus -- open this window instead of KSP's screens. One of
ReDefinition's own settings, applied with the others.

### method `ReDefinition.Window.SettingsWindow.AddOwnInterfaceRows(List<DialogGUIBase>)`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L59)

ReDefinition's own rows under Mods / Toolbar, under their headings: the
scaling (OurModules.Scaling).

### method `ReDefinition.Window.SettingsWindow.InterfaceRows`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L77)

The tab's rows of the bundling: the switch with the mods it bundles, the toolbar block, Restore, and what is not
shown here.

### field `ReDefinition.Window.SettingsWindow.buttonsOpen`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L117)

Whether the per-mod switches are folded out. Kept for the run, as the
Keys tab keeps its sections.

### method `ReDefinition.Window.SettingsWindow.ButtonRows`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L123)

The toolbar block: one switch for every button ReDefinition can hide, and
a header that folds the mods out one by one, as the Keys tab's sections
do. Empty where no installed mod has such a button. The choices wait for
Apply, as everything else in this window does.

### property `ReDefinition.Window.SettingsWindow.TimeWarpHidden`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L188)

Whether Better Time Warp's toolbar button is to be hidden, over the copy the window edits.

### method `ReDefinition.Window.SettingsWindow.AllButtonsHidden(List<IBundledMod>)`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L195)

Whether every one of those mods' buttons is to be hidden; false for none.

### method `ReDefinition.Window.SettingsWindow.NotShownRows`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L207)

What an installed mod has that this window cannot show: a mod this build of
which is not bundled at all, rows its registration places that the build
lacks, and settings the build saves that no registration names. Nothing
where a mod's version has changed without any of that. Each stays in the
mod's own window, which a button here opens where ReDefinition can.

### method `ReDefinition.Window.SettingsWindow.AnyNotShown`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L237)

Whether any loaded mod has something this window cannot show: the Mods / Toolbar tab's name marks it.

### method `ReDefinition.Window.SettingsWindow.NotShownText(RegisteredMod)`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L248)

What the window cannot show of the mod, in words; null where it shows everything.

### method `ReDefinition.Window.SettingsWindow.Joined(IList<string>)`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L267)

The names in single quotes, separated by commas.

### method `ReDefinition.Window.SettingsWindow.ConfirmRestore`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L275)

Asks before Restore, over the window.

### method `ReDefinition.Window.SettingsWindow.Restore`

[line 285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Interface.cs#L285)

Puts every mod's settings back to what they were before ReDefinition, the profile cleared, and reads the rows
again; refused while a change in the window waits.

