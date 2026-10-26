# src/Window/GameRestart.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/GameRestart.cs)

## class `ReDefinition.Window.GameRestart`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/GameRestart.cs#L23)

KSP started anew, for settings that take effect only at a start. Where a
game is loaded it is saved first, as KSP saves it: "persistent", from the
game as it stands (GamePersistence.SaveGame with HighLogic.CurrentGame.
Updated(), as FlightDriver does after a launch). In flight only where KSP
allows a save now (FlightGlobals.ClearToSave); in the editors the vessel
being built goes into KSP's auto-saved ship first, as a launch saves it
(EditorLogic, decompiled).

The new KSP is started by a hidden PowerShell that waits for this process
to end, so the two never run at once and the new one reads what this one
wrote on quitting: the same executable, folder and arguments. Windows only,
which is where the proxy runs.

### property `ReDefinition.Window.GameRestart.Available`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/GameRestart.cs#L26)

Whether KSP can be started again from here: on Windows only.

### property `ReDefinition.Window.GameRestart.SavesGame`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/GameRestart.cs#L32)

Whether a game is loaded that the restart saves first.

### method `ReDefinition.Window.GameRestart.SaveAndRestart`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/GameRestart.cs#L39)

Saves where a game is loaded, then restarts; says why on screen where it
cannot.

### method `ReDefinition.Window.GameRestart.Loaded(GameScenes)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/GameRestart.cs#L64)

Whether the scene is one in which a game is loaded: flight, the editor, the space centre or the tracking station.

### method `ReDefinition.Window.GameRestart.Save(string)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/GameRestart.cs#L71)

Saves the loaded game, the editor's vessel first, where KSP allows it; false with the reason where it cannot.

### method `ReDefinition.Window.GameRestart.StartAfterExit`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/GameRestart.cs#L102)

Starts a hidden PowerShell that waits for this process to end and then starts KSP again with its arguments.

### method `ReDefinition.Window.GameRestart.Quoted(string)`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/GameRestart.cs#L133)

PowerShell's single quotes: nothing inside is expanded, a quote is doubled.

