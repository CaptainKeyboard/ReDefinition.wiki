# src/Scaling/ModWindowScale.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs)

## class `ReDefinition.Scaling.ModWindowScale`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L27)

Other mods' IMGUI windows at KSP's UI scale. KSP scales its own canvases but
no IMGUI window (it sets GUI.matrix nowhere; decompiled), so windows of mods
that do not scale themselves keep their pixel size. Unity keeps the GUI.matrix
a window is registered with and draws the window with it later
(GUI.BeginWindows keeps the matrix around the native calls; decompiled), and
maps the pointer back through it. So a prefix on every GUI.Window,
GUI.ModalWindow and GUILayout.Window overload sets a matrix that scales about
the window's top left corner as it was first drawn. All overloads take the id,
the rect and the window function first (Hookable).
The matrix shifts the window back onto the screen where the grown window would leave it.
A postfix puts the matrix before back, and a finalizer does so where the call throws.
AnchorOf explains why the point scaled about stays put.

A window drawn while GUI.matrix is not the identity stays as it is.
So do the windows of Unity, KSP, ReDefinition and the mods in ScaleThemselves.
ModWindowScale.First and ModWindowScale.Last put the patches in order.
ModWindowScale.drawn keeps where each scaled window is for ReDefinition's click shield (UnityMouseEvents).
4kSP's window scaler, which does the same, is kept from installing (OtherScalers).

### constant `ReDefinition.Scaling.ModWindowScale.HarmonyId`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L32)

The Harmony id, and the priorities that put the prefix first and the postfix last among the patches.
So ClickThroughBlocker's postfix and ReDefinition's own (ModWindowClose, on GUI.DoWindow within)
see the window where it is drawn.

### constant `ReDefinition.Scaling.ModWindowScale.First`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L33)

(with the comment of the run above)

### constant `ReDefinition.Scaling.ModWindowScale.Last`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Scaling.ModWindowScale.ScaleThemselves`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L40)

The assemblies of mods that scale their windows themselves, and ReDefinition's own.
MechJeb, Kerbal Alarm Clock, RCSBuildAid, Janitor's Closet and CameraTools use a matrix that is the identity
at their own scale of 1. Kopernicus, KSPCommunityFixes, RemoteTech and KSP Craft Organizer use UI\_SCALE in
their size or text. Their sources were read.

### field `ReDefinition.Scaling.ModWindowScale.Drawn.Area`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L50)

Where the window was last drawn, in the screen's pixels, and in which frame.

### field `ReDefinition.Scaling.ModWindowScale.Drawn.Frame`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Scaling.ModWindowScale.Drawn.Anchor`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L53)

The point the window is scaled about.

### field `ReDefinition.Scaling.ModWindowScale.Drawn.Returned`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L58)

Where the last call returned the window, in its own coordinates.
A rect passed in elsewhere was placed by its mod's code (centred, clamped, a saved place loaded).
It is scaled about its new corner, so that it stands where it was put
and does not drift by (scale - 1) times the way it was moved (AnchorOf).

### field `ReDefinition.Scaling.ModWindowScale.Drawn.HasReturned`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Scaling.ModWindowScale.Drawn.SeeThrough`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L62)

