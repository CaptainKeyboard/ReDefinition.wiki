# src/Core/CompatibilityLog.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CompatibilityLog.cs)

## class `ReDefinition.Core.CompatibilityLog`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CompatibilityLog.cs#L11)

Warnings from the classes that adjust other mods at run time. A few of
each kind at most are logged, so a failure repeated at every mode change cannot flood
the log. They are counted per kind, so one kind failing cannot silence
another.

### constant `ReDefinition.Core.CompatibilityLog.PerKind`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CompatibilityLog.cs#L14)

How many warnings each kind writes, and how many each kind has written so far.

### field `ReDefinition.Core.CompatibilityLog.Counts`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CompatibilityLog.cs#L15)

(with the comment of the run above)

### method `ReDefinition.Core.CompatibilityLog.Warn(string,string)`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CompatibilityLog.cs#L18)

Writes the warning unless its kind has used up its three; the last one says that further ones are dropped.

### method `ReDefinition.Core.CompatibilityLog.Reason(Exception)`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/CompatibilityLog.cs#L29)

What went wrong inside a reflected call, not the wrapper around it.

