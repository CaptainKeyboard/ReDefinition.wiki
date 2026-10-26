# src/Settings/ModRegistration.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs)

## enum `ReDefinition.Settings.RequirementTest`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L9)

How a requirement tests a setting's value (REQUIRES).

### enum member `ReDefinition.Settings.RequirementTest.Equals`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L12)

The setting must hold exactly the value.

### enum member `ReDefinition.Settings.RequirementTest.AtMost`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L14)

The setting's number must not be above the value.

### enum member `ReDefinition.Settings.RequirementTest.AtLeast`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L16)

The setting's number must not be below the value.

### enum member `ReDefinition.Settings.RequirementTest.Highest`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L18)

The setting must stand at the last of its choices.

### enum member `ReDefinition.Settings.RequirementTest.Check`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L20)

A named check decides; the fix, where given, is the value that passes it.

## class `ReDefinition.Settings.SettingRegistration`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L24)

One setting of a registered mod, as its SETTING node gives it, or its KEY node for a binding.

### field `ReDefinition.Settings.SettingRegistration.Name`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L28)

Its key, unique within the mod; the member path the value lives at (null: the behaviour answers, or
ReDefinition keeps a binding); the row's title and tooltip; the default as text; and its kind.

### field `ReDefinition.Settings.SettingRegistration.Member`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.Title`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.Tooltip`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.Default`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.Kind`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.Row`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L35)

The tab its row is shown in; null: not shown.

### field `ReDefinition.Settings.SettingRegistration.Order`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.TakesEffect`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.Min`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L39)

Both or neither: a slider.

### field `ReDefinition.Settings.SettingRegistration.Max`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.Whole`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L42)

Null: whole numbers for an int, fractions otherwise.

### field `ReDefinition.Settings.SettingRegistration.Step`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L44)

The slider's step from min; null: none.

### field `ReDefinition.Settings.SettingRegistration.Choices`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.Labels`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.Invert`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.Optional`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L50)

A reason: where a build lacks the member, only this setting goes; True:
it goes without a word.

### field `ReDefinition.Settings.SettingRegistration.Required`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L52)

Where a build lacks the member, the mod goes as a whole.

### field `ReDefinition.Settings.SettingRegistration.LeftOut`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L54)

A reason this setting is never bundled, though the mod has it.

### field `ReDefinition.Settings.SettingRegistration.After`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.ShaderGlobal`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.PerSave`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L58)

Null: as the mod's saving.

### field `ReDefinition.Settings.SettingRegistration.LeftOutWith`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.RowUnless`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.Behaviour`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L61)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.Section`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L63)

The heading of its group within the tab; null for none.

### field `ReDefinition.Settings.SettingRegistration.Percent`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L65)

Slider: shown as a percentage.

### field `ReDefinition.Settings.SettingRegistration.Bundled`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L67)

False: never bundled, set directly (BundledSetting.Bundled).

### field `ReDefinition.Settings.SettingRegistration.IsBinding`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L70)

A KEY block: the member holds a key, and the modifiers may live in
members of their own.

### field `ReDefinition.Settings.SettingRegistration.KeyGroup`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L73)

The Keys tab's section: one of KSP's -- Flight, EVA, Editor, Camera, Map
and vessels, General -- or a name of the mod's own; null is Mods.

### field `ReDefinition.Settings.SettingRegistration.Modifier1`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L74)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.Modifier2`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L75)

(with the comment of the run above)

### field `ReDefinition.Settings.SettingRegistration.ModifiersAll`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L78)

Whether the mod asks for every modifier member at once (Deferred) rather
than for either of them (Scatterer): one modifier then goes into both.

## class `ReDefinition.Settings.DialogRegistration`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L83)

A dialog of a mod, as its DIALOG node gives it: a row with a button that
opens it, drawn by ReDefinition around what the mod's method hands it.

### field `ReDefinition.Settings.DialogRegistration.Name`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L86)

Its key: the mod's name and this give its row's key, as a setting's do.

### field `ReDefinition.Settings.DialogRegistration.Content`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L89)

A method without parameters returning the dialog's content: a
DialogGUIBase or an array of them.

### field `ReDefinition.Settings.DialogRegistration.Title`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L90)

(with the comment of the run above)

### field `ReDefinition.Settings.DialogRegistration.Heading`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L91)

(with the comment of the run above)

### field `ReDefinition.Settings.DialogRegistration.Button`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L92)

(with the comment of the run above)

### field `ReDefinition.Settings.DialogRegistration.Tooltip`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L93)

(with the comment of the run above)

### field `ReDefinition.Settings.DialogRegistration.Width`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L94)

(with the comment of the run above)

### field `ReDefinition.Settings.DialogRegistration.Row`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L96)

The tab its row is shown in; a dialog has one always.

