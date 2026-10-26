# tests/ReDefinition.Tests/DashboardTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DashboardTests.cs)

### class `ReDefinition.Tests.DashboardTests`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DashboardTests.cs#L11)

The dashboard's parts free of the game: its settings and rows, the JSON it speaks and the QR
code a phone opens it with.

### constant `ReDefinition.Tests.DashboardTests.PhoneAddress`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DashboardTests.cs#L15)

A phone's address as the QR code carries it: host, port and the key, 40 bytes.

### method `ReDefinition.Tests.DashboardTests.TheDashboardOpensOnTheNetworkAsItShipsAndItsKeyIsMadeAtTheFirstStart`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DashboardTests.cs#L19)

As shipped the dashboard is open on the network and has no key yet: the server makes one at its first
start.

### method `ReDefinition.Tests.DashboardTests.ResetKeepsTheKeyThePhonesHold`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DashboardTests.cs#L28)

A reset keeps the key the paired phones hold, so they stay connected, and turns the network back on.

### method `ReDefinition.Tests.DashboardTests.ApplyLeavesAKeyMadeWhileTheWindowWasOpen`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DashboardTests.cs#L38)

The window's Apply copies what it changed: a key the server made meanwhile is not taken back.

### method `ReDefinition.Tests.DashboardTests.TheSwitchAndTheConnectButtonStandInDevicesUnderDashboard`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DashboardTests.cs#L55)

The Devices tab has the network switch and the Connect button in its Dashboard section, the switch
needing no profile; the General tab has no dialog rows.

### method `ReDefinition.Tests.DashboardTests.JsonReadsWhatADashboardSends`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DashboardTests.cs#L72)

The JSON reader takes a dashboard's message: arrays of strings, numbers as doubles, and empty arrays.

### method `ReDefinition.Tests.DashboardTests.JsonWritesNumbersInvariantlyAndEscapesText`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DashboardTests.cs#L84)

The JSON sent to the page writes numbers with a point under a German culture too, and escapes quotes in
text.

### method `ReDefinition.Tests.DashboardTests.TheQrCodeIsTheSmallestVersionThatHoldsTheAddress`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DashboardTests.cs#L104)

The address's 40 bytes need version 3 at level M: 29 modules a side.

### method `ReDefinition.Tests.DashboardTests.TheQrCodeHasItsFinderPatternsAndTiming`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DashboardTests.cs#L113)

The code's three finder patterns stand in their corners as rings of seven modules, and the timing
row and column alternate between them.

### method `ReDefinition.Tests.DashboardTests.TheQrCodeSaysLevelMAndMaskZero`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DashboardTests.cs#L136)

Level M with mask 0: the format's 15 bits are 101010000010010 (ISO/IEC 18004, table C.1). Next
to the top left finder they run from the least significant bit down column 8 -- rows 0 to 5,
7 and 8 -- then along row 8 from column 7 to 0.

