# tests/ReDefinition.Tests/DlssPacketLayoutTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssPacketLayoutTests.cs)

### class `ReDefinition.Tests.DlssPacketLayoutTests`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssPacketLayoutTests.cs#L11)

DLSS's packet and size query as the proxy lays them out (Dlss.h, DlssPacket and
DlssSizeQuery, whose static\_asserts name the same sizes): a mismatch stops DLSS
in the game, and is cheaper found here.

### method `ReDefinition.Tests.DlssPacketLayoutTests.ThePacketIsLaidOutAsTheProxyReadsIt`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssPacketLayoutTests.cs#L15)

DlssPacket's size and the offsets of fields spread over it match DlssPacket in Dlss.h.

### method `ReDefinition.Tests.DlssPacketLayoutTests.TheSizeQueryIsLaidOutAsTheProxyReadsIt`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DlssPacketLayoutTests.cs#L27)

The private SizeQuery's size and field offsets match DlssSizeQuery in Dlss.h.

