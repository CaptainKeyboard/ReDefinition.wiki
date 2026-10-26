# tests/ReDefinition.Tests/OurModulesTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs)

### class `ReDefinition.Tests.OurModulesTests`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L12)

ReDefinition's own features as modules (OurModules): what a profile's MODULE node sets,
and the rows under General.

### method `ReDefinition.Tests.OurModulesTests.Profile(string)`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L16)

A GRAPHICS\_PROFILE named test holding the given MODULE nodes.

### method `ReDefinition.Tests.OurModulesTests.Upscaler(string)`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L24)

An upscaler MODULE node with the given value lines.

### method `ReDefinition.Tests.OurModulesTests.AProfileSetsTheUpscalerAndItsModeByName`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L31)

A profile's upscaler module switches the upscaler on and sets its mode by its name in any letter case, with
technique Auto taken.

### method `ReDefinition.Tests.OurModulesTests.AModeIsANameNeverANumber`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L45)

A mode given as a number is reported and not taken: the number of a mode is no name a player reads.

### method `ReDefinition.Tests.OurModulesTests.AProfileLeavesTasteAndTheHotkeysToThePlayer`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L60)

A profile sets frame generation but neither the sharpness, which is taste, nor the hotkeys: both are
reported and left as they are.

### method `ReDefinition.Tests.OurModulesTests.AValueDiffersByTheCard`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L79)

A value can differ by the card: the first alternative naming the game's card class is taken, else the
one without classes.

### method `ReDefinition.Tests.OurModulesTests.ACardNoAlternativeIsForGetsNoValue`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L92)

A value with alternatives for some cards and none for all gives nothing on another card, leaving the
setting as it is.

### method `ReDefinition.Tests.OurModulesTests.EveryAlternativeIsCheckedWhateverTheCard`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L103)

Every alternative of a value is checked whatever card the game runs on: a value the setting cannot take,
an unknown card class, and a value for every card that does not stand last are reported.

### method `ReDefinition.Tests.OurModulesTests.AModuleOrASettingThatIsNotThereIsReported`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L119)

A setting a module does not have and a module that does not exist are each reported.

### method `ReDefinition.Tests.OurModulesTests.EveryModuleValueThatDiffersCountsAsASetting`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L134)

Each module value a profile sets that the settings do not hold yet counts as one difference, and
none once the profile is applied.

### method `ReDefinition.Tests.OurModulesTests.OnlyTheFirstProfileSwitchesTheUpscalerOn`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L148)

The profile that makes ReDefinition active switches the upscaler on; once
one is chosen, the switch is the player's, and another profile neither
sets it nor counts it as a difference.

### method `ReDefinition.Tests.OurModulesTests.TheResetKeepsWhatIsNoGraphicsSetting`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L166)

Reset: every setting back to its default, but the player's menu choices; the graphics
settings are the profile's, which the Reset chooses over them.

### method `ReDefinition.Tests.OurModulesTests.TheUpscalingRowsStandInTheirOrder`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L195)

The General tab's own rows stand in their order, by title.

### method `ReDefinition.Tests.OurModulesTests.TheModesRunFromTheSmallestRenderSizeToAAOnly`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L204)

The mode's list runs Auto first, then from Ultra Performance, the smallest render size, to AA only.

### method `ReDefinition.Tests.OurModulesTests.EveryRowOutsideKeysHasAControlTheWindowBuilds`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L218)

The settings window builds a switch, a slider or a list for every own row
of a tab but Keys, whose rows are bindings it builds itself: a binding in
another tab, or a list without its choices, would stop the window from
opening.

### method `ReDefinition.Tests.OurModulesTests.TheFlightUiSwitchesStartOnAndTurnOffAlone`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L242)

Every switch of the flight UI is on as it ships, and each turns off its own
feature alone, which the settings file's change check sees.

