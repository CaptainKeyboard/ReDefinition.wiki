# src/Window/ScreenFit.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ScreenFit.cs)

### class `ReDefinition.Window.ScreenFit`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ScreenFit.cs#L25)

A dialog of ReDefinition's kept within the screen at KSP's UI scale. A
PopupDialog is built on the canvas PopupDialogController names, DialogCanvas
(level0, read from the scene), which is UIMasterController's dialogCanvas:
SetScale sets its scale factor to UI\_SCALE with every other canvas of KSP's
(decompiled). A window laid out for 100 % grows with it, and at more than
KSP's own 200 % -- ReDefinition's row goes to 400 % -- the settings window and
its questions reach past the screen's edges, their buttons with them.

Where the window would not fit within the margin KSP keeps dialogs from the
edge (PopupDialog.SpawnPopupDialog's ClampToScreen, 30), it is drawn smaller
about its own middle -- the window, not the dialog's root, which stands at the
canvas's middle, so that a window dragged aside stays where it was --, as large
as fits: at the UI scale as far as
the screen allows. Measured in the canvas's own units, window against canvas, so that
the canvas's scale factor drops out. Looked at again each frame -- only
sizes compared -- since both can change while it is open: the UI scale
applied from the settings window itself, a tab of another height.
Dragging is untouched: DragPanel moves the dialog by the pointer's travel in
the world (UIMasterController.DragTooltip, decompiled), which this scale
does not enter.

### constant `ReDefinition.Window.ScreenFit.Margin`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ScreenFit.cs#L28)

The room KSP keeps between a dialog and the screen's edge, in canvas units.

### field `ReDefinition.Window.ScreenFit.canvas`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ScreenFit.cs#L31)

The dialog's canvas and its window, and their sizes at the last fit.

### field `ReDefinition.Window.ScreenFit.window`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ScreenFit.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Window.ScreenFit.canvasSize`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ScreenFit.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Window.ScreenFit.windowSize`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ScreenFit.cs#L34)

(with the comment of the run above)

### method `ReDefinition.Window.ScreenFit.Add(PopupDialog)`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ScreenFit.cs#L37)

The dialog as given, kept within the screen from now on.

### method `ReDefinition.Window.ScreenFit.LateUpdate`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ScreenFit.cs#L49)

Fitted again each frame, where a size has changed.

### method `ReDefinition.Window.ScreenFit.Fit`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ScreenFit.cs#L55)

Scales the window about its middle to fit within the canvas less the margins, never above 1.

