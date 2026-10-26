# tests/ReDefinition.Tests/UpscalerBackendTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/UpscalerBackendTests.cs)

### class `ReDefinition.Tests.UpscalerBackendTests`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/UpscalerBackendTests.cs#L10)

The upscaling techniques (UpscalerBackend): their order in the technique row,
their names, and how the row reads and writes them.

### method `ReDefinition.Tests.UpscalerBackendTests.TheRowOffersFsr3DlssAmdAndXessInThatOrder`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/UpscalerBackendTests.cs#L14)

The Upscaler row offers Off and Auto, then FSR 3, DLSS, AMD's FSR and XeSS in that order.

### method `ReDefinition.Tests.UpscalerBackendTests.EachTechniqueHasItsName`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/UpscalerBackendTests.cs#L22)

Each technique's name as the window shows it; the DLL ones say so.

### method `ReDefinition.Tests.UpscalerBackendTests.XessIsWrittenAndReadByName`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/UpscalerBackendTests.cs#L33)

Writing a technique switches the upscaler on and reads back by name; Off switches it off and keeps the
technique chosen.

