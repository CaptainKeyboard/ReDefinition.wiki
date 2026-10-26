# src/Settings/BundledSetting.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs)

### enum `ReDefinition.Settings.SettingCategory`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L13)

The tabs of the settings window, by feature, in this order: the game, its
sound, the display with the upscaler, the graphics -- Graphics with the
profiles and Detail under it -- the controls with their axes and devices
under them, and last ReDefinition's own dealings with menus, mods and the
toolbar. Shadows and reflections, planets and effects are groups of
Detail, not tabs of their own. Which setting shows where, and in what
order, its registration says (`row`, `order`; WindowLayout).

### enum member `ReDefinition.Settings.SettingCategory.Gameplay`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L17)

KSP's gameplay switches, the map view's lines, and its system section:
one tab, as KSP's own General tab holds both.

### enum member `ReDefinition.Settings.SettingCategory.Audio`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L19)

KSP's volumes and its sound normalizer.

### enum member `ReDefinition.Settings.SettingCategory.Profiles`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L21)

Titled Graphics: the profiles, and Display and Detail under it.

### enum member `ReDefinition.Settings.SettingCategory.Display`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L25)

The screen: resolution, full screen, V-Sync, frame limit, then
ReDefinition's upscaler, frame generation, low latency and raytracing, the UI's size
and the brightness boosts. The first tab under Graphics.

### enum member `ReDefinition.Settings.SettingCategory.General`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L28)

Shown in Display, as its upscaling section, not as a tab: named
General in the registration format, which is released.

### enum member `ReDefinition.Settings.SettingCategory.Detail`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L31)

KSP's render quality, textures, lights and antialiasing, then the
three below as groups.

### enum member `ReDefinition.Settings.SettingCategory.ShadowsAndReflections`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L32)

(with the comment of the run above)

### enum member `ReDefinition.Settings.SettingCategory.Planets`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L34)

Clouds, sea and ground.

### enum member `ReDefinition.Settings.SettingCategory.Effects`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L36)

Re-entry, engines, flares and distant vessels.

### enum member `ReDefinition.Settings.SettingCategory.Keys`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L40)

Titled Controls: every key binding -- ReDefinition's, the mods' and
KSP's -- with KSP's keyboard layout above them, and the axes and
devices under it.

### enum member `ReDefinition.Settings.SettingCategory.Axes`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L42)

KSP's joystick and gamepad axes.

### enum member `ReDefinition.Settings.SettingCategory.Devices`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L44)

Mouse wheel, Track IR and 6-DOF.

### enum member `ReDefinition.Settings.SettingCategory.Interface`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L45)

(with the comment of the run above)

### enum `ReDefinition.Settings.SettingControl`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L49)

The control the window draws a setting's row with.

### enum member `ReDefinition.Settings.SettingControl.Toggle`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L52)

An on/off switch, for a bool.

### enum member `ReDefinition.Settings.SettingControl.Slider`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L54)

A slider over Min to Max.

### enum member `ReDefinition.Settings.SettingControl.Choice`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L56)

Buttons stepping through Choices.

### enum member `ReDefinition.Settings.SettingControl.Binding`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L58)

A key binding, held as the text of a KeyCombination.

### enum member `ReDefinition.Settings.SettingControl.Value`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L62)

A value of any other type -- a number without a range, a vector, a
name -- for a setting the window does not show: the reset and the
profiles set it, and it is checked by its type (ValueType).

### enum member `ReDefinition.Settings.SettingControl.Dialog`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L65)

No value: a button that opens a dialog of the mod's (DIALOG). Never
among a mod's Settings, so nothing that sets values meets it.

### enum `ReDefinition.Settings.SettingsSaving`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L69)

How a mod keeps a value set in ReDefinition's window.

### enum member `ReDefinition.Settings.SettingsSaving.InModFiles`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L72)

The mod saves it in its own files, as its own window does, and keeps it.

### enum member `ReDefinition.Settings.SettingsSaving.PerSave`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L75)

The mod saves it per save: kept here as well, and set into every save
as that save loads.

### enum member `ReDefinition.Settings.SettingsSaving.AtEveryStart`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L78)

The mod has no save routine of its own: kept here, and set at every
start and scene change.

### enum `ReDefinition.Settings.SettingKind`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L85)

What a setting is to the profiles (docs/player/graphics-profiles.md): a profile
sets quality only -- never the look an author or a visual pack chose, nor
interface, debug, physics or antialiasing switches. The reset sets all of
them. Which setting is which its registration says (`kind`).

### enum member `ReDefinition.Settings.SettingKind.Quality`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L88)

What makes the image better and costs frame time: what a profile sets.

### enum member `ReDefinition.Settings.SettingKind.Taste`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L90)

The look an author or a visual pack chose: never set by a profile.

### enum member `ReDefinition.Settings.SettingKind.Other`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L92)

Anything else -- interface, debug, physics, antialiasing: set by the reset only.

### class `ReDefinition.Settings.BundledSetting`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L98)

One setting of another mod, as the settings window shows it. Its value
travels as text in the invariant culture -- as a ConfigNode holds it, and
as bundled.cfg stores it.

### field `ReDefinition.Settings.BundledSetting.Key`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L102)

Stable, "&lt;mod id&gt;.&lt;name&gt;": the key in bundled.cfg; a changed key loses a
stored choice.

### field `ReDefinition.Settings.BundledSetting.Title`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Tooltip`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L104)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Control`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L105)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Kind`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L106)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Min`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L110)

Slider: its range, whether it snaps to whole numbers, and its step from
Min; 0 for none.

### field `ReDefinition.Settings.BundledSetting.Max`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L111)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.WholeNumbers`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Step`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L113)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Choices`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L117)

Choice: the values, in the order the control steps through them, and
what the window calls them; null labels show the values themselves.

