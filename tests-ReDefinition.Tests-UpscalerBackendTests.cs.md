# tests/ReDefinition.Tests/UpscalerBackendTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/UpscalerBackendTests.cs)

## class `ReDefinition.Tests.UpscalerBackendTests`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/UpscalerBackendTests.cs#L11)

The upscaling techniques (UpscalerBackend): their order in the technique row,
their names, and how the row reads and writes them.

### method `ReDefinition.Tests.UpscalerBackendTests.TheRowOffersFsr3DlssAmdAndXessInThatOrder`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/UpscalerBackendTests.cs#L15)

The Upscaler row offers Off and Auto, then FSR 3, DLSS, AMD's FSR and XeSS in that order.

### method `ReDefinition.Tests.UpscalerBackendTests.EachTechniqueHasItsName`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/UpscalerBackendTests.cs#L23)

Each technique's name as the window shows it; the DLL ones say so.

### method `ReDefinition.Tests.UpscalerBackendTests.XessIsWrittenAndReadByName`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/UpscalerBackendTests.cs#L34)

Writing a technique switches the upscaler on and reads back by name; Off switches it off and keeps the
technique chosen.

