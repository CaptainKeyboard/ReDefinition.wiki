# src/Settings/BundledSetting.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs)

## enum `ReDefinition.Settings.SettingCategory`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L14)

The tabs of the settings window, by feature, in this order: the game, its
sound, the display with the upscaler, the graphics, the controls, and last ReDefinition's own dealings
with menus, mods and the toolbar.
Graphics has the profiles and Detail under it, and the controls have their axes and devices
under them.
Shadows and reflections, planets and effects are groups of
Detail, not tabs of their own. Which setting shows where, and in what
order, its registration says (`row`, `order`; WindowLayout).

### enum member `ReDefinition.Settings.SettingCategory.Gameplay`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L18)

KSP's gameplay switches, the map view's lines, and its system section:
one tab, as KSP's own General tab holds both.

### enum member `ReDefinition.Settings.SettingCategory.Audio`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L20)

KSP's volumes and its sound normalizer.

### enum member `ReDefinition.Settings.SettingCategory.Profiles`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L22)

Titled Graphics: the profiles, and Display and Detail under it.

### enum member `ReDefinition.Settings.SettingCategory.Display`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L26)

The screen: resolution, full screen, V-Sync, frame limit, then
ReDefinition's upscaler, frame generation, low latency and raytracing, the UI's size
and the brightness boosts. The first tab under Graphics.

### enum member `ReDefinition.Settings.SettingCategory.General`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L29)

Shown in Display, as its upscaling section, not as a tab: named
General in the registration format, which is released.

### enum member `ReDefinition.Settings.SettingCategory.Detail`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L32)

KSP's render quality, textures, lights and antialiasing, then the
three below as groups.

### enum member `ReDefinition.Settings.SettingCategory.ShadowsAndReflections`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L33)

(with the comment of the run above)

### enum member `ReDefinition.Settings.SettingCategory.Planets`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L35)

Clouds, sea and ground.

### enum member `ReDefinition.Settings.SettingCategory.Effects`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L37)

Re-entry, engines, flares and distant vessels.

### enum member `ReDefinition.Settings.SettingCategory.Keys`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L41)

Titled Controls: every key binding -- ReDefinition's, the mods' and
KSP's -- with KSP's keyboard layout above them, and the axes and
devices under it.

### enum member `ReDefinition.Settings.SettingCategory.Axes`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L43)

KSP's joystick and gamepad axes.

### enum member `ReDefinition.Settings.SettingCategory.Devices`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L45)

Mouse wheel, Track IR and 6-DOF.

### enum member `ReDefinition.Settings.SettingCategory.Interface`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L46)

(with the comment of the run above)

## enum `ReDefinition.Settings.SettingControl`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L50)

The control the window draws a setting's row with.

### enum member `ReDefinition.Settings.SettingControl.Toggle`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L53)

An on/off switch, for a bool.

### enum member `ReDefinition.Settings.SettingControl.Slider`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L55)

A slider over Min to Max.

### enum member `ReDefinition.Settings.SettingControl.Choice`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L57)

Buttons stepping through Choices.

### enum member `ReDefinition.Settings.SettingControl.Binding`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L59)

A key binding, held as the text of a KeyCombination.

### enum member `ReDefinition.Settings.SettingControl.Value`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L63)

A value of any other type -- a number without a range, a vector, a
name -- for a setting the window does not show: the reset and the
profiles set it, and it is checked by its type (ValueType).

### enum member `ReDefinition.Settings.SettingControl.Dialog`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L66)

No value: a button that opens a dialog of the mod's (DIALOG). Never
among a mod's Settings, so nothing that sets values meets it.

## enum `ReDefinition.Settings.SettingsSaving`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L70)

How a mod keeps a value set in ReDefinition's window.

### enum member `ReDefinition.Settings.SettingsSaving.InModFiles`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L76)

The mod saves it in its own files, as its own window does, and keeps it.
That is so for KSP, Scatterer, EVE, Parallax and Firefly.
The store keeps it as well until the mod has saved it, or while the mod cannot
take it yet, and hands it over at the next chance.

