# tests/ReDefinition.Tests/AutoSettingsTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoSettingsTests.cs)

### class `ReDefinition.Tests.AutoSettingsTests`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoSettingsTests.cs#L11)

What Auto resolves to (AutoSettings): the technique by the card, the mode by the
screen and the height the profile aims for, Ray Reconstruction by the card.

### method `ReDefinition.Tests.AutoSettingsTests.TheTechniqueFollowsTheCard`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoSettingsTests.cs#L16)

DLSS on an RTX where it is usable, FSR 4 on a Radeon RX 7000 or 9000 with AMD's DLL, XeSS on Intel
with its DLL, FSR 3 everywhere else, an RTX without DLSS's file or the proxy included.

### method `ReDefinition.Tests.AutoSettingsTests.TheModeIsTheNearestToTheRenderHeightTheProfileAimsFor(int,int,string,string)`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoSettingsTests.cs#L35)

The table's modes per profile: the target render heights 720, 960, 960, 1200 and 1440
at 1080p, 1440p and 4K; FSR and XeSS, and DLSS without 1.2x.

### method `ReDefinition.Tests.AutoSettingsTests.RayReconstructionStartsAtFullOnAnRtx20Or30AndAtShadowsOnAnRtx40Or50`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoSettingsTests.cs#L56)

On an RTX 20 or 30 Ray Reconstruction runs from the Full raytracing mode up, on an RTX 40 or 50 from
Shadows up.

### method `ReDefinition.Tests.AutoSettingsTests.RayReconstructionNeedsAnRtxWithDlss`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoSettingsTests.cs#L71)

Ray Reconstruction is Auto's only on an RTX with DLSS chosen; FSR, FSR 4 or XeSS rule it out.

### method `ReDefinition.Tests.AutoSettingsTests.ResolveFillsInOnlyWhatIsAuto`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoSettingsTests.cs#L82)

Resolve fills in only the settings left to Auto: a technique the player chose stays, and Ray
Reconstruction follows that technique, not the card's.

### method `ReDefinition.Tests.AutoSettingsTests.TheModeFollowsTheScreenAndTheTechnique`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoSettingsTests.cs#L101)

The same render height gives another mode by the card's technique: on a 1080p screen DLSS takes
NativeAA, having no 1.2x, where FSR 4 takes UltraQuality.

### method `ReDefinition.Tests.AutoSettingsTests.TheRowsReadAndWriteAutoAsAChoice`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoSettingsTests.cs#L118)

The rows read Auto while the flag is set; writing a value clears the flag and writing Auto sets it
again, and switching the upscaler off keeps Auto for when it is on again.

### method `ReDefinition.Tests.AutoSettingsTests.AValueSetByNameIsNoLongerAutos`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoSettingsTests.cs#L151)

A technique, mode or Ray Reconstruction set by name, as the probe's ini shots set them, is no longer
Auto's.

### method `ReDefinition.Tests.AutoSettingsTests.RayReconstructionSetOnByNameRunsInEveryMode`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoSettingsTests.cs#L167)

Ray Reconstruction set on by name runs from the Shadows mode up, every raytracing mode, as the row's On
does.

### method `ReDefinition.Tests.AutoSettingsTests.TheRowsNameWhatAutoIsWhetherOrNotItIsChosen`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoSettingsTests.cs#L179)

Resolve keeps what Auto would choose in ResolvedBackend even where the player chose another technique,
so the row can name it.

### method `ReDefinition.Tests.AutoSettingsTests.AProfileCannotSetTheSingleRaytracingSettings`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoSettingsTests.cs#L192)

A profile sets the raytracing's mode and the DLSS model, but not single raytracing settings such as
the moonlight, nor taste such as the sharpness.

### method `ReDefinition.Tests.AutoSettingsTests.ThePlayersChoicesSurviveTheFile`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/AutoSettingsTests.cs#L203)

What the player chose is kept as set by name: Auto for low latency is taken and an unknown value
refused, and the render height and an Auto flag read back as written.

