# src/Window/KeyCapture.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs)

### class `ReDefinition.Window.KeyCapture`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L20)

Taking a key from the player: the row says it is listening, the next key
pressed is taken, Escape cancels (and does nothing else: EscapeGuard). It
stops listening where the player moves on: the row is no longer shown (its
tab left, its group folded, the search), or a text field takes the keyboard. Modifiers are not taken from the keyboard --
the row's switches set them -- since Windows turns AltGr into left Ctrl and
right Alt at once.

While it listens, KSP's controls are locked (InputLockManager), so that the
keys pressed do not stage a vessel or open a scene on the way. The same
while a text field in ReDefinition's window has the keyboard -- the search
field: W is a letter there, not a pitch. The field itself takes Enter to
confirm and Escape to cancel, and neither reaches the game.

### constant `ReDefinition.Window.KeyCapture.LockId`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L23)

The id of the control lock held while listening or typing.

### field `ReDefinition.Window.KeyCapture.listening`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L27)

The row listening (null for none), what it does with the key taken, whether it can still be seen, whether a
modifier counts as a key, and whether the lock is set.

### field `ReDefinition.Window.KeyCapture.take`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Window.KeyCapture.shown`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Window.KeyCapture.anyKey`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Window.KeyCapture.locked`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Window.KeyCapture.takenFrame`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L34)

The frame a combination was taken in: its keys are still down, and the
game's controls are unlocked again, so nothing else may act on them.

### field `ReDefinition.Window.KeyCapture.typingFrame`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L39)

The last frame a text field of ReDefinition's window had the keyboard.
Kept one frame longer: Escape and Enter leave the field before this
runs, and KSP must not open its pause menu on the Escape that did.

### field `ReDefinition.Window.KeyCapture.candidates`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L43)

The keys that can be bound, once: Unity's KeyCode holds every mouse
button and joystick button as well.

### method `ReDefinition.Window.KeyCapture.Listening(string)`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L46)

Whether that row is listening.

### property `ReDefinition.Window.KeyCapture.Busy`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L54)

While a row listens, and for the rest of the frame the combination was
taken in: the keys of that combination are down in that frame, and a
hotkey or a mod reading them would fire on the binding being set.

### property `ReDefinition.Window.KeyCapture.Typing`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L60)

Whether a text field of ReDefinition's window had the keyboard this frame or the one before.

### method `ReDefinition.Window.KeyCapture.Start(string,Action<string>,bool,Func<bool>)`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L68)

Starts listening for that row; a row already listening stops. With
anyKey a modifier is a key as well: KSP binds LeftShift to the throttle.
`shown`: whether the row can still be seen.

### method `ReDefinition.Window.KeyCapture.Stop`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L84)

Stops listening; the lock goes at the next Poll unless something still holds it.

### method `ReDefinition.Window.KeyCapture.Poll`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L93)

From the add-on's Update, every frame.

### field `ReDefinition.Window.KeyCapture.anyCandidates`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L144)

The keys KSP's own bindings can hold: the same, the modifiers, and a
controller's buttons -- KSP's own screen binds those too
(SettingsInputBinding, ExtendedInput.DetectKeyDown).

### method `ReDefinition.Window.KeyCapture.AnyCandidates`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L147)

Those keys, made once.

### method `ReDefinition.Window.KeyCapture.Candidates`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L164)

The keys a binding of ReDefinition's or a mod's can hold, made once: every KeyCode CanBind allows but
Escape and the joystick buttons.

### method `ReDefinition.Window.KeyCapture.Lock`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L181)

Set again where KSP cleared every lock meanwhile (the flight UI's
docking mode, the pause menus: InputLockManager.ClearControlLocks).

### method `ReDefinition.Window.KeyCapture.Unlock`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KeyCapture.cs#L189)

Takes the control lock back where it is set.

