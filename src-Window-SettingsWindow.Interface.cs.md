# src/Window/SettingsWindow.Interface.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs)

### class `ReDefinition.Window.SettingsWindow`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L11)

The Mods / Toolbar tab: Replace original settings, the bundling switch,
the toolbar buttons, Restore, and what the window cannot show.

### method `ReDefinition.Window.SettingsWindow.ButtonStates`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L16)

The mods whose toolbar button ReDefinition can hide, with what it does
with it now. A mod without a button of its own, or without a window or a
dialog to open in its place, has nothing to choose here.

### method `ReDefinition.Window.SettingsWindow.ButtonMods`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L24)

The installed mods whose toolbar button ReDefinition can hide.

### method `ReDefinition.Window.SettingsWindow.ReplaceRow`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L35)

Whether KSP's own Settings buttons -- in the main menu and the pause
menus -- open this window instead of KSP's screens. One of
ReDefinition's own settings, applied with the others.

### method `ReDefinition.Window.SettingsWindow.AddOwnInterfaceRows(List<DialogGUIBase>)`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L57)

ReDefinition's own rows under Mods / Toolbar, under their headings: the
scaling (OurModules.Scaling).

### method `ReDefinition.Window.SettingsWindow.InterfaceRows`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L75)

The tab's rows of the bundling: the switch with the mods it bundles, the toolbar block, Restore, and what is not
shown here.

### field `ReDefinition.Window.SettingsWindow.buttonsOpen`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L115)

Whether the per-mod switches are folded out. Kept for the run, as the
Keys tab keeps its sections.

### method `ReDefinition.Window.SettingsWindow.ButtonRows`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L121)

The toolbar block: one switch for every button ReDefinition can hide, and
a header that folds the mods out one by one, as the Keys tab's sections
do. Empty where no installed mod has such a button. The choices wait for
Apply, as everything else in this window does.

### property `ReDefinition.Window.SettingsWindow.TimeWarpHidden`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L186)

Whether Better Time Warp's toolbar button is to be hidden, over the copy the window edits.

### method `ReDefinition.Window.SettingsWindow.AllButtonsHidden(List<IBundledMod>)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L193)

Whether every one of those mods' buttons is to be hidden; false for none.

### method `ReDefinition.Window.SettingsWindow.NotShownRows`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L205)

What an installed mod has that this window cannot show: a mod this build of
which is not bundled at all, rows its registration places that the build
lacks, and settings the build saves that no registration names. Nothing
where a mod's version has changed without any of that. Each stays in the
mod's own window, which a button here opens where ReDefinition can.

### method `ReDefinition.Window.SettingsWindow.AnyNotShown`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L235)

Whether any loaded mod has something this window cannot show: the Mods / Toolbar tab's name marks it.

### method `ReDefinition.Window.SettingsWindow.NotShownText(RegisteredMod)`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L246)

What the window cannot show of the mod, in words; null where it shows everything.

### method `ReDefinition.Window.SettingsWindow.Joined(IList<string>)`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L265)

The names in single quotes, separated by commas.

### method `ReDefinition.Window.SettingsWindow.ConfirmRestore`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L273)

Asks before Restore, over the window.

### method `ReDefinition.Window.SettingsWindow.Restore`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Interface.cs#L283)

Puts every mod's settings back to what they were before ReDefinition, the profile cleared, and reads the rows
again; refused while a change in the window waits.

