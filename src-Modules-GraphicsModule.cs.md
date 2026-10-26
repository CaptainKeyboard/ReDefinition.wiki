# src/Modules/GraphicsModule.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs)

## interface `ReDefinition.Modules.IGraphicsModule`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L16)

One of ReDefinition's own features -- the upscaler, frame generation, raytracing
and the others in OurModules -- as the profiles and the settings windows see it
(docs/development/architecture.md).
It has the name a profile's MODULE node gives, a title, and its settings over
ReDefinition's settings file (OwnSettings). The settings window and KSP's settings
dialog edit those as a copy and commit it through the add-on. Modelled on Community
Shaders' Feature (its header Feature.h), cut to what KSP needs. The modules
are OurModules.

### property `ReDefinition.Modules.IGraphicsModule.Name`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L19)

The name in a profile's MODULE node, e.g. "upscaler". Stable: profiles name it.

### property `ReDefinition.Modules.IGraphicsModule.Title`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L22)

The module's name for people, e.g. "Frame generation".

### property `ReDefinition.Modules.IGraphicsModule.Settings`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L25)

The module's settings, in the order its rows stand.

### method `ReDefinition.Modules.IGraphicsModule.Setting(string)`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L28)

A setting by its key in the MODULE node; null where the module has none.

## class `ReDefinition.Modules.FilesNeeded`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L33)

What choosing a technique waits for: the text for its tooltip, and the way to it -- the download or the
steps -- which calls the continuation once the files are in place, and not when the player cancels.

### field `ReDefinition.Modules.FilesNeeded.Text`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L36)

The tooltip's text, and what starts the way to the files with the continuation to call once they are in place.

### field `ReDefinition.Modules.FilesNeeded.Begin`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L37)

(with the comment of the run above)

## class `ReDefinition.Modules.ModuleDialog`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L43)

A row of ReDefinition's own whose button opens a dialog. It holds no value, so it stands
apart from the modules' settings, which the profiles, the reset and the store go through,
as a mod's DIALOG stands apart from its settings (RegisteredMod.Dialogs).

### field `ReDefinition.Modules.ModuleDialog.Key`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L46)

The row's key, its label, the open button's tooltip, and the tab it stands in.

### field `ReDefinition.Modules.ModuleDialog.Title`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Modules.ModuleDialog.Tooltip`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Modules.ModuleDialog.Row`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Modules.ModuleDialog.Section`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L51)

The group it joins in its tab, as a ModuleSetting's Section.

### field `ReDefinition.Modules.ModuleDialog.Button`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Modules.ModuleDialog.Heading`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Modules.ModuleDialog.Width`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Modules.ModuleDialog.Content`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L56)

The dialog's elements, made afresh each time it opens.

## class `ReDefinition.Modules.ModuleSetting`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L62)

One setting of a module: what a profile's MODULE node sets, and a row under
General. Its value travels as text in the invariant culture, as a ConfigNode
holds it.

### field `ReDefinition.Modules.ModuleSetting.Key`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L65)

The key in a profile's MODULE node. Stable: profiles name it.

### field `ReDefinition.Modules.ModuleSetting.Title`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Modules.ModuleSetting.Tooltip`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Modules.ModuleSetting.Kind`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L70)

A profile sets quality only, as for the other mods.

### field `ReDefinition.Modules.ModuleSetting.NeedsProfile`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L75)

Whether the row can be changed only while a graphics profile is chosen:
the upscaler's and frame generation's, which only a profile makes
active. The flight UI's and the scaling are the player's at any time.

### field `ReDefinition.Modules.ModuleSetting.OnlyActivates`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L80)

Set by a profile only where none is chosen yet: the profile that makes
ReDefinition active switches it on. Once one is, it is the player's
switch, which choosing another profile, or the reset, leaves as it is.

### field `ReDefinition.Modules.ModuleSetting.TakesEffect`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L83)

When a change takes effect: at once, unless the row says otherwise.

### field `ReDefinition.Modules.ModuleSetting.EffectOf`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L86)

Where that depends on the change (from the value before to the one after): in place of TakesEffect.

### field `ReDefinition.Modules.ModuleSetting.Section`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L90)

The heading the row stands under in its tab, where the tab groups
ReDefinition's own rows (Gameplay: flight; Mods / Toolbar: scaling).

### field `ReDefinition.Modules.ModuleSetting.Control`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L91)

