# src/Window/KspSettingsSection.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs)

### class `ReDefinition.Window.KspSettingsSection`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L37)

A ReDefinition section in KSP's own settings dialog -- the one the pause
menus of flight and the space centre open -- at the end of its graphics
part.

Added the way KSPCommunityFixes adds its section to the gameplay part
(Internal/PatchSettings.cs there): a Harmony postfix on the section's
DrawMiniSettings that appends KSP's own dialog elements, laid out like
KSP's own graphics rows. Built from those rather than drawn with IMGUI,
so a UI theme such as ZTheme, which replaces KSP's UI textures by name,
covers it as it covers the rest of the dialog.

KSP's own graphics section copies its values in GetSettings, edits the
copies, and commits them in ApplySettings, which the dialog calls on Apply
and Accept and never on Cancel. This section does the same, and keeps its
copies per section instance, so a dialog never sees another dialog's
half-edited values.

The main menu's settings screen has no section: its controls are prefabs
that bind by name to fields of GameSettings; the one stock exception, the
TrackIR toggle, has a control class and prefab of its own.

Harmony is a requirement (src/KspAssemblyInfo.cs): KSP does not load this
mod without it.

### constant `ReDefinition.Window.KspSettingsSection.HarmonyId`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L41)

The Harmony id of the three postfixes on VideoSettings.

### constant `ReDefinition.Window.KspSettingsSection.NameWidth`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L46)

KSP's graphics rows (VideoSettings.DrawMiniSettings): a 150 wide
name, the control, and for sliders a 30 gap and an 80 wide value.
Toggles at 150 with their state as text, as KSPCF's are.

### constant `ReDefinition.Window.KspSettingsSection.Locked`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L49)

A tooltip's last line while the row waits for a graphics profile.

### constant `ReDefinition.Window.KspSettingsSection.ControlWidth`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L52)

The control's width, for sliders the gap to the value and the value's width, and a row's height.

### constant `ReDefinition.Window.KspSettingsSection.ValueGap`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L53)

(with the comment of the run above)

### constant `ReDefinition.Window.KspSettingsSection.ValueWidth`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L54)

(with the comment of the run above)

### constant `ReDefinition.Window.KspSettingsSection.RowHeight`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L55)

(with the comment of the run above)

### constant `ReDefinition.Window.KspSettingsSection.LocEnabled`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L58)

KSP's own strings for a toggle's state, as KSPCF uses them.

### constant `ReDefinition.Window.KspSettingsSection.LocDisabled`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L59)

(with the comment of the run above)

### class `ReDefinition.Window.KspSettingsSection.Edit`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L65)

What the dialog was given and what the player has made of it so far.
The controls read and write After through this object, so After can
be replaced after an Apply without rebuilding the controls.
Also the settings window's (SettingsWindow), which edits the same way.

### field `ReDefinition.Window.KspSettingsSection.Edit.Before`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L68)

The settings as the dialog opened, and the copy the controls edit.

### field `ReDefinition.Window.KspSettingsSection.Edit.After`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Window.KspSettingsSection.Edit.ProfileChosen`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L74)

Whether a graphics profile is chosen for these rows -- here the one
applied; in the settings window the one its rows were filled from.
Without one, ReDefinition's own rows cannot be changed.

### field `ReDefinition.Window.KspSettingsSection.Edits`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L78)

Each graphics section's own copies, dropped with the section.

### method `ReDefinition.Window.KspSettingsSection.Awake`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L82)

Adds the section to KSP's dialog once at startup, then goes; a failure is logged and leaves KSP's dialog as it is.

### method `ReDefinition.Window.KspSettingsSection.Patch`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L100)

All three or none, so a section that is drawn is also committed: every
target is looked up before the first patch, and a failure half way takes
back what was done.

### method `ReDefinition.Window.KspSettingsSection.GetSettingsPostfix(VideoSettings)`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L134)

GetSettings: the section's copies taken from the add-on's settings now.

### method `ReDefinition.Window.KspSettingsSection.DrawMiniSettingsPostfix(VideoSettings,DialogGUIBase[])`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L152)

DrawMiniSettings: ReDefinition's rows appended after KSP's graphics rows.

### method `ReDefinition.Window.KspSettingsSection.ApplySettingsPostfix(VideoSettings)`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L172)

ApplySettings: the copy committed through the add-on, and the copies taken afresh from what came of it.

### struct `ReDefinition.Window.KspSettingsSection.Layout`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L204)

The widths of a row: KSP's own graphics rows, or those of ReDefinition's
settings window, whose rows end in a grey column naming where each
comes from -- so that these line up with the other mods' rows there.

