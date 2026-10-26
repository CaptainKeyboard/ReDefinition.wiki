# tests/ReDefinition.Tests/DialogRegistrationTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs)

### class `ReDefinition.Tests.DialogFake`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L9)

A mod with a dialog: its content from a static method, and from an
instance that is there only once the mod made it.

### field `ReDefinition.Tests.DialogFake.Instance`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L13)

The instance the mod makes once it is ready, a setting beside the dialog, and how often the content was
asked for.

### field `ReDefinition.Tests.DialogFake.Shown`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L14)

(with the comment of the run above)

### field `ReDefinition.Tests.DialogFake.Opened`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L15)

(with the comment of the run above)

### method `ReDefinition.Tests.DialogFake.Content`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L18)

A static method's content, counting how often it is asked for; the null item is left out.

### method `ReDefinition.Tests.DialogFake.One`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L25)

An instance's content: a single item.

### method `ReDefinition.Tests.DialogFake.Nothing`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L31)

A method that gives nothing, which no dialog can be filled from.

### method `ReDefinition.Tests.DialogFake.WithParameter(int)`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L36)

A method with a parameter, which no dialog can be filled from.

### class `ReDefinition.Tests.DialogRegistrationTests`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L44)

DIALOG blocks: read, checked against the mod's members, and placed as rows
without being settings.

### constant `ReDefinition.Tests.DialogRegistrationTests.Mod`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L48)

DialogFake's registration up to its blocks: one setting in the Devices tab.

### method `ReDefinition.Tests.DialogRegistrationTests.Build(string,List<string>)`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L53)

The registered mod of DialogFake with the given blocks, its problems added to `problems`.

### method `ReDefinition.Tests.DialogRegistrationTests.Dialog(string)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L60)

A DIALOG block with the given lines.

### method `ReDefinition.Tests.DialogRegistrationTests.ADialogIsARowOfItsTabButNoSetting`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L67)

A DIALOG block makes a row of its tab that is no setting: not bundled, with its title, button, heading
and width, its content asked for each time it opens, the null items left out.

### method `ReDefinition.Tests.DialogRegistrationTests.ADialogLetsTheToolbarButtonGoWithoutAWindow`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L103)

A dialog lets ReDefinition take the mod's toolbar button over though the mod has no window; a button
without either is reported and stays.

### method `ReDefinition.Tests.DialogRegistrationTests.AnOrderPutsTheDialogAmongTheSettings`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L121)

An order puts the dialog among the mod's settings in its tab, and a dialog without button, heading or
width takes the defaults: Open ..., its name, the default width.

### method `ReDefinition.Tests.DialogRegistrationTests.AnInstancesDialogWaitsForTheInstance`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L135)

A dialog whose content is an instance's method can be opened only once the mod made the instance.

### method `ReDefinition.Tests.DialogRegistrationTests.ADialogItsBuildCannotOpenIsLeftOut`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L159)

Content that is no method, takes a parameter, is missing or is a field leaves the dialog out, reported
and named among the dropped members; an optional one is left out without a word.

### method `ReDefinition.Tests.DialogRegistrationTests.ADialogNeedsItsContentARowAndANameOfItsOwn`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DialogRegistrationTests.cs#L187)

A dialog without content, without a row, with an unknown row or named like a setting of the mod is left
out and reported; a width out of range falls back to the default, and an unknown key is reported.

