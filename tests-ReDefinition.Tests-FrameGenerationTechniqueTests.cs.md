# tests/ReDefinition.Tests/FrameGenerationTechniqueTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationTechniqueTests.cs)

### class `ReDefinition.Tests.FrameGenerationTechniqueTests`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationTechniqueTests.cs#L9)

The frame generation row's text for what the proxy's swapchain presents with
(FrameGenerationBridge.TechniqueLabel, from KspFgTechnique): 1 FSR, 2 DLSS,
3 XeSS, with the frames shown per rendered frame while DLSS or XeSS generates.

### method `ReDefinition.Tests.FrameGenerationTechniqueTests.FsrIsNamedWithoutAMultiplier`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationTechniqueTests.cs#L13)

FSR's frame generation is named FSR 3, with no multiplier whatever the proxy reports.

### method `ReDefinition.Tests.FrameGenerationTechniqueTests.DlssShowsItsMultiplierWhileItGenerates`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationTechniqueTests.cs#L21)

DLSS is named with its multiplier while it generates, and alone while it does not.

### method `ReDefinition.Tests.FrameGenerationTechniqueTests.XessShowsItsMultiplierWhileItGenerates`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationTechniqueTests.cs#L30)

XeSS is named with its multiplier up to 4x while it generates; above, the row names it alone.

### method `ReDefinition.Tests.FrameGenerationTechniqueTests.NoneOrAnUnknownTechniqueHasNoName`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FrameGenerationTechniqueTests.cs#L43)

No technique (0) and one the mod does not know have no text.