### field `ReDefinition.Window.KspSettingsSection.Layout.Marked`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L208)

Where given: the name a row shows, marked while its change waits
for Apply (the settings window's rows; KSP's dialog has none).

### field `ReDefinition.Window.KspSettingsSection.Layout.Default`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L212)

Where given: the chosen profile's value of a row, shown as such, where the
row holds another; null where it holds the profile's or no profile is chosen
(the settings window: a mark at the name, "Default: X" in the tooltip).

### field `ReDefinition.Window.KspSettingsSection.Layout.Name`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L215)

The widths of the name, the control, the gap before the value and the value.

### field `ReDefinition.Window.KspSettingsSection.Layout.Control`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L216)

(with the comment of the run above)

### field `ReDefinition.Window.KspSettingsSection.Layout.ValueGap`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L217)

(with the comment of the run above)

### field `ReDefinition.Window.KspSettingsSection.Layout.Value`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L218)

(with the comment of the run above)

### field `ReDefinition.Window.KspSettingsSection.Layout.Source`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L220)

Null: no source column.

### field `ReDefinition.Window.KspSettingsSection.Layout.SourceWidth`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L221)

(with the comment of the run above)

### field `ReDefinition.Window.KspSettingsSection.DialogLayout`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L225)

KSP's own graphics rows' widths.

### method `ReDefinition.Window.KspSettingsSection.Rows(Edit,bool)`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L236)

For KSP's own dialog, under a heading of its own and over a button to
the settings window, where the bundled mods' rows, the profiles and the
key bindings are. This dialog holds ReDefinition's own rows only.

### method `ReDefinition.Window.KspSettingsSection.OpenWindow`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L260)

The dialog stays where it is: closing the window leaves the player in
KSP's settings, as they were.

### method `ReDefinition.Window.KspSettingsSection.Rows(Edit,Layout)`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L275)

Shared with the settings window, which lays them out its own way: every
setting of ReDefinition's modules (OurModules) in the order their rows stand, a
switch without a value column, a slider or a list with one.

### method `ReDefinition.Window.KspSettingsSection.Rows(Edit,Layout,SettingCategory,bool)`

[line 282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L282)

The rows of one tab: the upscaler's under General, the flight UI's under
Gameplay, the scaling under Mods / Toolbar.

### method `ReDefinition.Window.KspSettingsSection.RadioRow(Edit,Layout,ModuleSetting,Func<string>)`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L309)

A choice as a row of buttons under its name, one lit (a technique to pick, not a step to move
along): a button the setting cannot take now is greyed out, and its tooltip says why. The
chosen value stands at the name's right, as a slider's does.

### method `ReDefinition.Window.KspSettingsSection.Control(Edit,ModuleSetting,float)`

[line 374](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L374)

Read from and written into edit.After, which an Apply replaces without
the controls being built again.

### method `ReDefinition.Window.KspSettingsSection.IsOn(Edit,ModuleSetting)`

[line 414](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L414)

Whether a switch's edited value is True.

### method `ReDefinition.Window.KspSettingsSection.Number(Edit,ModuleSetting)`

[line 421](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L421)

A slider's edited value; its minimum where the value is no number.

### method `ReDefinition.Window.KspSettingsSection.Snapped(float,ModuleSetting)`

[line 431](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L431)

Cut into the setting's steps as the slider moves: the sharpness in
twentieths.

### method `ReDefinition.Window.KspSettingsSection.ChoiceIndex(Edit,ModuleSetting)`

[line 438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L438)

The slider position of the edited value among the choices; 0 where it is none of them.

### method `ReDefinition.Window.KspSettingsSection.Shown(Edit,ModuleSetting)`

[line 447](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L447)

The value column's text: LabelWith, Label or the value itself.

### field `ReDefinition.Window.KspSettingsSection.enabledText`

[line 455](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L455)

Looked up once rather than each time the dialog refreshes a label.

### field `ReDefinition.Window.KspSettingsSection.disabledText`

[line 456](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L456)

(with the comment of the run above)

### method `ReDefinition.Window.KspSettingsSection.StateText(bool)`

[line 459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L459)

KSP's own words for a switch that is on or off, in the game's language.

### method `ReDefinition.Window.KspSettingsSection.Row(Layout,string,DialogGUIBase,Func<string>,Func<string>)`

[line 470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L470)

One row: the name, the control, and the value and source columns where the layout has them.

### method `ReDefinition.Window.KspSettingsSection.NoValue`

[line 498](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L498)

An empty value column.

### method `ReDefinition.Window.KspSettingsSection.ModeName(Fsr3Upscaler.QualityMode)`

[line 504](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs#L504)

Shared with the diagnostics window, so both views name a mode alike.

