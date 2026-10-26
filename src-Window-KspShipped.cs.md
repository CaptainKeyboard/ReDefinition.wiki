# src/Window/KspShipped.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspShipped.cs)

### class `ReDefinition.Window.KspShipped`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspShipped.cs#L12)

What KSP ships for its settings, read without touching the player's:
GameSettings.SetDefaultValues assigns every static field anew and does
nothing else, so every field is saved, `read` runs over the defaults, and
every field is put back -- the same objects included -- whatever went
wrong. The exception `read` threw, or null.

### method `ReDefinition.Window.KspShipped.Read(Action)`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspShipped.cs#L15)

Runs `read` over the defaults SetDefaultValues sets, every static field of GameSettings put back afterwards.

