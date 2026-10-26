# src/Window/SettingsWindow.Waiting.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs)

### class `ReDefinition.Window.SettingsWindow`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L11)

Changes that do not take effect at once, said between Reset and Apply in
yellow: rows changed and not applied yet, and rows applied that wait for
the next scene or a restart -- the bundled mods' and ReDefinition's own.
The line is short; its tooltip names each setting and when it arrives.

### constant `ReDefinition.Window.SettingsWindow.WaitingListed`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L14)

How many waiting changes the tooltip lists by name, and the yellow the line is drawn in.

### constant `ReDefinition.Window.SettingsWindow.Yellow`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L15)

(with the comment of the run above)

### class `ReDefinition.Window.SettingsWindow.WaitingChange`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L19)

One change that waits: its row's name, whose it is, and when it
arrives.

### field `ReDefinition.Window.SettingsWindow.WaitingChange.Title`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L22)

The row's name, the mod it belongs to (or ReDefinition), and when it takes effect.

### field `ReDefinition.Window.SettingsWindow.WaitingChange.Owner`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L23)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.WaitingChange.Window`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.applied`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L29)

Applied, and waiting: by key, with when it takes effect. The next
scene's go with the next scene; a restart's stay for the run.

### method `ReDefinition.Window.SettingsWindow.NoteWaiting`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L32)

Before Apply sets the rows: what it sets that does not take effect at once.

### method `ReDefinition.Window.SettingsWindow.NoteRestart(string,string,string)`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L39)

What waits for a restart without a row: files a download or an install placed, which KSP takes at
its next start (Streamline's, XeSS frame generation's, the RTX 30 package and its preset).

### field `ReDefinition.Window.SettingsWindow.restartAsked`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L46)

The changes waiting for a restart the player has been asked about: Accept asks once for each.

### method `ReDefinition.Window.SettingsWindow.ApplyAndAskRestart`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L50)

Accept, and where it sets something that takes effect only at a start -- or a download placed such
files -- the question whether to restart KSP now or later.

### method `ReDefinition.Window.SettingsWindow.SceneChanged`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L64)

From ModWindowsAddon once a scene is ready.

### method `ReDefinition.Window.SettingsWindow.Waiting(bool)`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L74)

The rows changed in the window that do not take effect at once, by key;
with `withApplied`, then those applied.

### constant `ReDefinition.Window.SettingsWindow.ReplaceKey`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L129)

The key "Replace original settings" waits under.

### field `ReDefinition.Window.SettingsWindow.waitingVersion`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L133)

Worked out again only when the rows have changed or a second has passed:
the line asks every frame.

### field `ReDefinition.Window.SettingsWindow.waitingAt`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L134)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.waitingLine`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L135)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.waitingTooltip`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L136)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.waitingRestart`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L137)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.RestartWaiting`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L140)

Whether a change, applied or not, waits for a restart.

### method `ReDefinition.Window.SettingsWindow.RefreshWaiting`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L147)

Makes the line and its tooltip afresh, where the rows changed or a second has passed.

### method `ReDefinition.Window.SettingsWindow.WaitingNotice(float)`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow.Waiting.cs#L183)

A button without a background: KSP's labels carry no tooltip, its buttons do.