### field `ReDefinition.Settings.BundledSetting.ChoiceLabels`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L118)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.ChoicesSource`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L122)

Where the values come from when only the running mod knows them
(TUFX's profiles); null takes Choices.

### method `ReDefinition.Settings.BundledSetting.CurrentChoices`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L125)

The values to choose from now: ChoicesSource's where there is one, else Choices.

### field `ReDefinition.Settings.BundledSetting.MaxModifiers`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L132)

Binding: how many modifiers the mod can keep for it. Scatterer holds one
modifier beside each of its keys.

### field `ReDefinition.Settings.BundledSetting.CrossedWith`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L138)

Binding: the key of another binding of the same mod whose modifier works
with this one's key as well, and the other way round -- Scatterer opens
its window on either modifier with either key. The Keys tab counts the
crossed combinations among the conflicts. Null for most.

### constant `ReDefinition.Settings.BundledSetting.ModsGroup`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L141)

Binding: the Keys tab's section it stands in (SettingRegistration.KeyGroup).

### field `ReDefinition.Settings.BundledSetting.Group`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L142)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.KeptHere`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L146)

Binding: kept by ReDefinition, not by the mod (KeptBindings) -- there to
set whether or not the mod is ready, and nothing of the mod's to save.

### field `ReDefinition.Settings.BundledSetting.ValueType`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L149)

Value: the member's type, which a value must parse into.

### field `ReDefinition.Settings.BundledSetting.Window`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L152)

When a change takes effect, as the row's tooltip and the log say.

### field `ReDefinition.Settings.BundledSetting.Read`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L156)

The mod's value now, and a change to it. Read returns null while the
mod's objects are not there to ask.

### field `ReDefinition.Settings.BundledSetting.Write`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L157)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Applicable`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L160)

Whether the mod can take a value now; null is always.

### field `ReDefinition.Settings.BundledSetting.Context`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L165)

For a mod that keeps its values per save: the save it keeps them for
now, which the value from before ReDefinition is kept for as well; null
for a value kept for the game as a whole.

### field `ReDefinition.Settings.BundledSetting.Section`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L168)

The heading of the group it stands in within its tab; null for none.

### field `ReDefinition.Settings.BundledSetting.Percent`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L171)

Slider: shown as a percentage of its value, which runs from 0 to 1.

### field `ReDefinition.Settings.BundledSetting.Bundled`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L176)

False: set directly, as the mod's own screen sets it -- editable with
the bundling off, never kept in bundled.cfg, never set by a profile nor
put back by the restore. KSP's audio, gameplay, system and input.

### field `ReDefinition.Settings.BundledSetting.DialogButton`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L180)

Dialog: the button's text, the dialog's title and width, and its content
from the mod, asked for each time it opens.

### field `ReDefinition.Settings.BundledSetting.DialogHeading`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L181)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.DialogWidth`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L182)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.DialogContent`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L183)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Owner`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L186)

Set by the mod that declares it.

### interface `ReDefinition.Settings.IBundledMod`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L191)

A mod whose settings the window shows, reached through reflection
(docs/reference/how-each-mod-keeps-its-settings.md).

### property `ReDefinition.Settings.IBundledMod.Id`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L195)

Stable, lower case: the prefix of its settings' keys, and what the
main-menu notice remembers having asked about.

### property `ReDefinition.Settings.IBundledMod.ModName`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L198)

As players know it.

### property `ReDefinition.Settings.IBundledMod.IsInstalled`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L202)

The mod is loaded, and its settings object is the shape this was
written against.

### property `ReDefinition.Settings.IBundledMod.DroppedMembers`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L207)

Settings this build of the mod does not offer, or that another mod
holds for itself: named here, so the log and the check outside the game
show them.

### property `ReDefinition.Settings.IBundledMod.ButtonAssembly`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L211)

The assembly its toolbar button's click handler lives in; null when
it has no button to take over.

### property `ReDefinition.Settings.IBundledMod.ToolbarControlNamespace`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L215)

The namespace its button is registered with in ToolbarControl, for
mods that make their button through it; null otherwise.

### property `ReDefinition.Settings.IBundledMod.OwnWindow`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L222)

Its own settings window, as "&lt;type&gt;.&lt;method&gt;" of the function that
draws it -- the type of the object it is drawn by, or the declaring
type of a static one: for the Advanced button, and for the close
button added to it (ModWindowClose). Null where it offers none worth
opening from here.

### property `ReDefinition.Settings.IBundledMod.OwnWindowType`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L227)

The type OwnWindow names, as it was found in the mod's folder:
ModWindowClose hooks this one, not another copy of the mod's DLL loaded
first. Null where OwnWindow is.

### property `ReDefinition.Settings.IBundledMod.Settings`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L230)

Its settings, as the window shows them in its order.

### property `ReDefinition.Settings.IBundledMod.Build`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L236)

Which of its defaults apply (docs/reference/mod-defaults.md): the build installed
where builds differ -- Scatterer's public one or Volumetric Clouds' --
or, for TUFX, whether Volumetric Clouds is installed; null where one
set of defaults fits every build.

### property `ReDefinition.Settings.IBundledMod.Version`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L240)

The installed version its defaults are checked against; null where it
cannot be read.

### property `ReDefinition.Settings.IBundledMod.Saving`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L244)

How a value set here lasts, and the mod's own save routine for it --
called once after a batch of changes, not per setting.

### method `ReDefinition.Settings.IBundledMod.Save`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L246)

The mod's own save routine, called once after a batch of changes.

### method `ReDefinition.Settings.IBundledMod.InstallHooks`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L250)

Once, as the mod is built in the game: hooks that let a change made
in the mod's own window reach ReDefinition's. Its failure costs only that.

