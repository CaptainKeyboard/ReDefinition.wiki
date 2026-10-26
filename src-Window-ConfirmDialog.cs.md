# src/Window/ConfirmDialog.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ConfirmDialog.cs)

### class `ReDefinition.Window.ConfirmDialog`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ConfirmDialog.cs#L7)

A question in the middle of the screen with a button that does it and KSP's
Cancel, shielded from clicks through it (UnityMouseEvents.Shield).

### method `ReDefinition.Window.ConfirmDialog.Show(string,string,string,float,string,Callback,float)`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ConfirmDialog.cs#L10)

In the middle of the screen: the button that does it on the left, KSP's Cancel on the right, both that wide.

### method `ReDefinition.Window.ConfirmDialog.OverWindow(string,string,string,float,string,Callback,string)`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ConfirmDialog.cs#L24)

Over the settings window (DialogOverWindow), as its own questions stand:
the button that does it above KSP's Cancel.

### method `ReDefinition.Window.ConfirmDialog.ClearToSave(string)`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ConfirmDialog.cs#L36)

Whether the game can be saved now (FlightGlobals.ClearToSave); where not,
KSP's reason on the screen, `action` what could not be done.

