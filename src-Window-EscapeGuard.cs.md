# src/Window/EscapeGuard.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/EscapeGuard.cs)

### class `ReDefinition.Window.EscapeGuard`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/EscapeGuard.cs#L22)

An Escape that cancelled something in one of ReDefinition's dialogs -- a row
listening for a key or an axis, a text field being typed into -- does
nothing else.

Both of those end as the key goes down. KSP acts on the key going up, a few
frames later: every PopupDialog dismisses itself (PopupDialog.Update:
Input.GetKeyUp(KeyCode.Escape), with no lock asked; decompiled), and the
pause menu opens (PauseMenu.Update: GameSettings.PAUSE.GetKeyUp, where the
PAUSE control is unlocked). So from the press that was taken until the frame
after the key is up, no PopupDialog dismisses itself on it (a prefix on
PopupDialog.Update, which runs the dialog's own update and skips the rest),
and KeyCapture keeps its lock, which holds PAUSE.

### field `ReDefinition.Window.EscapeGuard.held`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/EscapeGuard.cs#L25)

Whether an Escape taken here is still down, and the frame it came up in.

### field `ReDefinition.Window.EscapeGuard.releasedFrame`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/EscapeGuard.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Window.EscapeGuard.typingFrame`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/EscapeGuard.cs#L31)

The last frame a text field of these dialogs was being typed into. The
field itself takes the Escape in the event system's update and lets go
of the keyboard there; whether that runs before or after this is not
fixed, so the frame before counts too.

### field `ReDefinition.Window.EscapeGuard.hooked`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/EscapeGuard.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Window.EscapeGuard.own`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/EscapeGuard.cs#L34)

The dialogs whose text fields count.

### property `ReDefinition.Window.EscapeGuard.Active`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/EscapeGuard.cs#L37)

While an Escape taken here is down, and for the frame after it is up.

### method `ReDefinition.Window.EscapeGuard.Swallow`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/EscapeGuard.cs#L43)

The Escape going down now was taken.

### method `ReDefinition.Window.EscapeGuard.Own(PopupDialog)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/EscapeGuard.cs#L50)

A dialog of ReDefinition's: Escape in one of its text fields ends the
typing, not the dialog.

### method `ReDefinition.Window.EscapeGuard.Poll`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/EscapeGuard.cs#L57)

Every frame, before the captures' own polls.

### method `ReDefinition.Window.EscapeGuard.TypingHere`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/EscapeGuard.cs#L70)

Whether the selected object is a focused text field inside one of these dialogs; those gone are forgotten.

### method `ReDefinition.Window.EscapeGuard.Install`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/EscapeGuard.cs#L90)

Once, as the add-on starts.

### method `ReDefinition.Window.EscapeGuard.BeforeUpdate(PopupDialog)`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/EscapeGuard.cs#L104)

What PopupDialog.Update does before it looks at Escape, and nothing of
what it does after, while the Escape was taken.

