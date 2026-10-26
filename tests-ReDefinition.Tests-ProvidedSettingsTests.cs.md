# tests/ReDefinition.Tests/ProvidedSettingsTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs)

### class `ReDefinition.Tests.ProviderFake`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L9)

A mod that answers for its own settings, the way a mod author writes it: no
reference to ReDefinition, members found by name.

### field `ReDefinition.Tests.ProviderFake.Instance`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L12)

The instance the registration's behaviour reaches.

### field `ReDefinition.Tests.ProviderFake.Values`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L15)

The mod's settings by name.

### field `ReDefinition.Tests.ProviderFake.CanTake`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L23)

Whether the mod is ready, how often it saved, and the quality setting's list.

### field `ReDefinition.Tests.ProviderFake.Saves`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Tests.ProviderFake.Lists`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L25)

(with the comment of the run above)

### property `ReDefinition.Tests.ProviderFake.Ready`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L28)

Whether the mod can take values now.

### property `ReDefinition.Tests.ProviderFake.Version`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L34)

The mod's version, which its defaults are checked against.

### method `ReDefinition.Tests.ProviderFake.Read(string)`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L40)

The setting's value by name, null for one the mod does not have.

### method `ReDefinition.Tests.ProviderFake.Write(string,string)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L47)

Takes the value for the setting of that name.

### method `ReDefinition.Tests.ProviderFake.Choices(string)`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L53)

The list the quality setting offers, none for the others.

### method `ReDefinition.Tests.ProviderFake.Save`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L59)

Counts each save the store asks for.

### class `ReDefinition.Tests.ProviderWithoutReadFake`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L66)

A build of that mod without the two members a registration needs of it.

### field `ReDefinition.Tests.ProviderWithoutReadFake.Instance`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L69)

The instance the registration's behaviour reaches.

### method `ReDefinition.Tests.ProviderWithoutReadFake.Save`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L72)

A save routine without Read and Write beside it.

### class `ReDefinition.Tests.RefusingProviderFake`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L78)

A bridge that refuses a value, as a mod may.

### field `ReDefinition.Tests.RefusingProviderFake.Value`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L81)

The one setting the bridge holds.

### method `ReDefinition.Tests.RefusingProviderFake.Read(string)`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L84)

The value of level, null for any other name.

### method `ReDefinition.Tests.RefusingProviderFake.Write(string,string)`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L90)

Takes the value but refuses 9, answering false.

### method `ReDefinition.Tests.RefusingProviderFake.Save`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L98)

Saves nothing: the values live in the field.

### class `ReDefinition.Tests.StaticProviderFake`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L104)

Everything static, and no Ready, Save or Choices: the smallest one.

### field `ReDefinition.Tests.StaticProviderFake.Value`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L107)

The one setting the bridge holds.

### method `ReDefinition.Tests.StaticProviderFake.Read(string)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L110)

The value of detail, null for any other name.

### method `ReDefinition.Tests.StaticProviderFake.Write(string,string)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L116)

Takes the value of detail and ignores any other name.

### class `ReDefinition.Tests.ProvidedSettingsTests`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L124)

A mod's own behaviour: `behaviour` naming a type of the mod instead of one of
ReDefinition's names.

### method `ReDefinition.Tests.ProvidedSettingsTests.Build(string,List<string>)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L128)

The registered mod a MOD\_SETTINGS text makes, its problems added to `problems`.

### constant `ReDefinition.Tests.ProvidedSettingsTests.Head`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L135)

The registration's head: ProviderFake detected, and answering for its settings itself.

### method `ReDefinition.Tests.ProvidedSettingsTests.Only(RegisteredMod,string)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L140)

The mod's setting of that name, failing the test where there is none.

### method `ReDefinition.Tests.ProvidedSettingsTests.Reset`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L149)

A fresh ProviderFake for each test.

### method `ReDefinition.Tests.ProvidedSettingsTests.ASettingWithoutAMemberIsReadAndWrittenByTheMod`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L157)

A setting without a member is read and written through the mod's Read and Write, a True or False value
making it a toggle.

### method `ReDefinition.Tests.ProvidedSettingsTests.AMemberPathStillCountsBesideIt`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L171)

A member path still counts for a setting that has one, beside the ones the mod answers for.

### method `ReDefinition.Tests.ProvidedSettingsTests.TheModsOwnListIsTheRowsList`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L189)

Where the mod gives choices for a setting, the row is a list of them, read again as the mod's list changes.

### method `ReDefinition.Tests.ProvidedSettingsTests.NothingIsReadWhileTheModSaysItIsNotReady`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L205)

Nothing is read and the setting does not apply while the mod's Ready says no.

### method `ReDefinition.Tests.ProvidedSettingsTests.TheModSavesThroughItsOwnMethod`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L223)

Saving calls the mod's own Save, but not while the mod is not ready: the store would count what waits
for it as saved.

### method `ReDefinition.Tests.ProvidedSettingsTests.TheVersionTheModTellsCounts`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L246)

The version the mod's Version gives is the one its defaults are checked against.

### method `ReDefinition.Tests.ProvidedSettingsTests.StaticMembersAloneAreEnough`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L255)

A static type with Read and Write alone is enough to answer for a mod's settings.

### method `ReDefinition.Tests.ProvidedSettingsTests.ABuildWithoutReadAndWriteLeavesTheModOut`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L271)

A behaviour type without Read and Write leaves the mod without settings, and that is reported.

### method `ReDefinition.Tests.ProvidedSettingsTests.AKeyBindingStaysWithReDefinition`

[line 286](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L286)

A key binding stays ReDefinition's to keep, never passed to the mod's Write, with the bundling on or off;
the mod reads it through ReDefinition.Api.Keys.

### method `ReDefinition.Tests.ProvidedSettingsTests.AValueTheModRefusesIsNotTaken`

[line 306](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L306)

A value the mod's Write refuses throws and is not taken; the mod keeps its value.

### method `ReDefinition.Tests.ProvidedSettingsTests.ReadyGatesTheSettingsWithAMemberToo`

[line 330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L330)

The mod's Ready gates a setting with a member path as well: nothing is read while it is not ready.

### method `ReDefinition.Tests.ProvidedSettingsTests.AModThatKeepsValuesInItsFilesNeedsSomewhereToSave`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L348)

A mod that keeps its values in its own files but has no Save is reported: what is set would not last.

### method `ReDefinition.Tests.ProvidedSettingsTests.ASettingWithoutADefaultIsReported`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L361)

A setting the mod answers for needs a default in the registration, and one without is reported.

### method `ReDefinition.Tests.ProvidedSettingsTests.ASettingWithADefaultIsNotReported`

[line 370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L370)

A setting with a default gives no such report.

### method `ReDefinition.Tests.ProvidedSettingsTests.ATypeThatIsNotThereLeavesTheModOut`

[line 380](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProvidedSettingsTests.cs#L380)

A behaviour type the mod does not have leaves the mod without settings, naming the type.

