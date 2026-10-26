# src/Scaling/ModWindowScale.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs)

### class `ReDefinition.Scaling.ModWindowScale`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L41)

Other mods' IMGUI windows at KSP's UI scale. KSP scales its own canvases but
no IMGUI window (it sets GUI.matrix nowhere; decompiled), so windows of mods
that do not scale themselves keep their pixel size. Unity keeps the GUI.matrix
a window is registered with and draws the window with it later
(GUI.BeginWindows keeps the matrix around the native calls; decompiled), and
maps the pointer back through it. So a prefix on every GUI.Window,
GUI.ModalWindow and GUILayout.Window (all take the id, the rect and the window
function first) sets a matrix that scales about the window's top left corner
as it was first drawn, shifted back onto the screen where the grown window
would leave it, and a postfix puts the one before back; a finalizer does so
where the call throws. The point scaled about stays put while the window is
dragged: GUI.DragWindow moves the rect by the pointer's travel mapped back
through the matrix, 1/scale of it, and a matrix that followed the corner
would leave the window behind the pointer (above 1) or ahead of it (below).
A dragged window comes back in the rect the last call returned; one passed in
anywhere else was placed by its mod's code (centred, clamped, a saved place
loaded), and is scaled about its new corner, so that it stands where it was
put and does not drift by (scale - 1) times the way it was moved.

