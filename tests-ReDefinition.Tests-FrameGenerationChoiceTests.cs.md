# tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs)

### class `ReDefinition.Tests.FrameGenerationChoiceTests`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs#L8)

The frame generation row's choices and which of them the technique that runs allows
(FrameGenerationChoice, from the proxy's KspFgLimits).

### method `ReDefinition.Tests.FrameGenerationChoiceTests.Dlss(int,int)`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs#L12)

Limits as DLSS frame generation reports them: its most frames and Dynamic's support (-1: not known).

### method `ReDefinition.Tests.FrameGenerationChoiceTests.TheValuesAreOffTheMultipliersAndDynamic`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs#L19)

The row's values are Off, 2x to 6x and Dynamic; a multiplier's number is its frames, Dynamic's 0, and
Off is no multiplier a setting can hold.

### method `ReDefinition.Tests.FrameGenerationChoiceTests.EverythingIsOfferedWhileTheTechniqueHasSaidNothing`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs#L33)

Every choice is offered and no note shown while the technique has reported nothing.

### method `ReDefinition.Tests.FrameGenerationChoiceTests.DlssOffersUpToWhatItsStateReports`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs#L43)

DLSS offers the multipliers up to the most its state reports, and a larger choice runs as that most.

### method `ReDefinition.Tests.FrameGenerationChoiceTests.DynamicNeedsTheSupportTheStateReports`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs#L56)

Dynamic is offered where the technique supports it and not held against it while that is unknown;
unsupported, it runs as 2x.

### method `ReDefinition.Tests.FrameGenerationChoiceTests.FsrAndXessAreTwoTimesAndNeverDynamic`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs#L65)

FSR offers 2x and XeSS up to its reported most, neither Dynamic.

### method `ReDefinition.Tests.FrameGenerationChoiceTests.TheNoteSaysWhichStepsAreNotOfferedAndWhy`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs#L79)

The note names the steps not offered and why: the package's or the GPU's limit, with how to raise
the package's, FSR's one frame between two, and Dynamic being DLSS's alone; none where all are offered.

### method `ReDefinition.Tests.FrameGenerationChoiceTests.TheTechniqueRowHoldsTheSwitchAndTheMultiplierRowTheMultiplier`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs#L99)

The technique row holds the switch and the technique, the multiplier row the multiplier.

### method `ReDefinition.Tests.FrameGenerationChoiceTests.TheDefaultIsDynamicAndRunsAsTwoTimesWhereItIsNotSupported`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs#L132)

The default is Dynamic, which runs as 2x wherever it is not supported.

### method `ReDefinition.Tests.FrameGenerationChoiceTests.TheNoteSaysWhatDynamicRunsAsWhereItIsNotSupported`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs#L148)

Where Dynamic is chosen but not supported the note says 2x runs instead; for a multiplier it does not.

### method `ReDefinition.Tests.FrameGenerationChoiceTests.TheProfilesSwitchIsStillThereButNotARow`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs#L158)

The switch profiles set is still a setting but no row of the window; the multiplier is a row.

### method `ReDefinition.Tests.FrameGenerationChoiceTests.TheLabelNamesDynamicForDlssOnly`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationChoiceTests.cs#L169)

The label says dynamic only for DLSS; XeSS and FSR keep their own text.

