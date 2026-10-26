# src/Settings/SettingValues.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingValues.cs)

## class `ReDefinition.Settings.SettingValues`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingValues.cs#L12)

Values as text, the way the window, the store and bundled.cfg hold them: a
member's value turned into the invariant text a ConfigNode holds and back,
and two texts compared.
It is callable without the game, for the decisions,
their tests and the check outside the game.

### method `ReDefinition.Settings.SettingValues.Same(string,string)`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingValues.cs#L16)

As the values they are -- "0.9" is "0.899999976", "true" is "True" --
and otherwise exactly: TUFX's profile names are case-sensitive keys.

### method `ReDefinition.Settings.SettingValues.Text(object)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingValues.cs#L45)

A value as a ConfigNode holds it: invariant, floats round-tripping.

### method `ReDefinition.Settings.SettingValues.CanParse(Type)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingValues.cs#L63)

Whether Parse takes that type -- a member of any other has no text it
could be set from.

### method `ReDefinition.Settings.SettingValues.Parse(string,Type)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingValues.cs#L70)

The text back into the member's type.

### method `ReDefinition.Settings.SettingValues.Normalize(string,Type)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingValues.cs#L102)

The same text for the same value, however the mod's file wrote it.

### method `ReDefinition.Settings.SettingValues.Invert(string)`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingValues.cs#L115)

A switch's text turned round, for a setting the registration inverts; null stays null.

### method `ReDefinition.Settings.SettingValues.Finite(double,string)`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/SettingValues.cs#L122)

NaN and the infinities parse, and every comparison lets NaN through:
no value for a setting.

