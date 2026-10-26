# src/Core/CommandLine.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CommandLine.cs)

## class `ReDefinition.Core.CommandLine`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CommandLine.cs#L7)

The game's command line as ReDefinition reads it: the -redefinition switches that start a probe, a
profiler or a test scene, none of which a player gives. The line is read when asked, never cached.

### method `ReDefinition.Core.CommandLine.Has(string)`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CommandLine.cs#L10)

Whether the switch is on the command line, spelled as given.

### method `ReDefinition.Core.CommandLine.After(string)`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CommandLine.cs#L16)

The word after the switch; null where the switch is not given or is the last word.