Drawn without a background (Kerbal Engineer's HUD read-outs): no window to
click on, so not shielded.

### field `ReDefinition.Scaling.ModWindowScale.scaled`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L66)

By the assembly of a window's function: whether its windows are scaled.

### field `ReDefinition.Scaling.ModWindowScale.drawn`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L72)

By window id: where a scaled window was last drawn, in the screen's pixels,
and the point it is scaled about. Windows not drawn for a while are dropped
now and then: a mod may draw each window under a new id.
The click shield reads the areas: mods that keep clicks from going through test the rect they passed in,
which covers only the unscaled part.

### constant `ReDefinition.Scaling.ModWindowScale.PruneEvery`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Scaling.ModWindowScale.prunedFrame`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L74)

(with the comment of the run above)

### field `ReDefinition.Scaling.ModWindowScale.stale`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L75)

(with the comment of the run above)

### field `ReDefinition.Scaling.ModWindowScale.State.Applied`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L82)

Whether the prefix set a matrix, the matrix before it, and whether the window has no background.

### field `ReDefinition.Scaling.ModWindowScale.State.Saved`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L83)

(with the comment of the run above)

### field `ReDefinition.Scaling.ModWindowScale.State.SeeThrough`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L84)

(with the comment of the run above)

### field `ReDefinition.Scaling.ModWindowScale.noted`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L87)

Whether the log has noted the first window scaled.

### field `ReDefinition.Scaling.ModWindowScale.Installed`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L89)

Whether the hooks are in: without them 4kSP's window scaling stays (OtherScalers).

### method `ReDefinition.Scaling.ModWindowScale.Install`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L92)

Patches every GUI.Window, GUI.ModalWindow and GUILayout.Window overload; from ScalingAddon.

### method `ReDefinition.Scaling.ModWindowScale.Hookable(MethodInfo)`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L107)

The id, the rect and the window function first, as every overload has them.

### method `ReDefinition.Scaling.ModWindowScale.Hook(MethodInfo)`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L117)

The overloads with a style take it fifth, after the title; the prefix of
those reads it by its place, as Harmony's \_\_args would build an array on
every call.

### method `ReDefinition.Scaling.ModWindowScale.StyleFifth(MethodInfo)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L124)

Whether the overload takes a GUIStyle fifth.

### method `ReDefinition.Scaling.ModWindowScale.Prefix(int,Rect,GUI.WindowFunction,State)`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L131)

The prefix of the overloads without a style.

### method `ReDefinition.Scaling.ModWindowScale.PrefixStyled(int,Rect,GUI.WindowFunction,GUIStyle,State)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L137)

The prefix of the overloads with a style fifth (StyleFifth).

### method `ReDefinition.Scaling.ModWindowScale.Begin(int,Rect,GUI.WindowFunction,GUIStyle)`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L144)

A window whose style draws no background is see-through; the overloads
without a style take the skin's window, which has one.

### method `ReDefinition.Scaling.ModWindowScale.Postfix(int,Rect,State)`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L184)

Where the window is drawn, noted, then the matrix before put back.

### method `ReDefinition.Scaling.ModWindowScale.Note(Dictionary<int,Drawn>,int,Rect,Vector2,bool)`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L202)

Where window `id` was drawn on the screen this frame and where its call returned it.

### method `ReDefinition.Scaling.ModWindowScale.AnchorOf(int,Rect)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L223)

The point window id is scaled about: its top left corner when first drawn,
or when its code last put it somewhere other than where the call before
returned it.
The point stays put while the window is dragged: GUI.DragWindow moves the rect by the pointer's travel
mapped back through the matrix, 1/scale of it. A matrix that followed the corner would leave the window
behind the pointer (above 1) or ahead of it (below).

### method `ReDefinition.Scaling.ModWindowScale.PlacedByCode(Vector2,Vector2)`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L239)

Half a pixel either way: a rect the mod rounds comes back a hair off
without having been moved.

### method `ReDefinition.Scaling.ModWindowScale.Finalizer(Exception,State)`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L245)

The matrix put back where the window's call threw, which skips the postfix.

### method `ReDefinition.Scaling.ModWindowScale.PointerOverScaledWindow`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L252)

Whether the pointer is over a scaled window drawn in the last frames. The
mouse is measured from the bottom left.

### method `ReDefinition.Scaling.ModWindowScale.Over(Dictionary<int,Drawn>)`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L258)

Over one of `windows` that has a background and was drawn in the last two frames.

### method `ReDefinition.Scaling.ModWindowScale.Prune(Dictionary<int,Drawn>)`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L273)

Only windows drawn in the last frames count (Over); a window not drawn for
PruneEvery frames is dropped with its anchor.

### method `ReDefinition.Scaling.ModWindowScale.Scaled(GUI.WindowFunction)`

[line 285](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L285)

Whether the windows of the function's assembly are scaled: not Unity's, KSP's or those of ScaleThemselves.

## class `ReDefinition.Scaling.ModWindowScale.Drawn`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L47)

A scaled window as it was last drawn.

## struct `ReDefinition.Scaling.ModWindowScale.State`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L79)

What the prefix hands the postfix: whether it set a matrix, and the one
before.

