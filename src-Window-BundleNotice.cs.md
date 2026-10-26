# src/Window/BundleNotice.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/BundleNotice.cs)

## class `ReDefinition.Window.BundleNotice`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/BundleNotice.cs#L21)

The main menu's word about ReDefinition. The first time: ReDefinition does
nothing until a graphics profile is chosen, so the question is whether it
takes control now or later. Taking control applies High, which bundles the
graphics mods here and switches the upscaler on.
It makes KSP's Settings buttons open ReDefinition's window.
It sets KSP's UI scale to the screen where it is still KSP's 100 %.
It loads the main menu again, which then leads to the window.
Later leaves every mod as it is. A mod installed after that follows the
answer given: bundled, it is named in a short note; kept apart, nothing is
said. The bundling can be changed under "Mods and toolbar" in the window.

### method `ReDefinition.Window.BundleNotice.Start`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/BundleNotice.cs#L25)

Two seconds after the main menu opens: the question to the player, or the note for mods installed since.

### field `ReDefinition.Window.BundleNotice.perModOpen`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/BundleNotice.cs#L100)

Whether the per-mod switches are folded out, for as long as the dialog
stands.

### method `ReDefinition.Window.BundleNotice.ToolbarRows`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/BundleNotice.cs#L106)

The toolbar choice in the main menu's panels: one switch for every
button, and a header that folds the mods out, as the settings window
has it. These panels have no Apply, so a switch here is the choice
itself, kept in bundled.cfg and acted on at once.

### method `ReDefinition.Window.BundleNotice.AllHidden(List<IBundledMod>)`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/BundleNotice.cs#L146)

Whether every one of those mods' buttons is to be hidden; false for none.

### method `ReDefinition.Window.BundleNotice.Buttons(int)`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/BundleNotice.cs#L155)

One button or several: the sentence around the list follows the
list.

### method `ReDefinition.Window.BundleNotice.Choose(List<IBundledMod>,string)`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/BundleNotice.cs#L163)

A profile bundles the mods here and makes ReDefinition active; later --
or a profile that is not there -- leaves every mod its own button and
window until a profile is chosen in the window.

### method `ReDefinition.Window.BundleNotice.RecommendedKspSettings`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/BundleNotice.cs#L210)

KSP's settings ReDefinition recommends, as its registration's defaults
hold them (Mods/KSP.cfg) and Reset sets them.
They are advanced tweakables (more options in the parts' menus, such as autostrut),
the extended burn indicator (when to start a manoeuvre burn, on the navball),
the closest approach always shown, and six encounters ahead on the map.
Saved as KSP's own screen saves them (GameSettings.SaveSettings).
The two the registration bundles go through the store, which keeps what KSP had
for Restore; the others are set straight, as their rows are.

### method `ReDefinition.Window.BundleNotice.SetBundled(string,string,System.Action)`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/BundleNotice.cs#L225)

Through the store where KSP's registration bundles the setting; straight
into GameSettings where it does not.

### method `ReDefinition.Window.BundleNotice.UiScaleForTheScreen`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/BundleNotice.cs#L234)

KSP's UI scale to its default for this screen (KspBehaviour.Default), where
it still holds KSP's own 100 %: a scale the player chose stays.

