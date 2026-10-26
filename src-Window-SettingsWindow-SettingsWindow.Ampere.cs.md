# src/Window/SettingsWindow/SettingsWindow.Ampere.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Ampere.cs)

## class `ReDefinition.Window.SettingsWindow`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Ampere.cs#L8)

(documented at its other declaration)

### constant `ReDefinition.Window.SettingsWindow.AmpereValueWidth`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Ampere.cs#L11)

The width of the preset row's value column.

### method `ReDefinition.Window.SettingsWindow.AmpereOptionRows`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Ampere.cs#L17)

The package's preset (AmpereOptions) under the DLSS-G on RTX 30/20 row: one step through the values,
written into dlssg\_sm86.ini where the package reads it when KSP starts. The rest of the package's
ini -- the multiplier ceiling, super resolution, frame timing -- is not the player's to choose:
the install sets what ReDefinition needs.

