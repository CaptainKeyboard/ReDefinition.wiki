# src/Window/DialogOverWindow.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogOverWindow.cs)

### class `ReDefinition.Window.DialogOverWindow`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogOverWindow.cs#L24)

A dialog that stands over the settings window -- a question, NVIDIA's
download -- set apart from it: the screen behind it darkened, which also
takes the clicks meant for the window, the dialog drawn opaque, and a light
edge around it.

It is spawned not modal. A modal dialog, as it goes, hands the focus to the
modal one below it -- the pause menu, KSP's settings, where the window was
opened from one of them -- which is then raised over the settings window,
and the window, not modal, is left without raycasts
(UIMasterController.UnregisterModalDialog, FocusModalDialog; decompiled).
What a modal dialog would give is set here instead: the darkened screen
takes the UI's clicks, the UI\_DIALOGS lock stands while it is there, and
Unity's mouse events are kept off what lies behind the dark
(UnityMouseEvents.ShieldScreen). And links: buttons without a background, for what opens a
page rather than acts.

### constant `ReDefinition.Window.DialogOverWindow.ScrimName`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogOverWindow.cs#L27)

The darkened screen's object name and colour, the dialog's edge colour and width, and the links' colour.

### field `ReDefinition.Window.DialogOverWindow.Scrim`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogOverWindow.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Window.DialogOverWindow.Edge`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogOverWindow.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Window.DialogOverWindow.EdgeWidth`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogOverWindow.cs#L30)

(with the comment of the run above)

### constant `ReDefinition.Window.DialogOverWindow.LinkColor`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogOverWindow.cs#L31)

(with the comment of the run above)

### method `ReDefinition.Window.DialogOverWindow.Raise(PopupDialog)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogOverWindow.cs#L34)

The dialog as given, raised; a failure leaves it as the skin draws it.

### method `ReDefinition.Window.DialogOverWindow.Link(string,Callback,float)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogOverWindow.cs#L61)

A button that reads as a link: no background, the text in the links'
colour and underlined.

### method `ReDefinition.Window.DialogOverWindow.ClearBackground(DialogGUIButton)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogOverWindow.cs#L71)

KSP's own ClearButtonImage is internal; the field it sets, before the
button is built, hides the background (DialogGUIButton.Create).

### constant `ReDefinition.Window.DialogOverWindow.LockName`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogOverWindow.cs#L79)

The UI\_DIALOGS lock's name, and how many of these dialogs stand.

### field `ReDefinition.Window.DialogOverWindow.holding`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogOverWindow.cs#L80)

(with the comment of the run above)

### method `ReDefinition.Window.DialogOverWindow.Hold(PopupDialog)`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogOverWindow.cs#L84)

As a modal dialog holds KSP's UI (UIMasterController.RegisterModalDialog),
for as long as one of these stands.

### method `ReDefinition.Window.DialogOverWindow.Darken(PopupDialog)`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogOverWindow.cs#L98)

Over the whole canvas, directly under the dialog, and gone with it.

