# tests/ReDefinition.Tests/CommandLineTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CommandLineTests.cs)

## class `ReDefinition.Tests.CommandLineTests`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CommandLineTests.cs#L7)

The command line reader (src/Core/CommandLine.cs): a switch the test host was not started with is not found.

### method `ReDefinition.Tests.CommandLineTests.ASwitchNotGivenIsAbsent`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/CommandLineTests.cs#L12)

A switch that is not given is reported absent, and nothing follows it; the reader reads the line and
returns, which a reader that called itself would not.

