# src/Window/KspShipped.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspShipped.cs)

## class `ReDefinition.Window.KspShipped`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspShipped.cs#L14)

What KSP ships for its settings, read without touching the player's.
GameSettings.SetDefaultValues assigns every static field anew, 119 new KeyBindings among them,
and does nothing else (its IL in KSP 1.12.5: stores to its own fields and constructors without side effects).
So every field is saved, `read` runs over the defaults, and
every field is put back, the same objects included, whatever went
wrong. Nothing that holds one of KSP's bindings sees a change.
The result is the exception `read` threw, or null.

### method `ReDefinition.Window.KspShipped.Read(Action)`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspShipped.cs#L17)

Runs `read` over the defaults SetDefaultValues sets, every static field of GameSettings put back afterwards.

