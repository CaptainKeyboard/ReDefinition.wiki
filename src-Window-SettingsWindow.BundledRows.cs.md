# src/Window/SettingsWindow.BundledRows.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs)

### class `ReDefinition.Window.SettingsWindow`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L12)

A bundled mod's row: its control over the edit model, by the kind of
setting, and a choice row's list, which a value from outside it joins.

### class `ReDefinition.Window.SettingsWindow.ChoiceRow`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L17)

A choice row's list, which a value from outside the list joins -- in its
place among numbers, else at the front (PlaceAmong): one a mod's own window
set while this one is open, or one a profile hands back.

### field `ReDefinition.Window.SettingsWindow.ChoiceRow.Choices`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L20)

The values the row offers, and their labels where the values are not shown as they are.

### field `ReDefinition.Window.SettingsWindow.ChoiceRow.Labels`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.ChoiceRow.AllChoices`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L24)

The setting's own list, before a requirement limited it: where a
value joining the front finds its label.

### field `ReDefinition.Window.SettingsWindow.ChoiceRow.AllLabels`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.ChoiceRow.Control`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L27)

The row's slider, once it is built.

### field `ReDefinition.Window.SettingsWindow.choiceRows`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L31)

The choice rows of the open window, by their setting's key.

### method `ReDefinition.Window.SettingsWindow.OfferChoice(string,string)`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L35)

A value a choice row does not list joins its list (PlaceAmong), as one
found as the window opened does.

### method `ReDefinition.Window.SettingsWindow.PlaceAmong(string[],string)`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L44)

Where a value joins the choices: in order among numbers that only rise or
only fall, else at the front.

### method `ReDefinition.Window.SettingsWindow.TryNumber(string,double)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L60)

A number in the invariant culture.

### method `ReDefinition.Window.SettingsWindow.InsertAt(string[],int,string)`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L66)

The list with the value inserted at that index.

### method `ReDefinition.Window.SettingsWindow.BundledRow(BundledSetting)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L77)

A bundled setting's row: its name, its control by the setting's kind, its value as shown and its mod; null for
a setting with nothing to draw.

### method `ReDefinition.Window.SettingsWindow.BundledDialogRow(BundledSetting)`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L175)

A mod's dialog (DIALOG): its button where a row's control stands, usable
with the bundling off as well -- it sets nothing -- once what the mod's
method is called on is there.

### method `ReDefinition.Window.SettingsWindow.SafeApplicable(BundledSetting)`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L188)

Whether the mod's dialog can be opened now; false where asking throws.

### method `ReDefinition.Window.SettingsWindow.OpenModDialog(BundledSetting)`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L202)

The mod's content, from its method; one that throws or gives nothing is logged
and opens no dialog.

### method `ReDefinition.Window.SettingsWindow.OpenDialogOverWindow(string,string,float,DialogGUIBase[])`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L226)

A dialog's content under its heading, KSP's Close below it, over the window as its own
dialogs stand; Escape closes it too. A mod's (DIALOG) and ReDefinition's own (ModuleDialog).

### method `ReDefinition.Window.SettingsWindow.SafeChoices(BundledSetting)`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L244)

The setting's choices from the running mod; null where reading them throws (logged).

### method `ReDefinition.Window.SettingsWindow.PendingBool(string)`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L259)

Whether the row's pending value is True.

### method `ReDefinition.Window.SettingsWindow.PendingFloat(string,float)`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L267)

The row's pending value as a number; the fallback where there is none.

### method `ReDefinition.Window.SettingsWindow.Mirrors(float,float,BundledSetting)`

[line 279](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L279)

Whether the slider's value is only what it was set to from the row:
Unity's slider clamps, then rounds whole numbers (Slider.ClampValue).

### method `ReDefinition.Window.SettingsWindow.Stepped(float,BundledSetting)`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L287)

The slider's value on the setting's step from Min, within its range.

### method `ReDefinition.Window.SettingsWindow.ChoiceIndex(string,string[])`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L295)

The slider position of the row's pending value among the choices; 0 where it is none of them.

### method `ReDefinition.Window.SettingsWindow.Display(BundledSetting,string[],string[])`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L305)

The row's pending value as the row shows it; "--" where there is none.

### method `ReDefinition.Window.SettingsWindow.DisplayValue(BundledSetting,string[],string[],string)`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L314)

A value as the row shows it: its choice's label, a percent, a number to the
row's steps, on or off.

### method `ReDefinition.Window.SettingsWindow.Format(float,bool)`

[line 341](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.BundledRows.cs#L341)

A slider's value as the model keeps it: whole, or to two decimals.

