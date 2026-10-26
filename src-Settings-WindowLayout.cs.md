# src/Settings/WindowLayout.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/WindowLayout.cs)

### class `ReDefinition.Settings.WindowLayout`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/WindowLayout.cs#L26)

Where the bundled settings show in the settings window: tabs by what a setting
does, each listing the rows of every mod, as the registrations
place them (docs/modders/registering-a-mod.md): a setting's or a dialog's `row`
and `order`, `rowUnless`, and a mod's `tab` for its Advanced button.

Shown of the graphics mods is what players set in a game's graphics menu:
one row per feature -- its quality, or whether it is on -- for the features
one sees and that cost frame time: shadows, reflections, clouds, the sea, the
ground's detail and scatter, re-entry, engine plumes, flares, distant
vessels; and the few switches players ask for beyond graphics -- waves moving
vessels, the clouds' sounds, names on flares, solid scatter. Not shown: a
feature's finer switches and technical parameters, tessellation among them;
the look a visual pack decides; switches for troubleshooting and
compatibility; the rest of a mod's interface. Those stay in the mod's own
window, through Advanced. A setting not shown stays bundled: a profile still
sets it for the frame time it costs, and a value from before ReDefinition can
still be put back (docs/reference/how-each-mod-keeps-its-settings.md).

Of KSP, every control of its own settings screen is shown, so that the
window can stand in for that screen: its graphics in the graphics tabs, and
its audio, gameplay, system and input settings in tabs of their own.

### struct `ReDefinition.Settings.WindowLayout.Row`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/WindowLayout.cs#L29)

A row with what sorts it: the registration's order, then its place among every mod's settings.

### field `ReDefinition.Settings.WindowLayout.Row.Setting`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/WindowLayout.cs#L32)

The setting or dialog, its order (int.MaxValue for none), and its place.

### field `ReDefinition.Settings.WindowLayout.Row.Order`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/WindowLayout.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Settings.WindowLayout.Row.Position`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/WindowLayout.cs#L34)

(with the comment of the run above)

### method `ReDefinition.Settings.WindowLayout.In(SettingCategory)`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/WindowLayout.cs#L38)

The rows of a tab, of the mods installed now.

### method `ReDefinition.Settings.WindowLayout.In(SettingCategory,IList<IBundledMod>)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/WindowLayout.cs#L47)

The rows of a tab among the installed mods given: by their order -- one
without an order after the numbered ones -- then by mod, as ModRegistry
orders them, and as each registration lists its settings. The check
outside the game asks the same of the mods it builds.

### method `ReDefinition.Settings.WindowLayout.AdvancedIn(SettingCategory)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/WindowLayout.cs#L85)

The mods whose Advanced button is in a tab: where their own window's
subject is.

### method `ReDefinition.Settings.WindowLayout.Contains(IList<IBundledMod>,string)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/WindowLayout.cs#L97)

Whether the mod of that id is among the installed ones.

### method `ReDefinition.Settings.WindowLayout.Of(IBundledMod,string)`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/WindowLayout.cs#L105)

The mod's setting of that name; null where it has none.

