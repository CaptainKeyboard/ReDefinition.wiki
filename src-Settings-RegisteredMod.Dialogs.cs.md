# src/Settings/RegisteredMod.Dialogs.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.Dialogs.cs)

### class `ReDefinition.Settings.RegisteredMod`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.Dialogs.cs#L10)

A mod's dialogs (DIALOG): a row with a button that opens one, drawn by
ReDefinition's window around the content the mod's method hands it. They hold
no value, so they stand apart from the settings: no profile, reset, store or
restore meets them.

### property `ReDefinition.Settings.RegisteredMod.Dialogs`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.Dialogs.cs#L13)

The dialogs this build offers, as rows.

### method `ReDefinition.Settings.RegisteredMod.Dialog(string)`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.Dialogs.cs#L19)

The dialog of that name; null where this build offers none.

### method `ReDefinition.Settings.RegisteredMod.AddDialog(DialogRegistration,string,List<string>)`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.Dialogs.cs#L30)

The content method checked against the build installed: one that is not
there, takes parameters or returns no dialog content is left out as a
setting's member is.

### method `ReDefinition.Settings.RegisteredMod.IsContent(Type)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.Dialogs.cs#L73)

Whether a content method's return type is a DialogGUIBase or a sequence of them.

### method `ReDefinition.Settings.RegisteredMod.Content(object)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/RegisteredMod.Dialogs.cs#L80)

The content method's result as an array, nulls left out; null for anything else.

