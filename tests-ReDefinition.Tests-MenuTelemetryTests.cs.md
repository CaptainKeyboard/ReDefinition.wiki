# tests/ReDefinition.Tests/MenuTelemetryTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/MenuTelemetryTests.cs)

### class `ReDefinition.Tests.MenuTelemetryTests`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/MenuTelemetryTests.cs#L11)

The dashboard's menu page as the mod gives it: the saves from their folders and summaries, KSP's
loading progress, and its keys known in every scene.

### constant `ReDefinition.Tests.MenuTelemetryTests.CareerMeta`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/MenuTelemetryTests.cs#L15)

A career's persistent.loadmeta as KSP writes it.

### method `ReDefinition.Tests.MenuTelemetryTests.Date(double)`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/MenuTelemetryTests.cs#L20)

A stand-in for the game's calendar: the whole seconds of universal time.

### method `ReDefinition.Tests.MenuTelemetryTests.ASavesSummaryGivesItsModeDateAndNumbers`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/MenuTelemetryTests.cs#L27)

From KSP's summary a save gives its mode, date, funds rounded, science, reputation, contracts and
vessels, and the time it was saved in milliseconds; its KSP version only where that differs.

### method `ReDefinition.Tests.MenuTelemetryTests.ASaveWithoutASummaryHasItsNameAndTimeOnly`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/MenuTelemetryTests.cs#L48)

A save without KSP's summary still shows, with its name and when it was saved.

### method `ReDefinition.Tests.MenuTelemetryTests.TheSavesAreTheFoldersWithAPersistentSaveLastPlayedFirst`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/MenuTelemetryTests.cs#L57)

The saves are the folders holding a persistent.sfs, the last saved first; a summary is read again only
once it changed, and a missing saves folder gives none.

### method `ReDefinition.Tests.MenuTelemetryTests.Folder(string,string,DateTime,string)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/MenuTelemetryTests.cs#L91)

Makes a save folder: a persistent.sfs last written at `saved` and, given one, KSP's summary next to it.

### method `ReDefinition.Tests.MenuTelemetryTests.LoadingCountsTheLoadersByTheirWeightAsKspsBarDoes`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/MenuTelemetryTests.cs#L103)

The loading fraction weighs each loader as KSP's loading bar does: the loaders done, plus the current
one's own progress times its weight, over the total; nothing to load is nothing done.

### method `ReDefinition.Tests.MenuTelemetryTests.KspsMainMenuHasTheEndOfItsLoadDialog`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/MenuTelemetryTests.cs#L116)

A save is loaded through the main menu's end of its Load dialog.

### method `ReDefinition.Tests.MenuTelemetryTests.TheMenuKeysAndCommandsAreKnownInEveryScene`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/MenuTelemetryTests.cs#L124)

The menu page's readings and commands are known outside the main menu too: an unknown key is answered
as unknown, so a page opened in another scene would stop asking for it.

### method `ReDefinition.Tests.MenuTelemetryTests.JsonWritesTheSavesAsObjects`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/MenuTelemetryTests.cs#L133)

The JSON writer writes a list of saves as an array of objects, with whole numbers without a point.