### field `ReDefinition.Settings.DialogRegistration.Order`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L97)

(with the comment of the run above)

### field `ReDefinition.Settings.DialogRegistration.Section`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L98)

(with the comment of the run above)

### field `ReDefinition.Settings.DialogRegistration.Optional`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L100)

As a setting's: a reason, or True.

### field `ReDefinition.Settings.DialogRegistration.RowUnless`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L101)

(with the comment of the run above)

### constant `ReDefinition.Settings.DialogRegistration.DefaultWidth`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L104)

The dialog's width where the block names none; a width is taken from 200 to 1200.

## class `ReDefinition.Settings.BuildRegistration`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L108)

A build of a mod, told by a member it has.

### field `ReDefinition.Settings.BuildRegistration.Name`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L111)

The build's name, which a block's `build` refers to, and the member path whose presence tells it.

### field `ReDefinition.Settings.BuildRegistration.Has`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L112)

(with the comment of the run above)

## class `ReDefinition.Settings.ValueBlock`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L117)

Values of settings for one build (none: every build): a DEFAULTS, PROFILE or
ALL\_PROFILES block, taken by ModDefaults.Fitting.

### field `ReDefinition.Settings.ValueBlock.Build`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L120)

The build it is for (null or empty: every build), and the values as text by setting name.

### field `ReDefinition.Settings.ValueBlock.Values`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L121)

(with the comment of the run above)

### property `ReDefinition.Settings.ValueBlock.ForEveryBuild`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L124)

Whether the block names no build and so applies to each.

### property `ReDefinition.Settings.ValueBlock.OwnKey`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L130)

The block's key besides `build` that names no setting.

### property `ReDefinition.Settings.ValueBlock.Kind`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L133)

What the block is called where a node inside it is reported.

### method `ReDefinition.Settings.ValueBlock.Where(string)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L136)

How a problem names the block, after its mod.

### method `ReDefinition.Settings.ValueBlock.ForBuild`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L139)

The " for build X" a problem's place ends with; empty for a block of every build.

## class `ReDefinition.Settings.DefaultsRegistration`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L146)

Defaults for one build, over the settings' own.

### field `ReDefinition.Settings.DefaultsRegistration.Version`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L149)

The mod's version the defaults were taken from, as its `version` key gives it.

### property `ReDefinition.Settings.DefaultsRegistration.OwnKey`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L152)

`version`, which is no setting's value.

### property `ReDefinition.Settings.DefaultsRegistration.Kind`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L158)

"defaults", as a problem about a node inside it says.

### method `ReDefinition.Settings.DefaultsRegistration.Where(string)`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L164)

"&lt;mod&gt;, defaults", with the build where it names one.

## class `ReDefinition.Settings.ProfileRegistration`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L172)

What a graphics profile sets for one build, over the defaults: quality
settings only.

### field `ReDefinition.Settings.ProfileRegistration.Name`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L175)

The graphics profile it is for, as GraphicsProfile names them.

### property `ReDefinition.Settings.ProfileRegistration.OwnKey`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L178)

`name`, the profile's, which is no setting's value.

### property `ReDefinition.Settings.ProfileRegistration.Kind`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L184)

"a profile block", as a problem about a node inside it says.

### method `ReDefinition.Settings.ProfileRegistration.Where(string)`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L190)

"&lt;mod&gt;, profile '&lt;name&gt;'", with the build where it names one.

## class `ReDefinition.Settings.AllProfilesRegistration`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L199)

What every graphics profile sets for one build, whatever the setting's kind:
what makes the mod fit ReDefinition -- its own antialiasing off, say, since
the upscaler antialiases the image.

### property `ReDefinition.Settings.AllProfilesRegistration.OwnKey`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L202)

None: every key besides `build` is a setting's.

### property `ReDefinition.Settings.AllProfilesRegistration.Kind`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L208)

"a block for every profile", as a problem about a node inside it says.

### method `ReDefinition.Settings.AllProfilesRegistration.Where(string)`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L214)

"&lt;mod&gt;, every profile", with the build where it names one.

## class `ReDefinition.Settings.RequirementRegistration`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L221)

What a mod needs of a setting, in force while the mod and the one `WhenInstalled` names are loaded.

### field `ReDefinition.Settings.RequirementRegistration.Setting`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L224)

The key of the setting it tests (mod and name, as BundledSettings finds it) and how it tests it.

### field `ReDefinition.Settings.RequirementRegistration.Test`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L225)

(with the comment of the run above)

### field `ReDefinition.Settings.RequirementRegistration.Value`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L227)

The value of equals, atMost or atLeast; the check's name for check.

### field `ReDefinition.Settings.RequirementRegistration.Fix`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L228)

(with the comment of the run above)

