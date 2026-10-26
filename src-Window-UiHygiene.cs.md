# src/Window/UiHygiene.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UiHygiene.cs)

### class `ReDefinition.Window.UiHygiene`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UiHygiene.cs#L33)

What every control ReDefinition makes itself has to get right, in one place.

The keyboard. KSP's event system sends navigation events, with Submit on
Return and on Space and the directions on the arrow keys and W, A, S, D
(InputManager, globalgamemanagers; EventSystem.sendNavigationEvents,
sharedassets7). A Selectable is selected by a click unless its navigation is
None (Selectable.OnPointerDown; UnityEngine.UI.dll, decompiled), and what is
selected is pressed again by Space or Return and hands the selection on at a
direction key: a button clicked in flight would be pressed again by the
staging key. KSP's own dialog prefabs have navigation None (UIButtonPrefab,
UITogglePrefab, UISliderPrefab; sharedassets0); a Button added at run time
has Automatic. So every Selectable made or added here is set to None
(MouseOnly). A text field selects itself at a click whatever its navigation
(TMP\_InputField.OnPointerDown) and stays selected after its edit ends, when
Space or Return would open it again: it is let go then (Release).

The layer. A GameObject made at run time is on layer 0; KSP's UI is on its
UI layer (Child).

The tooltip. KSP's own: a TooltipController\_Text on the object with the
game's Tooltip\_Text prefab (Tooltip). On the HUD and in the editors its text
is as KSP's there: a name or two or three words in title case, "Toggle SAS",
"Warp to Sunrise". Rows of a settings dialog explain in sentences, as KSP's
settings do.

### method `ReDefinition.Window.UiHygiene.MouseOnly(Selectable)`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UiHygiene.cs#L36)

A Selectable taken off the keyboard's navigation, so that Space, Return and the direction keys leave it alone.

### method `ReDefinition.Window.UiHygiene.MouseOnly(GameObject)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UiHygiene.cs#L47)

Every Selectable under `root`, itself included: buttons, toggles,
sliders, scroll bars and text fields.

### method `ReDefinition.Window.UiHygiene.Tooltip(GameObject,string)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UiHygiene.cs#L56)

KSP's tooltip on `target`, which has to answer the pointer itself or hold
something that does. Null, and no tooltip, where the game's prefab is
not there.

### method `ReDefinition.Window.UiHygiene.Child(string,Transform,Type[])`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UiHygiene.cs#L82)

A new object under `parent`, on its layer, placed in its space.

### method `ReDefinition.Window.UiHygiene.DeferInteractable(System.Collections.Generic.IEnumerable<DialogGUIBase>)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UiHygiene.cs#L97)

A dialog element goes grey or live as its OptionInteractableCondition
turns (DialogGUIBase.Update; decompiled): KSP notes the new state and
sets it on the element's Selectables -- found without the inactive ones,
so that an element hidden at that moment (another page, a folded group)
is noted as changed, nothing is set, and it is never set again. Each
condition is wrapped: while the element is hidden it answers what it
answered last, and the change is seen once the element shows.

### method `ReDefinition.Window.UiHygiene.KspOwn(Func<bool>)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UiHygiene.cs#L119)

Whether the condition is KSP's own default, compiled into KSP's assembly.

### property `ReDefinition.Window.UiHygiene.Typing`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UiHygiene.cs#L135)

Whether a text field of KSP's UI has the keyboard and is being typed
into. While it is, a key typed is text, not a hotkey. A mod's IMGUI
field is not asked: IMGUI keeps its keyboard control on a field long
after the typing (until another of its controls is clicked), and the
hotkeys would stay dead for as long.

### field `ReDefinition.Window.UiHygiene.typed`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UiHygiene.cs#L153)

Asked every frame for a dialog: lets go of its text field once an edit
in it has ended. Only a field that was seen being typed into: one just
clicked is selected a frame before it takes the keyboard, and letting
go of it then would keep it from ever taking it.

### method `ReDefinition.Window.UiHygiene.ReleaseEnded(GameObject)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UiHygiene.cs#L156)

Lets go of a text field under `root` whose edit has ended, once it was seen being typed into.

### method `ReDefinition.Window.UiHygiene.Release(GameObject)`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UiHygiene.cs#L176)

Lets go of a text field under `root` that is still selected though its
edit has ended: for the moment the typing is seen to end.

### class `ReDefinition.Window.ScrollForwarder`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UiHygiene.cs#L189)

Passes the mouse wheel on to what is above: on a text field, which takes the
wheel and, with one line, does nothing with it (TMP\_InputField.OnScroll), so
that the list it stands in scrolls (ScrollThrough).

### method `ReDefinition.Window.ScrollForwarder.OnScroll(PointerEventData)`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/UiHygiene.cs#L192)

Hands the scroll to the first scroll handler above the object.

