# tests/ReDefinition.Tests/UiScaleDefaultTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/UiScaleDefaultTests.cs)

### class `ReDefinition.Tests.UiScaleDefaultTests`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/UiScaleDefaultTests.cs#L7)

KSP's UI scale default by the screen's height (KspBehaviour.Default).

### method `ReDefinition.Tests.UiScaleDefaultTests.FullHdAndBelowKeepKspsOwnHundredPercent`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/UiScaleDefaultTests.cs#L11)

Below 1440 lines the default stays KSP's own 100 %.

### method `ReDefinition.Tests.UiScaleDefaultTests.From1440LinesItIsOneAndAHalf`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/UiScaleDefaultTests.cs#L20)

From 1440 lines up to below 2160 the default is 150 %.

### method `ReDefinition.Tests.UiScaleDefaultTests.From4kItIsTwo`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/UiScaleDefaultTests.cs#L28)

From 2160 lines (4K) the default is 200 %.

