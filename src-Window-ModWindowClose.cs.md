# src/Window/ModWindowClose.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs)

### class `ReDefinition.Window.ModWindowClose`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L35)

A close button on the own settings window of a mod bundled here. Such a
window opens and closes with the mod's toolbar button -- EVE's and
Distant Object's have no close of their own -- and that button is hidden
while the mod's settings are bundled, so without this a window opened
through Advanced could not be closed at all.

Every IMGUI window is drawn through one of two functions of Unity's
IMGUIModule, decompiled: GUILayout.DoWindow, which GUILayout.Window and
its overloads call, and GUI.DoWindow, which GUI.Window calls -- and which
GUILayout.DoWindow calls in turn with a window function of Unity's own
(LayoutedWindow). ClickThroughBlocker's windows end in the same two. A
Harmony prefix on each swaps the window function of a bundled mod's
settings window (IBundledMod.OwnWindow) for one that draws a close button
at its top right, then the mod's own. The button comes first: these
windows call GUI.DragWindow last, and a control called earlier gets the
click. It closes the window as the mod's button does
(ToolbarTakeover.CloseOwnWindow) -- and only while that button is hidden
here; with the bundling off the mods are as they were. A postfix notes
where the window is, for the click shield (UnityMouseEvents).

Both run for every window of every mod in every GUI event: a window of
another type costs a field read and a lookup by its type. Nothing is
looked up before the mods are built: built from here, in the first window
any mod draws, they would be built while the game still loads, before the
configs they read.

### constant `ReDefinition.Window.ModWindowClose.HarmonyId`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L38)

The Harmony id of the two hooks, and the close button's size in pixels.

### constant `ReDefinition.Window.ModWindowClose.Size`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L39)

(with the comment of the run above)

### class `ReDefinition.Window.ModWindowClose.Closable`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L42)

One mod window's swap: the mod's own window function wrapped in one that draws the close button first.

### field `ReDefinition.Window.ModWindowClose.Closable.Mod`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L45)

The mod, the wrapping function handed to Unity, and the mod's own function.

### field `ReDefinition.Window.ModWindowClose.Closable.Outer`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Window.ModWindowClose.Closable.inner`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Window.ModWindowClose.Closable.Width`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L49)

The window's width in its own coordinates, where the button goes.

### field `ReDefinition.Window.ModWindowClose.Closable.Area`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L52)

Where it was last drawn, in the screen's pixels from the top left,
and in which frame.

### field `ReDefinition.Window.ModWindowClose.Closable.Frame`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L53)

(with the comment of the run above)

### constructor `ReDefinition.Window.ModWindowClose.Closable.Closable(IBundledMod,GUI.WindowFunction)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L56)

Wraps the mod's function; Outer is made once, so Unity sees the same delegate every event.

### method `ReDefinition.Window.ModWindowClose.Closable.Draw(int)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L64)

The close button at the top right where the window is wide enough, then the mod's own content.

### class `ReDefinition.Window.ModWindowClose.Owner`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L84)

A bundled mod's settings window: drawn by the method of this name on
this type or one derived from it. Distant Object's is a plain
SettingsGui, held by one MonoBehaviour per scene (SettingsGuiOnMainMenu,
SettingsGuiOnGameScenes; decompiled).

### field `ReDefinition.Window.ModWindowClose.Owner.Mod`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L87)

The mod, the type that draws its window, and the drawing method's name.

### field `ReDefinition.Window.ModWindowClose.Owner.Type`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L88)

(with the comment of the run above)

### field `ReDefinition.Window.ModWindowClose.Owner.Method`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L89)

(with the comment of the run above)

### field `ReDefinition.Window.ModWindowClose.owners`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L93)

Every bundled mod's settings window as an owner, null until the mods are built.

### field `ReDefinition.Window.ModWindowClose.anyStatic`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L96)

Whether any of those methods is static, drawn by a delegate with no
object to tell its type by.

### field `ReDefinition.Window.ModWindowClose.ownersOf`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L99)

By the type drawing a window: the owners it can be one of -- more than
one where their types are related -- or null.

### field `ReDefinition.Window.ModWindowClose.known`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L106)

By the mod's window function -- equal for the same method on the same
object however often a mod makes the delegate anew. Only the bundled
mods' settings windows; one not drawn for a few frames goes as another
is added, so that a window's object made anew at an opening leaves no
trail, and all of them at a scene change.

### field `ReDefinition.Window.ModWindowClose.lastDrawn`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L112)

By mod: when its own settings window was last drawn with the close
button, in unscaled seconds -- for the settings window's sync, which
follows all of a mod's settings only while its window is open.

### method `ReDefinition.Window.ModWindowClose.RecentlyOpen(IBundledMod)`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L118)

Whether the mod's own settings window was drawn within the last second:
long enough for the sync, a few times a second, to see what was applied
there just before it closed. Known once the mods are built, however
the window was opened.

### field `ReDefinition.Window.ModWindowClose.expected`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L127)

A mod's own window opened from ReDefinition's window, and when: a second
later the log says whether it was drawn, and where -- a window drawn off
the screen or not at all looks the same to the player.

### field `ReDefinition.Window.ModWindowClose.due`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L128)

(with the comment of the run above)

### method `ReDefinition.Window.ModWindowClose.ExpectOpening(IBundledMod)`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L131)

Notes the opening of a mod's own window, for the report a second later.

### method `ReDefinition.Window.ModWindowClose.ReportOpening`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L137)

From ModWindowsAddon's Update.

### method `ReDefinition.Window.ModWindowClose.Install`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L160)

Installs the prefixes and the postfix on GUILayout.DoWindow and GUI.DoWindow.

### method `ReDefinition.Window.ModWindowClose.Forget`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L172)

Drops every wrapped window: at a scene change.

### method `ReDefinition.Window.ModWindowClose.PointerOverModWindow`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L179)

Whether the cursor is over a bundled mod's own window drawn in the last
frames. The mouse is measured from the bottom left.

### method `ReDefinition.Window.ModWindowClose.LayoutWindowPrefix(GUI.WindowFunction,Rect,object)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L194)

GUILayout.DoWindow's prefix: the window function swapped where it is a bundled mod's settings window.

### method `ReDefinition.Window.ModWindowClose.WindowPrefix(GUI.WindowFunction,Rect,object)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L200)

GUI.DoWindow's prefix, the same for windows drawn without layout.

### method `ReDefinition.Window.ModWindowClose.WindowPostfix(Rect,object)`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L209)

Where the window is as Unity returns it -- moved, and grown by its
layout, which the rect passed in is not yet -- in the screen's pixels
through GUI.matrix, as ClickThroughBlocker's IMGUIWindowTracker
records it.

### method `ReDefinition.Window.ModWindowClose.Swap(GUI.WindowFunction,Rect)`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L232)

In every OnGUI of every window: nothing may escape.

### method `ReDefinition.Window.ModWindowClose.Resolve`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L275)

Builds the owners from the installed mods' OwnWindow, once the mods are built; false before.

### method `ReDefinition.Window.ModWindowClose.OwnersOf(Type)`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L295)

The owners a type drawing a window can be, by type and its bases, looked up once per type; null for none.

### method `ReDefinition.Window.ModWindowClose.ClosableFor(GUI.WindowFunction,IBundledMod)`

[line 311](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowClose.cs#L311)

The wrapper of that window function, made on first use; wrappers not drawn for over two frames go.

