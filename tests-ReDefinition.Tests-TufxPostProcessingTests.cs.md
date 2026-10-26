# tests/ReDefinition.Tests/TufxPostProcessingTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TufxPostProcessingTests.cs)

### class `ReDefinition.Tests.TufxPostProcessingTests`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TufxPostProcessingTests.cs#L7)

Which of TUFX's post-processing effects are drawn after the upscaler (TufxPostProcessing).

### method `ReDefinition.Tests.TufxPostProcessingTests.TonemappingBloomAndTheLensEffectsGoAfterFsr`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TufxPostProcessingTests.cs#L12)

TUFX's tonemapping and colour grading, bloom and the lens and camera effects are drawn after the
upscaler, at display resolution.

### method `ReDefinition.Tests.TufxPostProcessingTests.OcclusionReflectionsAndExposureStayBeforeFsr`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TufxPostProcessingTests.cs#L25)

Ambient occlusion, screen-space reflections and auto exposure work on the scene at render resolution
and stay before the upscaler.

### method `ReDefinition.Tests.TufxPostProcessingTests.AnotherModsEffectGoesWhereItInjectsItself`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TufxPostProcessingTests.cs#L34)

An effect from another mod is drawn after the upscaler only where it injects itself after the stack;
a built-in name counts only for PostProcessing's own effects.

