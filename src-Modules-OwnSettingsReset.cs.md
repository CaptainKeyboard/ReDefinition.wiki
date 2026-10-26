# src/Modules/OwnSettingsReset.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettingsReset.cs)

## class `ReDefinition.Modules.OwnSettingsReset`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettingsReset.cs#L9)

ReDefinition's own settings as the settings window's Reset leaves them. Each is
back to its default, but for what is the player's menu and no graphics setting.
These are "Replace original settings", the window's pause, the navball's place, the
diagnostics window's pins, and the dashboard's key, which the phones that
opened it hold. The graphics settings (the upscaler, frame generation,
raytracing, low latency) are the profile's, which the Reset chooses (High) over them.

### method `ReDefinition.Modules.OwnSettingsReset.From(OwnSettings,bool)`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettingsReset.cs#L12)

Fresh defaults with the player's own settings above taken over from now; defaults alone where there is none.

