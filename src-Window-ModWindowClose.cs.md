# src/Window/ModWindowClose.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs)

## class `ReDefinition.Window.ModWindowClose`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L29)

A close button on the own settings window of a mod bundled here. Such a
window opens and closes with the mod's toolbar button, and EVE's and
Distant Object's have no close of their own.
That button is hidden while the mod's settings are bundled, so without this a window opened
through Advanced could not be closed at all.

A Harmony prefix on each of Unity's two window functions (Install) swaps the window function of a bundled mod's
settings window (IBundledMod.OwnWindow).
The new function draws a close button at its top right, then the mod's own.
The button comes first: these
windows call GUI.DragWindow last, and a control called earlier gets the
click.
It closes the window as the mod's button does
(ToolbarTakeover.CloseOwnWindow), and only while that button is hidden
here; with the bundling off the mods are as they were.
A postfix notes where the window is, for the click shield (UnityMouseEvents).

Both run for every window of every mod in every GUI event: a window of
another type costs a field read and a lookup by its type.

### constant `ReDefinition.Window.ModWindowClose.HarmonyId`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L32)

The Harmony id of the two hooks, and the close button's size in pixels.

### constant `ReDefinition.Window.ModWindowClose.Size`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Window.ModWindowClose.Closable.Mod`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L39)

The mod, the wrapping function handed to Unity, and the mod's own function.

### field `ReDefinition.Window.ModWindowClose.Closable.Outer`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Window.ModWindowClose.Closable.inner`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Window.ModWindowClose.Closable.Width`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L43)

The window's width in its own coordinates, where the button goes.

### field `ReDefinition.Window.ModWindowClose.Closable.Area`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L46)

Where it was last drawn, in the screen's pixels from the top left,
and in which frame.

### field `ReDefinition.Window.ModWindowClose.Closable.Frame`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L47)

(with the comment of the run above)

### constructor `ReDefinition.Window.ModWindowClose.Closable.Closable(IBundledMod,GUI.WindowFunction)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L50)

Wraps the mod's function; Outer is made once, so Unity sees the same delegate every event.

### method `ReDefinition.Window.ModWindowClose.Closable.Draw(int)`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L58)

The close button at the top right where the window is wide enough, then the mod's own content.

### field `ReDefinition.Window.ModWindowClose.Owner.Mod`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L81)

The mod, the type that draws its window, and the drawing method's name.

### field `ReDefinition.Window.ModWindowClose.Owner.Type`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L82)

(with the comment of the run above)

### field `ReDefinition.Window.ModWindowClose.Owner.Method`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L83)

(with the comment of the run above)

### field `ReDefinition.Window.ModWindowClose.owners`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L87)

Every bundled mod's settings window as an owner, null until the mods are built.

### field `ReDefinition.Window.ModWindowClose.anyStatic`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L90)

Whether any of those methods is static, drawn by a delegate with no
object to tell its type by.

### field `ReDefinition.Window.ModWindowClose.ownersOf`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L93)

By the type drawing a window: the owners it can be one of -- more than
one where their types are related -- or null.

### field `ReDefinition.Window.ModWindowClose.known`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L100)

By the mod's window function -- equal for the same method on the same
object however often a mod makes the delegate anew. Only the bundled
mods' settings windows; one not drawn for a few frames goes as another
is added, so that a window's object made anew at an opening leaves no
trail, and all of them at a scene change.

### field `ReDefinition.Window.ModWindowClose.lastDrawn`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L106)

By mod: when its own settings window was last drawn with the close
button, in unscaled seconds -- for the settings window's sync, which
follows all of a mod's settings only while its window is open.

### method `ReDefinition.Window.ModWindowClose.RecentlyOpen(IBundledMod)`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L112)

Whether the mod's own settings window was drawn within the last second:
long enough for the sync, a few times a second, to see what was applied
there just before it closed. Known once the mods are built, however
the window was opened.

### field `ReDefinition.Window.ModWindowClose.expected`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L121)

A mod's own window opened from ReDefinition's window, and when: a second
later the log says whether it was drawn, and where -- a window drawn off
the screen or not at all looks the same to the player.

### field `ReDefinition.Window.ModWindowClose.due`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L122)

(with the comment of the run above)

### method `ReDefinition.Window.ModWindowClose.ExpectOpening(IBundledMod)`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L125)

Notes the opening of a mod's own window, for the report a second later.

### method `ReDefinition.Window.ModWindowClose.ReportOpening`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L131)

From ModWindowsAddon's Update.

### method `ReDefinition.Window.ModWindowClose.Install`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L159)

Installs the prefixes and the postfix on GUILayout.DoWindow and GUI.DoWindow.
Every IMGUI window is drawn through one of those two functions of Unity's IMGUIModule (decompiled).
GUILayout.DoWindow is called by GUILayout.Window and its overloads.
GUI.DoWindow is called by GUI.Window, and by GUILayout.DoWindow in turn with a window function of
Unity's own (LayoutedWindow).
ClickThroughBlocker's windows end in the same two.

### method `ReDefinition.Window.ModWindowClose.Forget`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L171)

Drops every wrapped window: at a scene change.

### method `ReDefinition.Window.ModWindowClose.PointerOverModWindow`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L178)

Whether the cursor is over a bundled mod's own window drawn in the last
frames. The mouse is measured from the bottom left.

### method `ReDefinition.Window.ModWindowClose.LayoutWindowPrefix(GUI.WindowFunction,Rect,object)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L193)

GUILayout.DoWindow's prefix: the window function swapped where it is a bundled mod's settings window.

### method `ReDefinition.Window.ModWindowClose.WindowPrefix(GUI.WindowFunction,Rect,object)`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L199)

GUI.DoWindow's prefix, the same for windows drawn without layout.

### method `ReDefinition.Window.ModWindowClose.WindowPostfix(Rect,object)`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L208)

Where the window is as Unity returns it -- moved, and grown by its
layout, which the rect passed in is not yet -- in the screen's pixels
through GUI.matrix, as ClickThroughBlocker's IMGUIWindowTracker
records it.

### method `ReDefinition.Window.ModWindowClose.Swap(GUI.WindowFunction,Rect)`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L231)

In every OnGUI of every window: nothing may escape.

### method `ReDefinition.Window.ModWindowClose.Resolve`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L277)

Builds the owners from the installed mods' OwnWindow, once the mods are built; false before.
Nothing is looked up before the mods are built: built from here, in the first window
any mod draws, they would be built while the game still loads, before the
configs they read.

### method `ReDefinition.Window.ModWindowClose.OwnersOf(Type)`

[line 297](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L297)

The owners a type drawing a window can be, by type and its bases, looked up once per type; null for none.

### method `ReDefinition.Window.ModWindowClose.ClosableFor(GUI.WindowFunction,IBundledMod)`

[line 313](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L313)

The wrapper of that window function, made on first use; wrappers not drawn for over two frames go.

## class `ReDefinition.Window.ModWindowClose.Closable`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L36)

One mod window's swap: the mod's own window function wrapped in one that draws the close button first.

## class `ReDefinition.Window.ModWindowClose.Owner`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L78)

A bundled mod's settings window: drawn by the method of this name on
this type or one derived from it. Distant Object's is a plain
SettingsGui, held by one MonoBehaviour per scene (SettingsGuiOnMainMenu,
SettingsGuiOnGameScenes; decompiled).

