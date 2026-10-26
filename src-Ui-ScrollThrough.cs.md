# src/Ui/ScrollThrough.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/ScrollThrough.cs)

## class `ReDefinition.Ui.ScrollThrough`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/ScrollThrough.cs#L21)

The mouse wheel over a button still scrolls the list under it.

KSP's dialog button prefab carries an EventTrigger (UIButtonPrefab in
sharedassets0), and Unity's EventTrigger implements IScrollHandler.
The input module sends a scroll to the first object above the cursor that has
such a handler, so the button takes the wheel and the scroll list below it
never sees it.
KSP's own answer is EventTriggerForwarder, which adds a
Scroll entry that passes the event up the hierarchy.
The same entry is added here to every EventTrigger of the window that has none.
A text field takes the wheel too and drops it (TMP\_InputField.OnScroll with one line).
Each gets a ScrollForwarder beside it, which the input module calls along
with the field.

### method `ReDefinition.Ui.ScrollThrough.Apply(GameObject)`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/ScrollThrough.cs#L24)

Adds the Scroll entry to every EventTrigger of the window and a ScrollForwarder to every text field.

