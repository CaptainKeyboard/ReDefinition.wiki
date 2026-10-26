# tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs)

## class `ReDefinition.Tests.TechniqueAvailabilityTests`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs#L11)

Which buttons of the upscaler and frame generation rows are greyed out (the card or the proxy rules the
technique out) and which wait for files (lit; choosing them opens the download) -- TechniqueAvailability.

### method `ReDefinition.Tests.TechniqueAvailabilityTests.Gpu(GpuClass)`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs#L15)

Facts for the card given with the proxy present and every technique offered, nothing missing.

### method `ReDefinition.Tests.TechniqueAvailabilityTests.DlssNeedsAnRtxAndTheProxy`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs#L25)

DLSS is offered on an RTX where the proxy offers it; on a Radeon it is not this card's, and without
the proxy the reason names it.

### method `ReDefinition.Tests.TechniqueAvailabilityTests.AMissingFileDoesNotGreyATechniqueOutItMakesItWaitForTheDownload`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs#L37)

A missing DLL does not grey a technique out: it stays lit and waits for its download, while FSR 3 and
Auto need nothing.

### method `ReDefinition.Tests.TechniqueAvailabilityTests.Fsr4RunsOnARadeon7000Or9000Only`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs#L52)

FSR 4 runs only on a Radeon RX 7000 or 9000; without AMD's DLL it stays lit and waits for it.

### method `ReDefinition.Tests.TechniqueAvailabilityTests.DlssFrameGenerationOnAnRtx30WaitsForThePackageAndStreamline`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs#L67)

DLSS frame generation on an RTX 30 is lit but waits for the package and NVIDIA's files, then for
Streamline's files alone; an RTX 40 needs no package.

### method `ReDefinition.Tests.TechniqueAvailabilityTests.NoFrameGenerationButOffWithoutTheProxyAndNoDlssOffARadeon`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs#L85)

Without the proxy only Off can be chosen, and DLSS frame generation is greyed out on a Radeon.

### method `ReDefinition.Tests.TechniqueAvailabilityTests.FsrFrameGenerationNamesTheMissingRuntimeThatComesWithReDefinition`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs#L98)

Without its runtime FSR frame generation is greyed out naming the DLL, which comes with ReDefinition;
DLSS and XeSS need neither it nor a swapchain that generates now, and with none of the three Auto says why.

### method `ReDefinition.Tests.TechniqueAvailabilityTests.AutoFrameGenerationIsTheCardsOwnWhereItRunsAndTheNextOneElse`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs#L123)

Auto takes the card's own frame generation where it runs with nothing to fetch, else the next that
does: on an RTX DLSS, then FSR, then XeSS; on an Intel card XeSS, then FSR; on a Radeon FSR.

### method `ReDefinition.Tests.TechniqueAvailabilityTests.XessFrameGenerationWaitsForIntelsFiles`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs#L148)

XeSS frame generation stays lit without Intel's files and waits for their download.

### method `ReDefinition.Tests.TechniqueAvailabilityTests.Running(int,int,int)`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs#L159)

The limits the proxy reports for the technique that runs: its kind, its most frames, Dynamic's support.

### method `ReDefinition.Tests.TechniqueAvailabilityTests.TheStepsFollowTheTechniqueThatRuns`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs#L166)

The steps follow the limits the running technique reports: DLSS up to its most and Dynamic only with
the driver that supports it, FSR one generated frame between two and no Dynamic.

### method `ReDefinition.Tests.TechniqueAvailabilityTests.AChosenTechniqueThatIsNotRunningYetIsJudgedByWhatItDoesEverywhere`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs#L184)

A technique chosen but not running yet is judged by what it allows everywhere: DLSS every step and
Dynamic, FSR one frame between two, XeSS up to 4x.

### method `ReDefinition.Tests.TechniqueAvailabilityTests.NothingIsGreyedBeforeTheTechniqueHasSaidWhatItAllows`

[line 195](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TechniqueAvailabilityTests.cs#L195)

No step is greyed out while no technique has reported what it allows.