Left as they are: a window drawn while GUI.matrix is not the identity; those
of Unity and KSP and ReDefinition's own; and those of mods that scale their
windows themselves -- with a matrix that is the identity at their own scale of
1 (MechJeb, Kerbal Alarm Clock, RCSBuildAid, Janitor's Closet, CameraTools),
or by UI\_SCALE in their size or text (Kopernicus, KSPCommunityFixes,
RemoteTech, KSP Craft Organizer); their sources read. The prefix runs first
and the postfix last among the patches of these methods, so that
ClickThroughBlocker's postfix, and ReDefinition's own (ModWindowClose, on
GUI.DoWindow within), see the window where it is drawn. Where each scaled
window is on the screen is kept for ReDefinition's click shield
(UnityMouseEvents): mods that keep clicks from going through test the rect
they passed in, which covers only the unscaled part. 4kSP's window scaler,
which does the same, is kept from installing (OtherScalers).

### constant `ReDefinition.Scaling.ModWindowScale.HarmonyId`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L44)

The Harmony id, and the priorities that put the prefix first and the postfix last among the patches.

### constant `ReDefinition.Scaling.ModWindowScale.First`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L45)

(with the comment of the run above)

### constant `ReDefinition.Scaling.ModWindowScale.Last`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Scaling.ModWindowScale.ScaleThemselves`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L49)

The assemblies of mods that scale their windows themselves, and ReDefinition's own.

### class `ReDefinition.Scaling.ModWindowScale.Drawn`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L56)

A scaled window as it was last drawn.

### field `ReDefinition.Scaling.ModWindowScale.Drawn.Area`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L59)

Where the window was last drawn, in the screen's pixels, and in which frame.

### field `ReDefinition.Scaling.ModWindowScale.Drawn.Frame`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Scaling.ModWindowScale.Drawn.Anchor`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L62)

The point the window is scaled about.

### field `ReDefinition.Scaling.ModWindowScale.Drawn.Returned`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L65)

Where the last call returned the window, in its own coordinates; a rect
passed in elsewhere was placed by code (AnchorOf).

### field `ReDefinition.Scaling.ModWindowScale.Drawn.HasReturned`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Scaling.ModWindowScale.Drawn.SeeThrough`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L69)

Drawn without a background (Kerbal Engineer's HUD read-outs): no window to
click on, so not shielded.

### field `ReDefinition.Scaling.ModWindowScale.scaled`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L73)

By the assembly of a window's function: whether its windows are scaled.

### field `ReDefinition.Scaling.ModWindowScale.drawn`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L77)

By window id: where a scaled window was last drawn, in the screen's pixels,
and the point it is scaled about. Windows not drawn for a while are dropped
now and then: a mod may draw each window under a new id.

### constant `ReDefinition.Scaling.ModWindowScale.PruneEvery`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Scaling.ModWindowScale.prunedFrame`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L79)

(with the comment of the run above)

### field `ReDefinition.Scaling.ModWindowScale.stale`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L80)

(with the comment of the run above)

### struct `ReDefinition.Scaling.ModWindowScale.State`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L84)

What the prefix hands the postfix: whether it set a matrix, and the one
before.

### field `ReDefinition.Scaling.ModWindowScale.State.Applied`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L87)

Whether the prefix set a matrix, the matrix before it, and whether the window has no background.

### field `ReDefinition.Scaling.ModWindowScale.State.Saved`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L88)

(with the comment of the run above)

### field `ReDefinition.Scaling.ModWindowScale.State.SeeThrough`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L89)

(with the comment of the run above)

### field `ReDefinition.Scaling.ModWindowScale.noted`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L92)

Whether the log has noted the first window scaled.

### field `ReDefinition.Scaling.ModWindowScale.Installed`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L94)

Whether the hooks are in: without them 4kSP's window scaling stays (OtherScalers).

### method `ReDefinition.Scaling.ModWindowScale.Install`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L97)

Patches every GUI.Window, GUI.ModalWindow and GUILayout.Window overload; from ScalingAddon.

### method `ReDefinition.Scaling.ModWindowScale.Hookable(MethodInfo)`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L112)

The id, the rect and the window function first, as every overload has them.

### method `ReDefinition.Scaling.ModWindowScale.Hook(MethodInfo)`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L122)

The overloads with a style take it fifth, after the title; the prefix of
those reads it by its place, as Harmony's \_\_args would build an array on
every call.

### method `ReDefinition.Scaling.ModWindowScale.StyleFifth(MethodInfo)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L129)

Whether the overload takes a GUIStyle fifth.

### method `ReDefinition.Scaling.ModWindowScale.Prefix(int,Rect,GUI.WindowFunction,State)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L136)

The prefix of the overloads without a style.

### method `ReDefinition.Scaling.ModWindowScale.PrefixStyled(int,Rect,GUI.WindowFunction,GUIStyle,State)`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L142)

The prefix of the overloads with a style fifth (StyleFifth).

### method `ReDefinition.Scaling.ModWindowScale.Begin(int,Rect,GUI.WindowFunction,GUIStyle)`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L149)

A window whose style draws no background is see-through; the overloads
without a style take the skin's window, which has one.

### method `ReDefinition.Scaling.ModWindowScale.Postfix(int,Rect,State)`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L189)

Where the window is drawn, noted, then the matrix before put back.

### method `ReDefinition.Scaling.ModWindowScale.Note(Dictionary<int,Drawn>,int,Rect,Vector2,bool)`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L207)

Where window `id` was drawn on the screen this frame and where its call returned it.

### method `ReDefinition.Scaling.ModWindowScale.AnchorOf(int,Rect)`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L225)

The point window id is scaled about: its top left corner when first drawn,
or when its code last put it somewhere other than where the call before
returned it.

### method `ReDefinition.Scaling.ModWindowScale.PlacedByCode(Vector2,Vector2)`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L241)

Half a pixel either way: a rect the mod rounds comes back a hair off
without having been moved.

### method `ReDefinition.Scaling.ModWindowScale.Finalizer(Exception,State)`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L247)

The matrix put back where the window's call threw, which skips the postfix.

### method `ReDefinition.Scaling.ModWindowScale.PointerOverScaledWindow`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L254)

Whether the pointer is over a scaled window drawn in the last frames. The
mouse is measured from the bottom left.

### method `ReDefinition.Scaling.ModWindowScale.Over(Dictionary<int,Drawn>)`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L260)

Over one of `windows` that has a background and was drawn in the last two frames.

### method `ReDefinition.Scaling.ModWindowScale.Prune(Dictionary<int,Drawn>)`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L275)

Only windows drawn in the last frames count (Over); a window not drawn for
PruneEvery frames is dropped with its anchor.

### method `ReDefinition.Scaling.ModWindowScale.Scaled(GUI.WindowFunction)`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ModWindowScale.cs#L287)

Whether the windows of the function's assembly are scaled: not Unity's, KSP's or those of ScaleThemselves.

