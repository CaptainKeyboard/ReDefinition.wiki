# src/Settings/KspReset.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KspReset.cs)

### class `ReDefinition.Settings.KspReset`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KspReset.cs#L18)

KSP's own reset, as its settings screen's Reset does it
(GameSettings.ResetSettings, decompiled): every GameSettings field to its
default (SetDefaultValues), the key bindings of the keyboard layout KSP
detects, its terrain detail presets anew, then applied. Run by the settings
window's \*Reset to defaults\* before any of its rows is set, so that what
KSP's reset covers and no row shows -- the keyboard layout's bindings, the
terrain presets -- is reset as well; the window saves KSP's settings once
its rows are set.

One difference: the screen resolution and full screen stay as they are.
KSP's defaults are 1280 x 720 in a window, which would resize the game on
every reset; they belong to the monitor, not to the game's defaults.

### method `ReDefinition.Settings.KspReset.Run`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/KspReset.cs#L22)

KSP's own reset -- its defaults, the keyboard layout's bindings, the terrain presets -- with the
resolution and full screen kept, then applied as KSP's own screen applies it.

