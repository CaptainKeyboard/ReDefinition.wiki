# src/Window/SettingsWindow/SettingsWindow.Apply.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs)

## class `ReDefinition.Window.SettingsWindow`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L12)

Apply and Accept as one ordered pipeline (Apply), Cancel, and what waits for
either: the window's rows against what the game and the mods hold.

### method `ReDefinition.Window.SettingsWindow.ApplyAndRestart`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L15)

Applies what waits, saves ReDefinition's settings and restarts KSP, the game saved first where one is loaded.

### method `ReDefinition.Window.SettingsWindow.Discard`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L25)

Cancel: every row back to what the game and the mods hold now, nothing
set, and the window stays open.

### field `ReDefinition.Window.SettingsWindow.unappliedFrame`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L48)

Whether anything in the window still waits for Accept -- asked by the
buttons in every frame, so worked out once a frame.

### field `ReDefinition.Window.SettingsWindow.unapplied`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L49)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.Unapplied`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L52)

Worked out once a frame: KSP's keys, axes or layout pending, or a setting of a mod or of ReDefinition changed.

### field `ReDefinition.Window.SettingsWindow.ownBefore`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L70)

Whether any of ReDefinition's own settings waits for Accept, the ones no
row shows included, since a reset sets them too.
They are compared as a whole, as the add-on saves them.
The copy the window started from is compared once per copy.
The one it edits is compared at most ten times a second, or at once where it is a new
copy, after Apply, Cancel or Reset.

### field `ReDefinition.Window.SettingsWindow.ownAfter`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.ownBeforeSnapshot`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.ownCheckedAt`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.ownPending`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L74)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.OwnSettingsPending`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L77)

Whether the copy the window edits differs from the one it started from, snapshot against snapshot.

### method `ReDefinition.Window.SettingsWindow.InstalledSettings`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L94)

Every setting of every installed mod.

### method `ReDefinition.Window.SettingsWindow.BundledNow`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L104)

The settings that go through the bundling at Apply: all but those set
directly.

### method `ReDefinition.Window.SettingsWindow.SetDirectly(BundledSetting,bool)`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L115)

Whether a row is set straight into its mod, as the mod's own screen
would.
That holds for a row that is never bundled, and for one of a mod whose registration
says `direct` while the bundling is off, as the window holds it or
as it was applied.

### method `ReDefinition.Window.SettingsWindow.ApplyDirect`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L127)

The rows set directly whose value the player changed, or the reset
filled in, written into their mods; the mods written, for the one save
each gets at the end of Apply. A row whose mod cannot take a value in
this scene keeps what the mod has.

### method `ReDefinition.Window.SettingsWindow.Applicable(BundledSetting)`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L160)

Whether the mod can take the setting in this scene; false where asking throws.

### method `ReDefinition.Window.SettingsWindow.KspMod`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L173)

KSP's registration, which saves KSP's settings as its own screens do.

### constant `ReDefinition.Window.SettingsWindow.KspId`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L181)

The id of KSP's own registration among the bundled mods.

### method `ReDefinition.Window.SettingsWindow.ResetKsp`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L189)

KSP's own reset, where the window resets (KspReset), so that what KSP's
reset covers and no row shows -- its key layout, its terrain presets --
is reset as well. What KSP's rows held before it stays their value from
before ReDefinition where the reset changed it: the store would read
KSP's default there otherwise. Then the rows are compared with what KSP
holds after it.

### method `ReDefinition.Window.SettingsWindow.Apply`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L218)

Apply and Accept, as in KSP's dialog, in this order:
1. The bundling switch and the toolbar buttons (ApplySwitches).
2. KSP's own reset, where the window resets (ResetKsp).
3. The rows set directly (ApplyDirect).
4. KSP's keyboard layout, key bindings and axes (ApplyLayout, ApplyKeyBindings, ApplyAxes).
5. The store's steps and the profile (ApplyBundled).
6. Every mod written saved once, KSP's settings among them.
7. ReDefinition's own settings through the add-on's setters (ApplyOwn).
Then everything is read back, as the section in KSP's settings dialog does.
Each step is caught on its own, so one that fails leaves the
others.

### method `ReDefinition.Window.SettingsWindow.Step(string,Action)`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L257)

Runs one step of Apply; an exception is a warning in the log, and Apply goes on.

### method `ReDefinition.Window.SettingsWindow.ApplySwitches`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L271)

Step 1: the toolbar buttons' choices, and the bundling switch; the toolbar refreshed where either changed.
The bundling switched on hands the stored values over, and switched off takes them back.

### method `ReDefinition.Window.SettingsWindow.ApplyBundled(bool)`

[line 291](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L291)

The model's steps with the bundling on, and the profile the rows came
from, with it on or off: the upscaler's part of a profile needs no
bundling.

### method `ReDefinition.Window.SettingsWindow.ApplyOwn`

[line 323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs#L323)

Step 7: ReDefinition's own settings through the add-on, and the copies taken afresh from what came of them.
The add-on's setters switch nothing on without the profile in place.

