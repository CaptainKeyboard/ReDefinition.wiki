# src/Settings/ApplyWindow.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ApplyWindow.cs)

### enum `ReDefinition.Settings.ApplyWindow`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ApplyWindow.cs#L7)

When a change to a setting takes effect. Declared per setting, so a menu
can say "takes effect at the next scene" instead of leaving the player to
wonder -- Community Shaders does the same with its restart-required
fields (Feature::GetRestartRequiredFields).

### enum member `ReDefinition.Settings.ApplyWindow.Unspecified`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ApplyWindow.cs#L11)

Not declared. The default, so that a setting nobody has checked does
not claim to take effect at once.

### enum member `ReDefinition.Settings.ApplyWindow.Live`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ApplyWindow.cs#L14)

On the running objects, at once.

### enum member `ReDefinition.Settings.ApplyWindow.NextScene`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ApplyWindow.cs#L18)

When the next scene builds its cameras -- or at once, where the
scene the setting needs is already loaded.

### enum member `ReDefinition.Settings.ApplyWindow.Restart`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/ApplyWindow.cs#L21)

Only at the next start of the game.