(with the comment of the run above)

### field `ReDefinition.Modules.ModuleSetting.Min`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L95)

Slider: its range, whether it snaps to whole numbers, and into how many
steps a unit is cut -- 0 for none.

### field `ReDefinition.Modules.ModuleSetting.Max`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L96)

(with the comment of the run above)

### field `ReDefinition.Modules.ModuleSetting.WholeNumbers`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L97)

(with the comment of the run above)

### field `ReDefinition.Modules.ModuleSetting.StepsPerUnit`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L98)

(with the comment of the run above)

### field `ReDefinition.Modules.ModuleSetting.Choices`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L101)

Choice: the values in the order the row shows them, left to right.

### field `ReDefinition.Modules.ModuleSetting.Radio`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L105)

A choice drawn as a row of buttons, one lit, instead of a slider through the values (a
technique to pick rather than a step to move along).

### field `ReDefinition.Modules.ModuleSetting.ChoiceLabel`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L108)

For a Radio row: a button's text, where the value is not it.

### field `ReDefinition.Modules.ModuleSetting.ChoiceTooltip`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L111)

For a Radio row: a button's own tooltip, in place of the row's.

### field `ReDefinition.Modules.ModuleSetting.LabelWith`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L114)

What the value column shows where it depends on the other settings too; in place of Label.

### field `ReDefinition.Modules.ModuleSetting.Unavailable`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L118)

For a Radio row: null where the choice can be taken now, otherwise why not, which the greyed
button's tooltip says.

### field `ReDefinition.Modules.ModuleSetting.Files`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L122)

For a Radio row: what the choice still waits for, or null. A choice of the card's reach whose files are
missing is lit, and choosing it opens their download first (TechniqueFiles).

### field `ReDefinition.Modules.ModuleSetting.Label`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L125)

What the row's value column shows for a value; null shows the value.

### field `ReDefinition.Modules.ModuleSetting.Order`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L128)

Where its row stands under General, among every module's rows.

### field `ReDefinition.Modules.ModuleSetting.Detail`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L132)

A row of Detail's own group rather than of Display's basics: the single settings of a
feature, as the mods' are.

### field `ReDefinition.Modules.ModuleSetting.Row`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L135)

The tab its row stands in; the hotkeys stand under Keys.

### field `ReDefinition.Modules.ModuleSetting.Read`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L138)

Reads the setting's value out of ReDefinition's settings as text, and writes a text value into them.

### field `ReDefinition.Modules.ModuleSetting.Write`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L139)

(with the comment of the run above)

### field `ReDefinition.Modules.ModuleSetting.Interactable`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L142)

Whether the row can be changed now; null is always.

### field `ReDefinition.Modules.ModuleSetting.Present`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L146)

Whether the row stands in the window at all; null is always. A row for
another mod's part only where that mod is installed.

### method `ReDefinition.Modules.ModuleSetting.Refusal(string)`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L151)

Null where the setting can take the value; otherwise why not. A choice
by its name, case aside -- never a number, which Enum.Parse would
take.

### method `ReDefinition.Modules.ModuleSetting.Normalize(string)`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L181)

The value as the setting holds it: a choice in its own spelling, True or
False, a number as a ConfigNode writes it.

### method `ReDefinition.Modules.ModuleSetting.Choice(string)`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L204)

The choice the value names, case aside, in its own spelling; null where it names none.

## class `ReDefinition.Modules.GraphicsModule`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L214)

A module made of its settings.

### field `ReDefinition.Modules.GraphicsModule.settings`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L217)

The settings as given, which Setting searches by key.

### field `ReDefinition.Modules.GraphicsModule.readOnly`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L219)

Asked for every frame the settings window is open.

### constructor `ReDefinition.Modules.GraphicsModule.GraphicsModule(string,string,ModuleSetting[])`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L222)

A module of the name its profiles use, its title, and its settings in the order of their rows.

### property `ReDefinition.Modules.GraphicsModule.Name`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L231)

The name in a profile's MODULE node.

### property `ReDefinition.Modules.GraphicsModule.Title`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L234)

The module's name for people.

### property `ReDefinition.Modules.GraphicsModule.Settings`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L237)

The settings, read-only, made once so that the per-frame asks allocate nothing.

### method `ReDefinition.Modules.GraphicsModule.Setting(string)`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/GraphicsModule.cs#L243)

The first setting of that key; null where the module has none.

