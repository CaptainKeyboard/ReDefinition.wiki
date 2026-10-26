# src/OwnSettingsReset.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OwnSettingsReset.cs)

### class `ReDefinition.OwnSettingsReset`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OwnSettingsReset.cs#L9)

ReDefinition's own settings as the settings window's Reset leaves them: each
back to its default, but for what is the player's menu and no graphics setting --
"Replace original settings", the window's pause, the navball's place, the
diagnostics window's pins, and the dashboard's key, which the phones that
opened it hold. The graphics settings -- the upscaler, frame generation,
raytracing, low latency -- are the profile's, which the Reset chooses (High) over them.

### method `ReDefinition.OwnSettingsReset.From(OwnSettings,bool)`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/OwnSettingsReset.cs#L12)

Fresh defaults with the player's own settings above taken over from now; defaults alone where there is none.

