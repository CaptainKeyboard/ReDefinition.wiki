# src/Window/SettingsWindow/SettingsWindow.BundledRows.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs)

## class `ReDefinition.Window.SettingsWindow`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L13)

A bundled mod's row: its control over the edit model, by the kind of
setting, and a choice row's list, which a value from outside it joins.

### field `ReDefinition.Window.SettingsWindow.ChoiceRow.Choices`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L21)

The values the row offers, and their labels where the values are not shown as they are.

### field `ReDefinition.Window.SettingsWindow.ChoiceRow.Labels`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L22)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.ChoiceRow.AllChoices`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L25)

The setting's own list, before a requirement limited it: where a
value joining the front finds its label.

### field `ReDefinition.Window.SettingsWindow.ChoiceRow.AllLabels`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.ChoiceRow.Control`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L28)

The row's slider, once it is built.

### field `ReDefinition.Window.SettingsWindow.choiceRows`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L32)

The choice rows of the open window, by their setting's key.

### method `ReDefinition.Window.SettingsWindow.OfferChoice(string,string)`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L36)

A value a choice row does not list joins its list (PlaceAmong), as one
found as the window opened does.

### method `ReDefinition.Window.SettingsWindow.PlaceAmong(string[],string)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L45)

Where a value joins the choices: in order among numbers that only rise or
only fall, else at the front.

### method `ReDefinition.Window.SettingsWindow.TryNumber(string,double)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L61)

A number in the invariant culture.

### method `ReDefinition.Window.SettingsWindow.InsertAt(string[],int,string)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L67)

The list with the value inserted at that index.

### method `ReDefinition.Window.SettingsWindow.BundledRow(BundledSetting)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L78)

A bundled setting's row: its name, its control by the setting's kind, its value as shown and its mod; null for
a setting with nothing to draw.

### method `ReDefinition.Window.SettingsWindow.BundledDialogRow(BundledSetting)`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L176)

A mod's dialog (DIALOG): its button where a row's control stands, usable
with the bundling off as well -- it sets nothing -- once what the mod's
method is called on is there.

### method `ReDefinition.Window.SettingsWindow.SafeApplicable(BundledSetting)`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L189)

Whether the mod's dialog can be opened now; false where asking throws.

### method `ReDefinition.Window.SettingsWindow.OpenModDialog(BundledSetting)`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L203)

The mod's content, from its method; one that throws or gives nothing is logged
and opens no dialog.

### method `ReDefinition.Window.SettingsWindow.OpenDialogOverWindow(string,string,float,DialogGUIBase[])`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L227)

A dialog's content under its heading, KSP's Close below it, over the window as its own
dialogs stand; Escape closes it too. A mod's (DIALOG) and ReDefinition's own (ModuleDialog).

### method `ReDefinition.Window.SettingsWindow.SafeChoices(BundledSetting)`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L245)

The setting's choices from the running mod; null where reading them throws (logged).

### method `ReDefinition.Window.SettingsWindow.PendingBool(string)`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L260)

Whether the row's pending value is True.

### method `ReDefinition.Window.SettingsWindow.PendingFloat(string,float)`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L268)

The row's pending value as a number; the fallback where there is none.

### method `ReDefinition.Window.SettingsWindow.Mirrors(float,float,BundledSetting)`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L280)

Whether the slider's value is only what it was set to from the row:
Unity's slider clamps, then rounds whole numbers (Slider.ClampValue).

### method `ReDefinition.Window.SettingsWindow.Stepped(float,BundledSetting)`

[line 288](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L288)

The slider's value on the setting's step from Min, within its range.

### method `ReDefinition.Window.SettingsWindow.ChoiceIndex(string,string[])`

[line 296](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L296)

The slider position of the row's pending value among the choices; 0 where it is none of them.

### method `ReDefinition.Window.SettingsWindow.Display(BundledSetting,string[],string[])`

[line 306](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L306)

The row's pending value as the row shows it; "--" where there is none.

### method `ReDefinition.Window.SettingsWindow.DisplayValue(BundledSetting,string[],string[],string)`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L315)

A value as the row shows it: its choice's label, a percent, a number to the
row's steps, on or off.

### method `ReDefinition.Window.SettingsWindow.Format(float,bool)`

[line 342](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L342)

A slider's value as the model keeps it: whole, or to two decimals.

## class `ReDefinition.Window.SettingsWindow.ChoiceRow`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs#L18)

A choice row's list, which a value from outside the list joins.
The value takes its place among numbers, else the front (PlaceAmong).
Such a value is one a mod's own window set while this one is open, or one a profile hands back.

