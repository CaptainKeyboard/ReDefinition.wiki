# tests/ReDefinition.Tests/DlssModelTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssModelTests.cs)

## class `ReDefinition.Tests.DlssModelTests`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssModelTests.cs#L14)

The DLSS model setting (DlssModel): which preset each model asks NVIDIA for, its
default, its row, and what the bundled profiles choose.

### method `ReDefinition.Tests.DlssModelTests.EachModelIsItsPreset`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssModelTests.cs#L18)

Default leaves the choice to NGX; each other model is its preset, in every mode.

### method `ReDefinition.Tests.DlssModelTests.NvidiasChoiceIsTheDefault`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssModelTests.cs#L28)

A fresh install leaves the model to NVIDIA.

### method `ReDefinition.Tests.DlssModelTests.DefaultStandsFirstThenKMAndL`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssModelTests.cs#L35)

The row offers Default first, then K, M and L, and counts as quality, which profiles set.

### method `ReDefinition.Tests.DlssModelTests.OnlyDlssOffersIt`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssModelTests.cs#L44)

The model's row can be changed only while DLSS is the technique.

### method `ReDefinition.Tests.DlssModelTests.AProfileSetsItByName`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssModelTests.cs#L53)

A profile's upscaler module sets the model by its name.

### method `ReDefinition.Tests.DlssModelTests.TheBundledProfilesChooseLForUltraAndMaxOnTheNewerCards`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssModelTests.cs#L69)

Ultra and Max take the sharpest model, the others keep NVIDIA's choice; the RTX 20 and 30,
whose tensor cores take the larger models dearly, take K in every profile.

### method `ReDefinition.Tests.DlssModelTests.TheBundledProfilesSetTheUpscalerFrameGenerationLatencyAndRaytracing`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssModelTests.cs#L86)

The table of defaults (.local/plans/settings-defaults.md) for what the bundled
profiles set of ReDefinition's own modules.

### method `ReDefinition.Tests.DlssModelTests.Chosen(string,GpuClass,string,string)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssModelTests.cs#L114)

The value the bundled profile of that name sets for a module's setting on the card class given, or null
where it sets none; the profile must read without problems.

### method `ReDefinition.Tests.DlssModelTests.Repository`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssModelTests.cs#L133)

The repository's root, found as the first folder above the test's that holds GameData/ReDefinition.

