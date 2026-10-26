# tests/ReDefinition.Tests/Fsr3ConstantsLayoutTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fsr3ConstantsLayoutTests.cs)

### class `ReDefinition.Tests.Fsr3ConstantsLayoutTests`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fsr3ConstantsLayoutTests.cs#L14)

FSR 3's constants go to the shaders as one element of a StructuredBuffer
(tools/port\_fsr3\_shaders.py), so the C# struct and the shaders' struct
KspCb\_cbFSR3Upscaler must have the same size. A mismatch gives no error,
only shifted constants.

### constant `ReDefinition.Tests.Fsr3ConstantsLayoutTests.UpscalerConstantsSize`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fsr3ConstantsLayoutTests.cs#L18)

The size in bytes both sides must have.

### method `ReDefinition.Tests.Fsr3ConstantsLayoutTests.TheUpscalerConstantsHaveTheShadersSize`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fsr3ConstantsLayoutTests.cs#L21)

The C# UpscalerConstants marshal to that size.

### method `ReDefinition.Tests.Fsr3ConstantsLayoutTests.TheShadersStructHasTheSameSize`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fsr3ConstantsLayoutTests.cs#L28)

The fields of KspCb\_cbFSR3Upscaler in the ported shader header add up to that size.

### method `ReDefinition.Tests.Fsr3ConstantsLayoutTests.Repository`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/Fsr3ConstantsLayoutTests.cs#L54)

The repository's root, found as the first folder above the test's that holds unity/Assets/ReDefinition.

