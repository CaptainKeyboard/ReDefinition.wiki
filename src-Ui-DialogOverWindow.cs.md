# src/Ui/DialogOverWindow.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogOverWindow.cs)

## class `ReDefinition.Ui.DialogOverWindow`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogOverWindow.cs#L27)

A dialog that stands over the settings window, such as a question or NVIDIA's
download, set apart from it.
The screen behind it is darkened, which also
takes the clicks meant for the window. The dialog is drawn opaque, with a light
edge around it.

It is spawned not modal.
A modal dialog, as it goes, hands the focus to the modal one below it,
the pause menu or KSP's settings, where the window was opened from one of them.
That one is then raised over the settings window,
and the window, not modal, is left without raycasts
(UIMasterController.UnregisterModalDialog, FocusModalDialog; decompiled).
What a modal dialog would give is set here instead.
The darkened screen takes the UI's clicks, the UI\_DIALOGS lock stands while it is there, and
Unity's mouse events are kept off what lies behind the dark
(UnityMouseEvents.ShieldScreen).
It also makes links: buttons without a background, for what opens a
page rather than acts.

### constant `ReDefinition.Ui.DialogOverWindow.ScrimName`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogOverWindow.cs#L30)

The darkened screen's object name and colour, the dialog's edge colour and width, and the links' colour.

### field `ReDefinition.Ui.DialogOverWindow.Scrim`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogOverWindow.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Ui.DialogOverWindow.Edge`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogOverWindow.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Ui.DialogOverWindow.EdgeWidth`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogOverWindow.cs#L33)

(with the comment of the run above)

### constant `ReDefinition.Ui.DialogOverWindow.LinkColor`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogOverWindow.cs#L34)

(with the comment of the run above)

### method `ReDefinition.Ui.DialogOverWindow.Raise(PopupDialog)`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogOverWindow.cs#L37)

The dialog as given, raised; a failure leaves it as the skin draws it.

### method `ReDefinition.Ui.DialogOverWindow.Link(string,Callback,float)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogOverWindow.cs#L64)

A button that reads as a link: no background, the text in the links'
colour and underlined.

### method `ReDefinition.Ui.DialogOverWindow.ClearBackground(DialogGUIButton)`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogOverWindow.cs#L74)

KSP's own ClearButtonImage is internal; the field it sets, before the
button is built, hides the background (DialogGUIButton.Create).

### constant `ReDefinition.Ui.DialogOverWindow.LockName`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogOverWindow.cs#L82)

The UI\_DIALOGS lock's name, and how many of these dialogs stand.

### field `ReDefinition.Ui.DialogOverWindow.holding`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogOverWindow.cs#L83)

(with the comment of the run above)

### method `ReDefinition.Ui.DialogOverWindow.Hold(PopupDialog)`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogOverWindow.cs#L87)

As a modal dialog holds KSP's UI (UIMasterController.RegisterModalDialog),
for as long as one of these stands.

### method `ReDefinition.Ui.DialogOverWindow.Darken(PopupDialog)`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogOverWindow.cs#L101)

Over the whole canvas, directly under the dialog, and gone with it.

