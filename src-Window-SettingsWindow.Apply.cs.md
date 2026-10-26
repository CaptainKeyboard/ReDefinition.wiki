# src/Window/SettingsWindow.Apply.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs)

### class `ReDefinition.Window.SettingsWindow`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L11)

Apply and Accept as one ordered pipeline (Apply), Cancel, and what waits for
either: the window's rows against what the game and the mods hold.

### method `ReDefinition.Window.SettingsWindow.ApplyAndRestart`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L14)

Applies what waits, saves ReDefinition's settings and restarts KSP, the game saved first where one is loaded.

### method `ReDefinition.Window.SettingsWindow.Discard`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L24)

Cancel: every row back to what the game and the mods hold now, nothing
set, and the window stays open.

### field `ReDefinition.Window.SettingsWindow.unappliedFrame`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L47)

Whether anything in the window still waits for Accept -- asked by the
buttons in every frame, so worked out once a frame.

### field `ReDefinition.Window.SettingsWindow.unapplied`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L48)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.Unapplied`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L51)

Worked out once a frame: KSP's keys, axes or layout pending, or a setting of a mod or of ReDefinition changed.

### field `ReDefinition.Window.SettingsWindow.ownBefore`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L68)

Whether any of ReDefinition's own settings waits for Accept, the ones no
row shows included -- a reset sets them too. Compared as a whole, as the
add-on saves them: the copy the window started from once per copy, the
one it edits at most ten times a second, or at once where it is a new
copy -- after Apply, Cancel or Reset.

### field `ReDefinition.Window.SettingsWindow.ownAfter`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.ownBeforeSnapshot`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.ownCheckedAt`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.ownPending`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L72)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.OwnSettingsPending`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L75)

Whether the copy the window edits differs from the one it started from, snapshot against snapshot.

### method `ReDefinition.Window.SettingsWindow.InstalledSettings`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L92)

Every setting of every installed mod.

### method `ReDefinition.Window.SettingsWindow.BundledNow`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L102)

The settings that go through the bundling at Apply: all but those set
directly.

### method `ReDefinition.Window.SettingsWindow.SetDirectly(BundledSetting,bool)`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L112)

Whether a row is set straight into its mod, as the mod's own screen
would: one that is never bundled, and one of a mod whose registration
says `direct` while the bundling is off -- as the window holds it, or
as it was applied.

### method `ReDefinition.Window.SettingsWindow.ApplyDirect`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L124)

The rows set directly whose value the player changed, or the reset
filled in, written into their mods; the mods written, for the one save
each gets at the end of Apply. A row whose mod cannot take a value in
this scene keeps what the mod has.

### method `ReDefinition.Window.SettingsWindow.Applicable(BundledSetting)`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L157)

Whether the mod can take the setting in this scene; false where asking throws.

### method `ReDefinition.Window.SettingsWindow.KspMod`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L170)

KSP's registration, which saves KSP's settings as its own screens do.

### constant `ReDefinition.Window.SettingsWindow.KspId`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L178)

The id of KSP's own registration among the bundled mods.

### method `ReDefinition.Window.SettingsWindow.ResetKsp`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L186)

KSP's own reset, where the window resets (KspReset), so that what KSP's
reset covers and no row shows -- its key layout, its terrain presets --
is reset as well. What KSP's rows held before it stays their value from
before ReDefinition where the reset changed it: the store would read
KSP's default there otherwise. Then the rows are compared with what KSP
holds after it.

### method `ReDefinition.Window.SettingsWindow.Apply`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L218)

Apply and Accept, as in KSP's dialog, in this order:
1. the bundling switch and the toolbar buttons -- on hands the stored
values over, off takes them back;
2. KSP's own reset, where the window resets;
3. the rows set directly;
4. KSP's keyboard layout, key bindings and axes -- a rebind to the
layout's preset before the keys changed by hand;
5. the store's steps and the profile;
6. every mod written saved once, KSP's settings among them;
7. ReDefinition's own settings through the add-on's setters, which
switch nothing on without the profile in place;
then everything read back, as the section in KSP's settings dialog does.
Each step is caught on its own: one that fails does not take the
others with it.

### method `ReDefinition.Window.SettingsWindow.Step(string,Action)`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L257)

Runs one step of Apply; an exception is a warning in the log, and Apply goes on.

### method `ReDefinition.Window.SettingsWindow.ApplySwitches`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L270)

Step 1: the toolbar buttons' choices, and the bundling switch; the toolbar refreshed where either changed.

### method `ReDefinition.Window.SettingsWindow.ApplyBundled(bool)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L290)

The model's steps with the bundling on, and the profile the rows came
from, with it on or off: the upscaler's part of a profile needs no
bundling.

### method `ReDefinition.Window.SettingsWindow.ApplyOwn`

[line 321](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Apply.cs#L321)

Step 7: ReDefinition's own settings through the add-on, and the copies taken afresh from what came of them.

