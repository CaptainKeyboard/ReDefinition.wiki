# src/Scaling/ScalingHooks.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs)

## class `ReDefinition.Scaling.ScalingHooks`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L31)

What KSP sizes once, as it makes it, at a fixed number of pixels
(src/Scaling/README.md; decompiled).
The editor's move and rotate gizmos have ScreenSpaceObjectScaling.screenSize,
from the prefab, over Screen.height, as the maneuver gizmo.
The orbit lines are 5 px (OrbitRendererBase.MakeLine), the target's orbit 5 px
(OrbitTargeter.DottedLineUpdate), and the patches PatchRendering.lineWidth
(MakeVector).
The portrait gallery's room comes from GetMaxGalleryCapacity, which divides the screen's
pixels by the portrait's width in canvas units, so at a UI scale above 1 it
counts room for more portraits than fit.
The map captions' bounds are textBounds, which MapNode.UpdateCaptionText keeps in the
caption's own units, and MoveAwayFromEachOthers adds them to its position on
the screen. A map node scaled by MapNodeScale draws them larger.

A postfix on each sets them from what KSP made, times UiScaling.World.
The gallery's postfix uses the UI and crew scales it is drawn at.
No other mod sizes these (their sources were read).
KSPCommunityFixes patches the gizmos' undo and the portraits' enabling only, and Kopernicus the orbits' colours.

### constant `ReDefinition.Scaling.ScalingHooks.HarmonyId`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L34)

The id the postfixes are installed under.

### constant `ReDefinition.Scaling.ScalingHooks.OrbitLine`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L37)

KSP's orbit and target line widths (OrbitRendererBase.MakeLine,
OrbitTargeter.DottedLineUpdate).

### constant `ReDefinition.Scaling.ScalingHooks.Any`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L40)

The binding of every member looked up.

### field `ReDefinition.Scaling.ScalingHooks.PatchLine`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L43)

The patch's VectorLine, which PatchRendering keeps private.

### field `ReDefinition.Scaling.ScalingHooks.OffsetScaling`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L45)

The gizmos' own ScreenSpaceObjectScaling, which they size by.

### field `ReDefinition.Scaling.ScalingHooks.RotateScaling`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L46)

(with the comment of the run above)

### method `ReDefinition.Scaling.ScalingHooks.Targets`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L50)

Every method hooked here and the postfix on it, for the install and the
tests (ScalingHookTests).

### method `ReDefinition.Scaling.ScalingHooks.Target(MethodBase,string)`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L66)

A method with the name of its postfix, for Targets.

### method `ReDefinition.Scaling.ScalingHooks.Install`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L72)

Patches every target with its postfix; from ScalingAddon.

### method `ReDefinition.Scaling.ScalingHooks.GizmoPostfix(Component)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L83)

The gizmo's screen size, from its prefab, times the scale as the gizmo attaches.

### method `ReDefinition.Scaling.ScalingHooks.CaptionPostfix(MapNode,Bounds)`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L94)

The caption's bounds at the size its node is drawn.

### method `ReDefinition.Scaling.ScalingHooks.OrbitLinePostfix(VectorLine)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L102)

An orbit's line at KSP's 5 px times the scale, as it is made.

### method `ReDefinition.Scaling.ScalingHooks.TargetLinePostfix(VectorLine)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L108)

Called every frame; the line is made once.

### method `ReDefinition.Scaling.ScalingHooks.PatchLinePostfix(PatchRendering)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L116)

A patch's line at its own width (PatchRendering.lineWidth) times the scale.

### method `ReDefinition.Scaling.ScalingHooks.GalleryPostfix(float,float,int)`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L128)

The room in the screen's pixels, the portrait at the UI scale and the crew
element's scale (FlightUIModeController.SetUIElementScale, while element
scaling is on).