### field `ReDefinition.Settings.RequirementRegistration.Lock`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L229)

(with the comment of the run above)

### field `ReDefinition.Settings.RequirementRegistration.Reason`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L230)

(with the comment of the run above)

### field `ReDefinition.Settings.RequirementRegistration.WhenInstalled`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L231)

(with the comment of the run above)

## class `ReDefinition.Settings.ModRegistration`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L244)

A mod's registration: everything ReDefinition needs to bundle its settings,
from a MOD\_SETTINGS node in the GameDatabase -- docs/modders/registering-a-mod.md
is the specification this reads by. Read and checked for its own sake only:
whether its members exist is the registry's to find out, with the mod
loaded.

As GraphicsProfile: every problem goes into `problems`, naming the mod and
the setting, and what is usable is kept. A key with a problem is ignored; a
setting without its name or member, a build, a requirement that cannot be
read, is left out; a mod without its name or detect is skipped.

### constant `ReDefinition.Settings.ModRegistration.NodeName`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L247)

The node names of a registration and of the blocks inside it.

### constant `ReDefinition.Settings.ModRegistration.SettingNodeName`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L248)

(with the comment of the run above)

### constant `ReDefinition.Settings.ModRegistration.KeyNodeName`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L249)

(with the comment of the run above)

### constant `ReDefinition.Settings.ModRegistration.BuildNodeName`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L250)

(with the comment of the run above)

### constant `ReDefinition.Settings.ModRegistration.DefaultsNodeName`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L251)

(with the comment of the run above)

### constant `ReDefinition.Settings.ModRegistration.RequiresNodeName`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L252)

(with the comment of the run above)

### constant `ReDefinition.Settings.ModRegistration.ProfileNodeName`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L253)

(with the comment of the run above)

### constant `ReDefinition.Settings.ModRegistration.AllProfilesNodeName`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L254)

(with the comment of the run above)

### constant `ReDefinition.Settings.ModRegistration.DialogNodeName`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L255)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.ModKeys`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L258)

The keys a MOD\_SETTINGS node may hold; any other is reported and ignored.

### field `ReDefinition.Settings.ModRegistration.SettingKeys`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L265)

The keys a SETTING block may hold.

### field `ReDefinition.Settings.ModRegistration.KeyKeys`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L275)

A KEY block: a binding instead of a value, so no slider, no list and no
inverted switch. modifier1 and modifier2 are for a mod that keeps its
modifiers in members of their own, as Scatterer does.

### field `ReDefinition.Settings.ModRegistration.DialogKeys`

[line 284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L284)

A DIALOG block: no value, so nothing a profile, the reset or the store
could take.

### field `ReDefinition.Settings.ModRegistration.BuildKeys`

[line 291](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L291)

The keys a BUILD block may hold.

### field `ReDefinition.Settings.ModRegistration.RequiresKeys`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L294)

The keys a REQUIRES block may hold.

### field `ReDefinition.Settings.ModRegistration.TestKeys`

[line 300](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L300)

The keys of a REQUIRES block that name its test, of which it holds exactly one.

### field `ReDefinition.Settings.ModRegistration.Tabs`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L303)

Where a row or an Advanced button can be.

### constant `ReDefinition.Settings.ModRegistration.TabNames`

[line 311](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L311)

The tabs of Tabs, as a problem lists them.

### field `ReDefinition.Settings.ModRegistration.Windows`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L315)

When a change can take effect, as the guide names them.

### field `ReDefinition.Settings.ModRegistration.Name`

[line 319](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L319)

The mod's key (lower-case letters, digits and \_), the title its tab and rows show, and the member path
whose presence tells the mod is installed.

### field `ReDefinition.Settings.ModRegistration.Title`

[line 320](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L320)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.Detect`

[line 321](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L321)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.Needs`

[line 323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L323)

Member paths its settings cannot be trusted without.

### field `ReDefinition.Settings.ModRegistration.Version`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L324)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.Save`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L325)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.Ready`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L328)

A member path that holds nothing, or False, while the mod cannot take
values yet.

### field `ReDefinition.Settings.ModRegistration.Saving`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L329)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.Window`

[line 330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L330)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.Button`

[line 331](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L331)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.ToolbarControl`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L332)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.Tab`

[line 333](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L333)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.Behaviour`

