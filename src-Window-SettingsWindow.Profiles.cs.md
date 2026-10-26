# src/Window/SettingsWindow.Profiles.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs)

### class `ReDefinition.Window.SettingsWindow`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L12)

The Graphics tab: the profiles Low to Max, their status line, and Reset,
which fills every row with its default and chooses High over it.

### field `ReDefinition.Window.SettingsWindow.status`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L16)

The Profiles tab's status line, worked out again only when something
it depends on has changed: DialogGUILabel asks for it every frame.

### field `ReDefinition.Window.SettingsWindow.statusVersion`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.statusProfile`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.statusApplied`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.statusBundled`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.statusEnabled`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.statusUpscalerPending`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L22)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.statusModules`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L26)

The values of ReDefinition's modules' quality settings the status line was worked
out with: a profile's differences count each of them, and no other module
setting.

### method `ReDefinition.Window.SettingsWindow.LoadProfiles`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L32)

The profiles as the GameDatabase holds them -- a visual pack's patches
included -- with what choosing each fills in for the mods installed
now. What one names that cannot be set here reaches the log once per
run (ProfileApplier.Report).

### method `ReDefinition.Window.SettingsWindow.ProfileRows`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L64)

Low to Max. Choosing one fills the rows of every tab with its values --
with the bundling off, ReDefinition's own and those set straight into
their mods; nothing is set until Apply or Accept, as with any other row.

### method `ReDefinition.Window.SettingsWindow.ResetButton`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L96)

Everything back to its mod's default -- whether a profile or the player
changed it, and whether the window shows it -- once the question it asks
has been answered.

### method `ReDefinition.Window.SettingsWindow.ConfirmReset`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L105)

Asks before the reset, saying what it resets: KSP's settings, every bundled mod's, ReDefinition's own, then High.

### method `ReDefinition.Window.SettingsWindow.KspOwnDefaults`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L160)

The titles of KSP's settings the reset sets to something other than what
KSP ships: those whose default ReDefinition's registration recommends
(Mods/KSP.cfg; the UI scale by the screen's height) and those an
installed mod requires otherwise. Only the settings that are a field of
GameSettings of the same name: SetDefaultValues sets those, and the others
-- Track IR's switches, what a behaviour works out -- would read as they
are now rather than as KSP ships them.

### method `ReDefinition.Window.SettingsWindow.ChooseDefaults`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L193)

Fills every setting with its mod's default (SettingsEdit.ChooseDefaults),
and ReDefinition's own settings with theirs, then chooses High over
them, so that choosing High afterwards changes nothing. With no defaults
for the other mods -- none installed, or the game still loading -- the
rows stay as they are and High is chosen all the same.

### constant `ReDefinition.Window.SettingsWindow.DefaultProfile`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L225)

The profile the reset chooses over the defaults: the one that is the
defaults (ReDefinition-Profiles.cfg).

### method `ReDefinition.Window.SettingsWindow.ChooseProfile(GraphicsProfile)`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L228)

Fills the rows with the profile's values, ReDefinition's own included; only filled in, Accept sets them.

### method `ReDefinition.Window.SettingsWindow.ProfileStatus`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L254)

What the rows hold now against the profile they were filled from, and
whether any of it still waits for Apply (SettingsEdit.Status).

### method `ReDefinition.Window.SettingsWindow.SameModules(OwnSettings)`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L283)

Whether every setting of ReDefinition's modules a profile sets still holds the value the
status line was worked out with; the values now are kept for the next
frame.

### method `ReDefinition.Window.SettingsWindow.PendingValue(BundledSetting)`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Profiles.cs#L315)

The row's value as the window holds it now; null where it holds none.

