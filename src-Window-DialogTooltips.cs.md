# src/Window/DialogTooltips.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogTooltips.cs)

### class `ReDefinition.Window.DialogTooltips`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogTooltips.cs#L19)

Tooltips for KSP's dialog elements. A DialogGUIBase shows its tooltipText only
through a TooltipController\_Text on its object, which it looks for when it is
created and then keeps current (DialogGUIBase.Create, Update; decompiled). KSP's
button prefab carries none: UIButtonPrefab has an Image, a Button and an
EventTrigger (sharedassets0.assets, read with UnityPy). So after a dialog is
created, every element with a tooltip gets the controller with the game's own
prefab, as the toolbar button's does (ToolbarButton.SetTooltip), and the element
is handed it, so that a changing tooltip stays current. A label's text does
not answer the pointer (UITextPrefab: raycastTarget off), so the pointer never
enters it and its tooltip would not show: a label with a tooltip is made to
answer. A click on it still goes to the first handler above it.

### field `ReDefinition.Window.DialogTooltips.ControllerField`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogTooltips.cs#L22)

DialogGUIBase's private controller field, which keeps a changing tooltip current, and the game's tooltip prefab.

### field `ReDefinition.Window.DialogTooltips.prefab`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogTooltips.cs#L24)

(with the comment of the run above)

### method `ReDefinition.Window.DialogTooltips.Attach(IEnumerable<DialogGUIBase>)`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogTooltips.cs#L27)

Gives every element with a tooltip, its children included, the game's tooltip controller.

### method `ReDefinition.Window.DialogTooltips.AttachWhenMade(DialogGUIBase)`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogTooltips.cs#L37)

For an element KSP creates itself, in one of its own dialogs: attached
from its update, once its object stands.

### method `ReDefinition.Window.DialogTooltips.Attach(DialogGUIBase)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/DialogTooltips.cs#L52)

One element and its children, a scroll list's layout among them.