### enum member `ReDefinition.Settings.SettingsSaving.PerSave`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L84)

The mod saves it per save: kept here as well, and set into every save
as that save loads. That is so for TUFX and Distant Object.
A choice here is for the game, not one save.
A change made in the mod's own window to a choice kept here becomes that choice (BundledStore.TakeFromMod).
A per-save value put back is a change to its save like one made in the mod's own window.
TUFX keeps it in the game, which KSP writes when it saves, so a quicksave made before brings back what
it holds. Distant Object writes the save's own file at once.

### enum member `ReDefinition.Settings.SettingsSaving.AtEveryStart`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L87)

The mod has no save routine of its own: kept here, and set at every
start and scene change. That is so for Deferred and Waterfall.

## enum `ReDefinition.Settings.SettingKind`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L94)

What a setting is to the profiles (docs/player/graphics-profiles.md): a profile
sets quality only -- never the look an author or a visual pack chose, nor
interface, debug, physics or antialiasing switches. The reset sets all of
them. Which setting is which its registration says (`kind`).

### enum member `ReDefinition.Settings.SettingKind.Quality`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L97)

What makes the image better and costs frame time: what a profile sets.

### enum member `ReDefinition.Settings.SettingKind.Taste`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L99)

The look an author or a visual pack chose: never set by a profile.

### enum member `ReDefinition.Settings.SettingKind.Other`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L101)

Anything else -- interface, debug, physics, antialiasing: set by the reset only.

## class `ReDefinition.Settings.BundledSetting`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L107)

One setting of another mod, as the settings window shows it. Its value
travels as text in the invariant culture -- as a ConfigNode holds it, and
as bundled.cfg stores it.

### field `ReDefinition.Settings.BundledSetting.Key`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L111)

Stable, "&lt;mod id&gt;.&lt;name&gt;": the key in bundled.cfg; a changed key loses a
stored choice.

### field `ReDefinition.Settings.BundledSetting.Title`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Tooltip`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L113)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Control`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L114)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Kind`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L115)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Min`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L119)

Slider: its range, whether it snaps to whole numbers, and its step from
Min; 0 for none.

### field `ReDefinition.Settings.BundledSetting.Max`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L120)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.WholeNumbers`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Step`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L122)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Choices`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L126)

Choice: the values, in the order the control steps through them, and
what the window calls them; null labels show the values themselves.

### field `ReDefinition.Settings.BundledSetting.ChoiceLabels`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L127)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.ChoicesSource`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L131)

