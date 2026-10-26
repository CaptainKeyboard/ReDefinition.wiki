# tests/ReDefinition.Tests/KspSettingsTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KspSettingsTests.cs)

### class `ReDefinition.Tests.TabsFake`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KspSettingsTests.cs#L10)

A mod whose settings stand in the new tabs: one bundled as usual, one set
directly, one shown as a percentage.

### field `ReDefinition.Tests.TabsFake.Volume`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KspSettingsTests.cs#L13)

The members the registrations below set: a volume from 0 to 1 and a switch.

### field `ReDefinition.Tests.TabsFake.Labels`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KspSettingsTests.cs#L14)

(with the comment of the run above)

### class `ReDefinition.Tests.KspSettingsTests`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KspSettingsTests.cs#L20)

What the registration format gained for KSP's whole settings screen: the
tabs beyond graphics, a group's heading, a percentage, settings set
directly, and a mod whose rows are set directly with the bundling off.

### method `ReDefinition.Tests.KspSettingsTests.Build(string,List<string>)`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KspSettingsTests.cs#L24)

The registered mod a MOD\_SETTINGS text makes, its problems added to `problems`.

### constant `ReDefinition.Tests.KspSettingsTests.Registration`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KspSettingsTests.cs#L32)

A registration of TabsFake setting the mod directly: the volume in the Audio tab as a percentage and
not bundled, the labels in the Gameplay tab.

### method `ReDefinition.Tests.KspSettingsTests.TheNewKeysReachTheSettingAndTheMod`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KspSettingsTests.cs#L41)

The registration's new keys arrive: direct on the mod, and on the settings their section, percent,
bundled (on by default) and the tab each stands in.

### method `ReDefinition.Tests.KspSettingsTests.EveryNewTabIsARowAndAnUnknownOneIsNot`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KspSettingsTests.cs#L64)

Each of the tabs beyond graphics is a row a setting can stand in; an unknown row is reported and the
setting has none.

### method `ReDefinition.Tests.KspSettingsTests.AStepReachesTheSliderAndABadOneIsReported`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KspSettingsTests.cs#L86)

A slider's step reaches the setting; a step of 0, a negative or no number is reported and dropped.

### method `ReDefinition.Tests.KspSettingsTests.APercentageWithoutARangeIsReported`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KspSettingsTests.cs#L104)

A percentage is shown on a slider only, so one without a min and max is reported.

### method `ReDefinition.Tests.KspSettingsTests.ATooltipLineLongerThanTheUpscalersFirstIsBrokenAtASpace`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KspSettingsTests.cs#L117)

Tooltip lines are kept to the length of the upscaler tooltip's first line: one that long stays, a
longer one is broken at a space so no line is longer, and the line breaks already there are kept.

### method `ReDefinition.Tests.KspSettingsTests.AResolutionIsWrittenAndReadAsKspShowsIt`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/KspSettingsTests.cs#L133)

A resolution is written as KSP's settings screen shows it, "3440 x 1440", and read with or without
the spaces; text that is no resolution, or a side of 0, is not read.