[line 334](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L334)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.Direct`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L338)

With the bundling off, its rows are set directly, as its own screen
sets them, rather than locked: KSP, whose own screen ReDefinition's
window can stand in for.

### field `ReDefinition.Settings.ModRegistration.Settings`

[line 341](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L341)

The blocks the node holds, each kind in the order it stands.

### field `ReDefinition.Settings.ModRegistration.Builds`

[line 342](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L342)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.Defaults`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L343)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.Profiles`

[line 344](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L344)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.AllProfiles`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L345)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.Requirements`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L346)

(with the comment of the run above)

### field `ReDefinition.Settings.ModRegistration.Dialogs`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L347)

(with the comment of the run above)

### method `ReDefinition.Settings.ModRegistration.Setting(string)`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L350)

The setting or binding of that name; null where the mod has none.

### method `ReDefinition.Settings.ModRegistration.FromConfigNode(ConfigNode,List<string>)`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L358)

Null only where the node has no usable name or detect.

### method `ReDefinition.Settings.ModRegistration.ReadProfile(ModRegistration,ConfigNode,string,List<string>)`

[line 493](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L493)

A PROFILE block, which needs its name; left out without one.

### method `ReDefinition.Settings.ModRegistration.ReadAllProfiles(ModRegistration,ConfigNode,string,List<string>)`

[line 507](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L507)

An ALL\_PROFILES block: its build and values only.

### method `ReDefinition.Settings.ModRegistration.ReadValues(ConfigNode,ValueBlock,string,List<string>)`

[line 516](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L516)

A DEFAULTS, PROFILE or ALL\_PROFILES block's build and values: every key but `build` and
the block's own is a setting's name.

### method `ReDefinition.Settings.ModRegistration.ReadSetting(ModRegistration,ConfigNode,string,List<string>,bool)`

[line 533](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L533)

A SETTING block, or with `binding` a KEY block, added to the mod's settings; a later one of the same name
replaces an earlier. Left out where its name, member or a binding's default cannot be used.

### method `ReDefinition.Settings.ModRegistration.ReadDialog(ModRegistration,ConfigNode,string,List<string>)`

[line 685](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L685)

A DIALOG block, added to the mod's dialogs; left out without a usable name, content or row.

### method `ReDefinition.Settings.ModRegistration.ReadSlider(SettingRegistration,ConfigNode,string,List<string>)`

[line 757](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L757)

A setting's min, max and step: a slider only where min and max are both numbers, min not above max.

### method `ReDefinition.Settings.ModRegistration.ReadChoices(SettingRegistration,ConfigNode,string,List<string>)`

[line 799](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L799)

A setting's choices and their labels; choices win over a slider read before them.

### method `ReDefinition.Settings.ModRegistration.ReadBuild(ModRegistration,ConfigNode,string,List<string>)`

[line 832](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L832)

A BUILD block, which needs both its name and has.

### method `ReDefinition.Settings.ModRegistration.ReadDefaults(ModRegistration,ConfigNode,string,List<string>)`

[line 849](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L849)

A DEFAULTS block: its version, build and values.

### method `ReDefinition.Settings.ModRegistration.ReadRequirement(ModRegistration,ConfigNode,string,List<string>)`

[line 858](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L858)

A REQUIRES block: one test with a value it can test, a fix only with check, and a reason the player is
shown.

### method `ReDefinition.Settings.ModRegistration.Last(ConfigNode,string,string,List<string>)`

[line 925](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L925)

The last of a key's values, trimmed; null where it has none or an empty
one. More than one is reported: a patch meant to change it added one.

### method `ReDefinition.Settings.ModRegistration.Bool(ConfigNode,string,string,List<string>)`

[line 936](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L936)

A key's True or False; null where it is missing or neither.

### method `ReDefinition.Settings.ModRegistration.ModName(ConfigNode,string,string,List<string>)`

[line 947](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L947)

A key that names another mod, as leftOutWith and rowUnless do; null where it is missing or no mod's name.

### method `ReDefinition.Settings.ModRegistration.Unknown(ConfigNode,string[],string,List<string>)`

[line 956](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L956)

Each key a node may hold, reported once however often it stands.

### method `ReDefinition.Settings.ModRegistration.TryName(string,T)`

[line 968](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L968)

By name only, case aside: Enum.Parse also takes numbers and lists of
names.

### method `ReDefinition.Settings.ModRegistration.TryTab(string,SettingCategory)`

[line 981](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L981)

A tab by name, among those a row may stand in.

### method `ReDefinition.Settings.ModRegistration.IsNumber(string)`

[line 987](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L987)

Whether the text is a finite number, read invariantly.

### method `ReDefinition.Settings.ModRegistration.IsId(string,bool)`

[line 996](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L996)

A mod's name: lower-case letters, digits and \_; a setting's also
upper-case letters and . -- KSP's own keys, EVE's light volume.

### method `ReDefinition.Settings.ModRegistration.List(string)`

[line 1009](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L1009)

A list separated by commas; `\\,` is a comma inside an entry.

### method `ReDefinition.Settings.ModRegistration.Text(string)`

[line 1035](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ModRegistration.cs#L1035)

A config file's line holds no line break: `\\n` stands for one.

