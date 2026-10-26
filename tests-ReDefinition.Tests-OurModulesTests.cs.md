# tests/ReDefinition.Tests/OurModulesTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs)

## class `ReDefinition.Tests.OurModulesTests`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L14)

ReDefinition's own features as modules (OurModules): what a profile's MODULE node sets,
and the rows under General.

### method `ReDefinition.Tests.OurModulesTests.Profile(string)`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L18)

A GRAPHICS\_PROFILE named test holding the given MODULE nodes.

### method `ReDefinition.Tests.OurModulesTests.Upscaler(string)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L26)

An upscaler MODULE node with the given value lines.

### method `ReDefinition.Tests.OurModulesTests.AProfileSetsTheUpscalerAndItsModeByName`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L33)

A profile's upscaler module switches the upscaler on and sets its mode by its name in any letter case, with
technique Auto taken.

### method `ReDefinition.Tests.OurModulesTests.AModeIsANameNeverANumber`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L47)

A mode given as a number is reported and not taken: the number of a mode is no name a player reads.

### method `ReDefinition.Tests.OurModulesTests.AProfileLeavesTasteAndTheHotkeysToThePlayer`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L62)

A profile sets frame generation but neither the sharpness, which is taste, nor the hotkeys: both are
reported and left as they are.

### method `ReDefinition.Tests.OurModulesTests.AValueDiffersByTheCard`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L81)

A value can differ by the card: the first alternative naming the game's card class is taken, else the
one without classes.

### method `ReDefinition.Tests.OurModulesTests.ACardNoAlternativeIsForGetsNoValue`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L94)

A value with alternatives for some cards and none for all gives nothing on another card, leaving the
setting as it is.

### method `ReDefinition.Tests.OurModulesTests.EveryAlternativeIsCheckedWhateverTheCard`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L105)

Every alternative of a value is checked whatever card the game runs on: a value the setting cannot take,
an unknown card class, and a value for every card that does not stand last are reported.

### method `ReDefinition.Tests.OurModulesTests.AModuleOrASettingThatIsNotThereIsReported`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L121)

A setting a module does not have and a module that does not exist are each reported.

### method `ReDefinition.Tests.OurModulesTests.EveryModuleValueThatDiffersCountsAsASetting`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L136)

Each module value a profile sets that the settings do not hold yet counts as one difference, and
none once the profile is applied.

### method `ReDefinition.Tests.OurModulesTests.OnlyTheFirstProfileSwitchesTheUpscalerOn`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L150)

The profile that makes ReDefinition active switches the upscaler on; once
one is chosen, the switch is the player's, and another profile neither
sets it nor counts it as a difference.

### method `ReDefinition.Tests.OurModulesTests.TheResetKeepsWhatIsNoGraphicsSetting`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L168)

Reset: every setting back to its default, but the player's menu choices; the graphics
settings are the profile's, which the Reset chooses over them.

### method `ReDefinition.Tests.OurModulesTests.TheUpscalingRowsStandInTheirOrder`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L197)

The General tab's own rows stand in their order, by title.

### method `ReDefinition.Tests.OurModulesTests.TheModesRunFromTheSmallestRenderSizeToAAOnly`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L206)

The mode's list runs Auto first, then from Ultra Performance, the smallest render size, to AA only.

### method `ReDefinition.Tests.OurModulesTests.EveryRowOutsideKeysHasAControlTheWindowBuilds`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L220)

The settings window builds a switch, a slider or a list for every own row
of a tab but Keys, whose rows are bindings it builds itself. A binding in
another tab, or a list without its choices, would stop the window from
opening.

### method `ReDefinition.Tests.OurModulesTests.TheFlightUiSwitchesStartOnAndTurnOffAlone`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/OurModulesTests.cs#L244)

Every switch of the flight UI is on as it ships, and each turns off its own
feature alone, which the settings file's change check sees.

