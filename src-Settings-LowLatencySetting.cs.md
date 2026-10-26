# src/Settings/LowLatencySetting.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/LowLatencySetting.cs)

## class `ReDefinition.Settings.LowLatencySetting`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/LowLatencySetting.cs#L9)

The low latency row: Auto, or Off. Auto is what the proxy does by default.
That is the latency brake, and the card's own technique where it lowers the latency, which
runs alone (XeLL on an Intel adapter, Anti-Lag 2 on a Radeon once it has been
tried there). Off writes the switches off into the proxy's ini.

### constant `ReDefinition.Settings.LowLatencySetting.Auto`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/LowLatencySetting.cs#L12)

The row's two values, as the settings file holds them.

### constant `ReDefinition.Settings.LowLatencySetting.Off`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/LowLatencySetting.cs#L13)

(with the comment of the run above)

### field `ReDefinition.Settings.LowLatencySetting.All`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/LowLatencySetting.cs#L16)

The row's buttons, in the order they stand.

### method `ReDefinition.Settings.LowLatencySetting.Valid(string)`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/LowLatencySetting.cs#L19)

Whether the text is one of the row's values.

### method `ReDefinition.Settings.LowLatencySetting.Write(string)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/LowLatencySetting.cs#L26)

The proxy's keys for a choice: lowLatency (Reflex, XeLL), latencyBrake. Anti-Lag 2
(antiLag2) is left to its own test on a Radeon and written off with Off only.