Where the values come from when only the running mod knows them
(TUFX's profiles); null takes Choices.

### method `ReDefinition.Settings.BundledSetting.CurrentChoices`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L134)

The values to choose from now: ChoicesSource's where there is one, else Choices.

### field `ReDefinition.Settings.BundledSetting.MaxModifiers`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L141)

Binding: how many modifiers the mod can keep for it. Scatterer holds one
modifier beside each of its keys.

### field `ReDefinition.Settings.BundledSetting.CrossedWith`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L147)

Binding: the key of another binding of the same mod whose modifier works
with this one's key as well, and the other way round -- Scatterer opens
its window on either modifier with either key. The Keys tab counts the
crossed combinations among the conflicts. Null for most.

### constant `ReDefinition.Settings.BundledSetting.ModsGroup`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L150)

Binding: the Keys tab's section it stands in (SettingRegistration.KeyGroup).

### field `ReDefinition.Settings.BundledSetting.Group`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L151)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.KeptHere`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L155)

Binding: kept by ReDefinition, not by the mod (KeptBindings) -- there to
set whether or not the mod is ready, and nothing of the mod's to save.

### field `ReDefinition.Settings.BundledSetting.ValueType`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L158)

Value: the member's type, which a value must parse into.

### field `ReDefinition.Settings.BundledSetting.Window`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L161)

When a change takes effect, as the row's tooltip and the log say.

### field `ReDefinition.Settings.BundledSetting.Read`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L165)

The mod's value now, and a change to it. Read returns null while the
mod's objects are not there to ask.

### field `ReDefinition.Settings.BundledSetting.Write`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L166)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Applicable`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L169)

Whether the mod can take a value now; null is always.

### field `ReDefinition.Settings.BundledSetting.Context`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L174)

For a mod that keeps its values per save: the save it keeps them for
now, which the value from before ReDefinition is kept for as well; null
for a value kept for the game as a whole.

### field `ReDefinition.Settings.BundledSetting.Section`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L177)

The heading of the group it stands in within its tab; null for none.

### field `ReDefinition.Settings.BundledSetting.Percent`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L180)

Slider: shown as a percentage of its value, which runs from 0 to 1.

### field `ReDefinition.Settings.BundledSetting.Bundled`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L185)

False: set directly, as the mod's own screen sets it -- editable with
the bundling off, never kept in bundled.cfg, never set by a profile nor
put back by the restore. KSP's audio, gameplay, system and input.

### field `ReDefinition.Settings.BundledSetting.DialogButton`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L189)

Dialog: the button's text, the dialog's title and width, and its content
from the mod, asked for each time it opens.

### field `ReDefinition.Settings.BundledSetting.DialogHeading`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L190)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.DialogWidth`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L191)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.DialogContent`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L192)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSetting.Owner`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L195)

Set by the mod that declares it.

## interface `ReDefinition.Settings.IBundledMod`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L200)

A mod whose settings the window shows, reached through reflection
(docs/reference/how-each-mod-keeps-its-settings.md).

### property `ReDefinition.Settings.IBundledMod.Id`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L204)

Stable, lower case: the prefix of its settings' keys, and what the
main-menu notice remembers having asked about.

### property `ReDefinition.Settings.IBundledMod.ModName`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L207)

As players know it.

### property `ReDefinition.Settings.IBundledMod.IsInstalled`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L211)

The mod is loaded, and its settings object is the shape this was
written against.

### property `ReDefinition.Settings.IBundledMod.DroppedMembers`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L216)

Settings this build of the mod does not offer, or that another mod
holds for itself: named here, so the log and the check outside the game
show them.

### property `ReDefinition.Settings.IBundledMod.ButtonAssembly`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L220)

The assembly its toolbar button's click handler lives in; null when
it has no button to take over.

### property `ReDefinition.Settings.IBundledMod.ToolbarControlNamespace`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L224)

The namespace its button is registered with in ToolbarControl, for
mods that make their button through it; null otherwise.

### property `ReDefinition.Settings.IBundledMod.OwnWindow`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L231)

Its own settings window, as "&lt;type&gt;.&lt;method&gt;" of the function that
draws it. The type is that of the object it is drawn by, or the declaring
type of a static one.
It serves the Advanced button, and the close button added to it (ModWindowClose).
Null where it offers none worth opening from here.

### property `ReDefinition.Settings.IBundledMod.OwnWindowType`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L236)

The type OwnWindow names, as it was found in the mod's folder:
ModWindowClose hooks this one, not another copy of the mod's DLL loaded
first. Null where OwnWindow is.

### property `ReDefinition.Settings.IBundledMod.Settings`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L239)

Its settings, as the window shows them in its order.

### property `ReDefinition.Settings.IBundledMod.Build`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L245)

Which of its defaults apply (docs/reference/mod-defaults.md): the build installed
where builds differ -- Scatterer's public one or Volumetric Clouds' --
or, for TUFX, whether Volumetric Clouds is installed; null where one
set of defaults fits every build.

### property `ReDefinition.Settings.IBundledMod.Version`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L249)

The installed version its defaults are checked against; null where it
cannot be read.

### property `ReDefinition.Settings.IBundledMod.Saving`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L253)

How a value set here lasts, and the mod's own save routine for it --
called once after a batch of changes, not per setting.

### method `ReDefinition.Settings.IBundledMod.Save`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L255)

The mod's own save routine, called once after a batch of changes.

### method `ReDefinition.Settings.IBundledMod.InstallHooks`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSetting.cs#L259)

Once, as the mod is built in the game: hooks that let a change made
in the mod's own window reach ReDefinition's. Its failure costs only that.

