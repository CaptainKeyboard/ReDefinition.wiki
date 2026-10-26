# tests/ReDefinition.Tests/FramePacketLayoutTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FramePacketLayoutTests.cs)

### class `ReDefinition.Tests.FramePacketLayoutTests`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FramePacketLayoutTests.cs#L10)

The frame packet as the proxy lays it out (FrameGeneration.h, FramePacket,
whose static\_asserts name the same sizes): a mismatch turns frame generation
off in the game, and is cheaper found here.

### method `ReDefinition.Tests.FramePacketLayoutTests.ThePacketIsLaidOutAsTheProxyReadsIt`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FramePacketLayoutTests.cs#L14)

FramePacket's size and the offsets of its four matrices match FramePacket in FrameGeneration.h.

### method `ReDefinition.Tests.FramePacketLayoutTests.TheMatricesTravelWithThePacket`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/FramePacketLayoutTests.cs#L27)

The matrix arrays are marshalled inline: written to memory, a matrix's sixteen floats stand at its
offset, where the proxy reads them, not a pointer to them.

