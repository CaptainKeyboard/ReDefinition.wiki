# src/Window/SettingsWindow/SettingsWindow.Waiting.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs)

## class `ReDefinition.Window.SettingsWindow`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L13)

Changes that do not take effect at once, said between Reset and Apply in
yellow: rows changed and not applied yet, and rows applied that wait for
the next scene or a restart -- the bundled mods' and ReDefinition's own.
The line is short; its tooltip names each setting and when it arrives.

### constant `ReDefinition.Window.SettingsWindow.WaitingListed`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L16)

How many waiting changes the tooltip lists by name, and the yellow the line is drawn in.

### constant `ReDefinition.Window.SettingsWindow.Yellow`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.WaitingChange.Title`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L24)

The row's name, the mod it belongs to (or ReDefinition), and when it takes effect.

### field `ReDefinition.Window.SettingsWindow.WaitingChange.Owner`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.WaitingChange.Window`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.applied`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L31)

Applied, and waiting: by key, with when it takes effect. The next
scene's go with the next scene; a restart's stay for the run.

### method `ReDefinition.Window.SettingsWindow.NoteWaiting`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L34)

Before Apply sets the rows: what it sets that does not take effect at once.

### method `ReDefinition.Window.SettingsWindow.NoteRestart(string,string,string)`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L41)

What waits for a restart without a row: files a download or an install placed, which KSP takes at
its next start (Streamline's, XeSS frame generation's, the RTX 30 package and its preset).

### field `ReDefinition.Window.SettingsWindow.restartAsked`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L48)

The changes waiting for a restart the player has been asked about: Accept asks once for each.

### method `ReDefinition.Window.SettingsWindow.ApplyAndAskRestart`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L52)

Accept, and where it sets something that takes effect only at a start -- or a download placed such
files -- the question whether to restart KSP now or later.

### method `ReDefinition.Window.SettingsWindow.SceneChanged`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L66)

From ModWindowsAddon once a scene is ready.

### method `ReDefinition.Window.SettingsWindow.Waiting(bool)`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L76)

The rows changed in the window that do not take effect at once, by key;
with `withApplied`, then those applied.

### constant `ReDefinition.Window.SettingsWindow.ReplaceKey`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L131)

The key "Replace original settings" waits under.

### field `ReDefinition.Window.SettingsWindow.waitingVersion`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L135)

Worked out again only when the rows have changed or a second has passed:
the line asks every frame.

### field `ReDefinition.Window.SettingsWindow.waitingAt`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L136)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.waitingLine`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L137)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.waitingTooltip`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L138)

(with the comment of the run above)

### field `ReDefinition.Window.SettingsWindow.waitingRestart`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L139)

(with the comment of the run above)

### method `ReDefinition.Window.SettingsWindow.RestartWaiting`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L142)

Whether a change, applied or not, waits for a restart.

### method `ReDefinition.Window.SettingsWindow.RefreshWaiting`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L149)

Makes the line and its tooltip afresh, where the rows changed or a second has passed.

### method `ReDefinition.Window.SettingsWindow.WaitingNotice(float)`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L185)

A button without a background: KSP's labels carry no tooltip, its buttons do.

## class `ReDefinition.Window.SettingsWindow.WaitingChange`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Waiting.cs#L21)

One change that waits: its row's name, whose it is, and when it
arrives.

