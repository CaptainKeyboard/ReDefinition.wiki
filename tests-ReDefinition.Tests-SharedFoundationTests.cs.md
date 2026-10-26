# tests/ReDefinition.Tests/SharedFoundationTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SharedFoundationTests.cs)

## class `ReDefinition.Tests.SharedFoundationTests`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SharedFoundationTests.cs#L13)

The shared foundation for mods (docs/development/flow-mod-interface.md): the
history reset's rules, the hooks' guarding, the Direct3D 12 packets as the proxy
lays them out, and the wrapper mods copy against the interface.

### method `ReDefinition.Tests.SharedFoundationTests.ACutBeforeTheFrameResetsEveryone`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SharedFoundationTests.cs#L18)

A camera cut found as the frame begins resets the upscaler and the mods in that frame, with its reason;
a frame without one resets nobody.

### method `ReDefinition.Tests.SharedFoundationTests.AModsRequestBeforeTheFrameResetsEveryoneOnce`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SharedFoundationTests.cs#L33)

Requests made before a frame reset everyone once, with the first reason; the frame after resets no one.

### method `ReDefinition.Tests.SharedFoundationTests.ACutAndARequestInOneFrameAreOneReset`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SharedFoundationTests.cs#L50)

A mod's request and a camera cut before the same frame are one reset, the cut's reason going out; the
request is not carried into a later frame.

### method `ReDefinition.Tests.SharedFoundationTests.AResetFoundWhileTheFrameRendersReachesTheModsInTheNextFrameOnly`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SharedFoundationTests.cs#L67)

A reset found while the frame renders resets the upscaler then, and reaches the mods in the next frame
only, without a second upscaler reset.

### method `ReDefinition.Tests.SharedFoundationTests.AHandlerThatThrowsIsRemovedAndTheOthersRun`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SharedFoundationTests.cs#L86)

A handler that throws is reported once under the list's name and removed; the others go on running,
and the same handler added twice is kept once.

### method `ReDefinition.Tests.SharedFoundationTests.TheDirect3D12PacketsAreLaidOutAsTheProxyReadsThem`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SharedFoundationTests.cs#L108)

The Direct3D 12 compute packets' sizes and field offsets match the proxy's.

### method `ReDefinition.Tests.SharedFoundationTests.TheWrapperFindsEveryMemberOfTheInterface`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SharedFoundationTests.cs#L120)

The wrapper mods copy (docs/modders/examples/ReDefinitionApi.cs) finds every member of the interface,
and reports its version and that ReDefinition is installed.

### method `ReDefinition.Tests.SharedFoundationTests.TheWrapperReturnsTheInterfacesValues`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SharedFoundationTests.cs#L131)

The wrapper hands on the interface's values, and an out parameter binds through it.

### method `ReDefinition.Tests.SharedFoundationTests.ReadingTheFrameThroughTheWrapperAllocatesNothing`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SharedFoundationTests.cs#L145)

Reading the frame's values through the wrapper 100 000 times allocates next to nothing: the wrapper
does not box the values, so mods can read them every frame without making garbage.

