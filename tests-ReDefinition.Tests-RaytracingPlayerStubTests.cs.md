# tests/ReDefinition.Tests/RaytracingPlayerStubTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RaytracingPlayerStubTests.cs)

### class `ReDefinition.Tests.RaytracingPlayerStubTests`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RaytracingPlayerStubTests.cs#L11)

The raytracing test player compiles the FSR 3 port without the rig and takes the
one value the port reads from a stub (tests/RaytracingPlayer/.../UpscalerRigStub.cs).

### method `ReDefinition.Tests.RaytracingPlayerStubTests.TheStubHasTheRigsMaximumSharpness`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RaytracingPlayerStubTests.cs#L16)

The stub's MaximumSharpness, read from its source, equals UpscalerRig.MaximumSharpness: otherwise the
test player would sharpen differently from the game.

