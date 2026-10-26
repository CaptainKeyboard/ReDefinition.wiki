# src/Ui/DialogTooltips.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogTooltips.cs)

## class `ReDefinition.Ui.DialogTooltips`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogTooltips.cs#L18)

Tooltips for KSP's dialog elements. A DialogGUIBase shows its tooltipText only
through a TooltipController\_Text on its object, which it looks for when it is
created and then keeps current (DialogGUIBase.Create, Update; decompiled). KSP's
button prefab carries none: UIButtonPrefab has an Image, a Button and an
EventTrigger (sharedassets0.assets, read with UnityPy).
So after a dialog is created, every element with a tooltip gets the controller with the game's own
prefab, as the toolbar button's does (ToolbarButton.SetTooltip).
The element is handed the controller, so that a changing tooltip stays current. A label's text does
not answer the pointer (UITextPrefab: raycastTarget off), so the pointer never
enters it and its tooltip would not show: a label with a tooltip is made to
answer. A click on it still goes to the first handler above it.

### field `ReDefinition.Ui.DialogTooltips.ControllerField`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogTooltips.cs#L21)

DialogGUIBase's private controller field, which keeps a changing tooltip current, and the game's tooltip prefab.

### field `ReDefinition.Ui.DialogTooltips.prefab`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogTooltips.cs#L23)

(with the comment of the run above)

### method `ReDefinition.Ui.DialogTooltips.Attach(IEnumerable<DialogGUIBase>)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogTooltips.cs#L26)

Gives every element with a tooltip, its children included, the game's tooltip controller.

### method `ReDefinition.Ui.DialogTooltips.AttachWhenMade(DialogGUIBase)`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogTooltips.cs#L36)

For an element KSP creates itself, in one of its own dialogs: attached
from its update, once its object stands.

### method `ReDefinition.Ui.DialogTooltips.Attach(DialogGUIBase)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/DialogTooltips.cs#L51)

One element and its children, a scroll list's layout among them.

