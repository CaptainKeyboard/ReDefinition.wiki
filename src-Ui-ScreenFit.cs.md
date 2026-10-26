# src/Ui/ScreenFit.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/ScreenFit.cs)

## class `ReDefinition.Ui.ScreenFit`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/ScreenFit.cs#L21)

A dialog of ReDefinition's kept within the screen at KSP's UI scale. A
PopupDialog is built on the canvas PopupDialogController names, DialogCanvas
(level0, read from the scene), which is UIMasterController's dialogCanvas:
SetScale sets its scale factor to UI\_SCALE with every other canvas of KSP's
(decompiled). A window laid out for 100 % grows with it, and at more than
KSP's own 200 % -- ReDefinition's row goes to 400 % -- the settings window and
its questions reach past the screen's edges, their buttons with them.

Where the window would not fit within the margin KSP keeps dialogs from the
edge (PopupDialog.SpawnPopupDialog's ClampToScreen, 30), it is drawn smaller
about its own middle.
It is as large as fits: at the UI scale as far as the screen allows.
The window is scaled, not the dialog's root, which stands at the
canvas's middle, so that a window dragged aside stays where it was.
It is measured in the canvas's own units, window against canvas, so that
the canvas's scale factor drops out.

### constant `ReDefinition.Ui.ScreenFit.Margin`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/ScreenFit.cs#L24)

The room KSP keeps between a dialog and the screen's edge, in canvas units.

### field `ReDefinition.Ui.ScreenFit.canvas`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/ScreenFit.cs#L27)

The dialog's canvas and its window, and their sizes at the last fit.

### field `ReDefinition.Ui.ScreenFit.window`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/ScreenFit.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Ui.ScreenFit.canvasSize`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/ScreenFit.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Ui.ScreenFit.windowSize`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/ScreenFit.cs#L30)

(with the comment of the run above)

### method `ReDefinition.Ui.ScreenFit.Add(PopupDialog)`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/ScreenFit.cs#L33)

The dialog as given, kept within the screen from now on.

### method `ReDefinition.Ui.ScreenFit.LateUpdate`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/ScreenFit.cs#L47)

Fitted again each frame, where a size has changed.
It is looked at again each frame, only sizes compared, since both can change while it is open:
the UI scale applied from the settings window itself, a tab of another height.

### method `ReDefinition.Ui.ScreenFit.Fit`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/ScreenFit.cs#L56)

Scales the window about its middle to fit within the canvas less the margins, never above 1.
Dragging is untouched: DragPanel moves the dialog by the pointer's travel in
the world (UIMasterController.DragTooltip, decompiled), which this scale
does not enter.

