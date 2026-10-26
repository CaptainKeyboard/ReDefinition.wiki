# src/Ui/EscapeGuard.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/EscapeGuard.cs)

## class `ReDefinition.Ui.EscapeGuard`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/EscapeGuard.cs#L23)

An Escape that cancelled something in one of ReDefinition's dialogs -- a row
listening for a key or an axis, a text field being typed into -- does
nothing else.

Both of those end as the key goes down. KSP acts on the key going up, a few
frames later.
Every PopupDialog dismisses itself (PopupDialog.Update:
Input.GetKeyUp(KeyCode.Escape), with no lock asked; decompiled).
The pause menu opens (PauseMenu.Update: GameSettings.PAUSE.GetKeyUp, where the
PAUSE control is unlocked).
So from the press that was taken until the frame after the key is up, no PopupDialog dismisses itself on it.
That is a prefix on PopupDialog.Update, which runs the dialog's own update and skips the rest.
KeyCapture keeps its lock, which holds PAUSE.

### field `ReDefinition.Ui.EscapeGuard.held`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/EscapeGuard.cs#L26)

Whether an Escape taken here is still down, and the frame it came up in.

### field `ReDefinition.Ui.EscapeGuard.releasedFrame`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/EscapeGuard.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Ui.EscapeGuard.typingFrame`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/EscapeGuard.cs#L32)

The last frame a text field of these dialogs was being typed into. The
field itself takes the Escape in the event system's update and lets go
of the keyboard there; whether that runs before or after this is not
fixed, so the frame before counts too.

### field `ReDefinition.Ui.EscapeGuard.hooked`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/EscapeGuard.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Ui.EscapeGuard.own`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/EscapeGuard.cs#L35)

The dialogs whose text fields count.

### property `ReDefinition.Ui.EscapeGuard.Active`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/EscapeGuard.cs#L38)

While an Escape taken here is down, and for the frame after it is up.

### method `ReDefinition.Ui.EscapeGuard.Swallow`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/EscapeGuard.cs#L44)

The Escape going down now was taken.

### method `ReDefinition.Ui.EscapeGuard.Own(PopupDialog)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/EscapeGuard.cs#L51)

A dialog of ReDefinition's: Escape in one of its text fields ends the
typing, not the dialog.

### method `ReDefinition.Ui.EscapeGuard.Poll`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/EscapeGuard.cs#L58)

Every frame, before the captures' own polls.

### method `ReDefinition.Ui.EscapeGuard.TypingHere`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/EscapeGuard.cs#L71)

Whether the selected object is a focused text field inside one of these dialogs; those gone are forgotten.

### method `ReDefinition.Ui.EscapeGuard.Install`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/EscapeGuard.cs#L91)

Once, as the add-on starts.

### method `ReDefinition.Ui.EscapeGuard.BeforeUpdate(PopupDialog)`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/EscapeGuard.cs#L105)

What PopupDialog.Update does before it looks at Escape, and nothing of
what it does after, while the Escape was taken.

