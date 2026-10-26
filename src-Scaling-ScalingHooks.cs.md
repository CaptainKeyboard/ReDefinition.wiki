# src/Scaling/ScalingHooks.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs)

### class `ReDefinition.Scaling.ScalingHooks`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L30)

What KSP sizes once, as it makes it, at a fixed number of pixels
(docs/development/ui-scaling.md; decompiled):
- the editor's move and rotate gizmos: ScreenSpaceObjectScaling.screenSize,
from the prefab, over Screen.height, as the maneuver gizmo;
- the orbit lines: 5 px (OrbitRendererBase.MakeLine), the target's orbit 5 px
(OrbitTargeter.DottedLineUpdate), the patches PatchRendering.lineWidth
(MakeVector);
- the portrait gallery's room: GetMaxGalleryCapacity divides the screen's
pixels by the portrait's width in canvas units, so at a UI scale above 1 it
counts room for more portraits than fit;
- the map captions' bounds (MapNode.UpdateCaptionText keeps textBounds in the
caption's own units, and MoveAwayFromEachOthers adds them to its position on
the screen), which a map node scaled by MapNodeScale draws larger.
A postfix on each sets them from what KSP made, times UiScaling.World; the
gallery's by the UI and crew scales it is drawn at. No other mod sizes these
(their sources read: KSPCommunityFixes patches the gizmos' undo and the
portraits' enabling only, Kopernicus the orbits' colours).

### constant `ReDefinition.Scaling.ScalingHooks.HarmonyId`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L33)

The id the postfixes are installed under.

### constant `ReDefinition.Scaling.ScalingHooks.OrbitLine`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L36)

KSP's orbit and target line widths (OrbitRendererBase.MakeLine,
OrbitTargeter.DottedLineUpdate).

### constant `ReDefinition.Scaling.ScalingHooks.Any`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L39)

The binding of every member looked up.

### field `ReDefinition.Scaling.ScalingHooks.PatchLine`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L42)

The patch's VectorLine, which PatchRendering keeps private.

### field `ReDefinition.Scaling.ScalingHooks.OffsetScaling`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L44)

The gizmos' own ScreenSpaceObjectScaling, which they size by.

### field `ReDefinition.Scaling.ScalingHooks.RotateScaling`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L45)

(with the comment of the run above)

### method `ReDefinition.Scaling.ScalingHooks.Targets`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L49)

Every method hooked here and the postfix on it, for the install and the
tests (ScalingHookTests).

### method `ReDefinition.Scaling.ScalingHooks.Target(MethodBase,string)`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L65)

A method with the name of its postfix, for Targets.

### method `ReDefinition.Scaling.ScalingHooks.Install`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L71)

Patches every target with its postfix; from ScalingAddon.

### method `ReDefinition.Scaling.ScalingHooks.GizmoPostfix(Component)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L82)

The gizmo's screen size, from its prefab, times the scale as the gizmo attaches.

### method `ReDefinition.Scaling.ScalingHooks.CaptionPostfix(MapNode,Bounds)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L93)

The caption's bounds at the size its node is drawn.

### method `ReDefinition.Scaling.ScalingHooks.OrbitLinePostfix(VectorLine)`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L101)

An orbit's line at KSP's 5 px times the scale, as it is made.

### method `ReDefinition.Scaling.ScalingHooks.TargetLinePostfix(VectorLine)`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L107)

Called every frame; the line is made once.

### method `ReDefinition.Scaling.ScalingHooks.PatchLinePostfix(PatchRendering)`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L115)

A patch's line at its own width (PatchRendering.lineWidth) times the scale.

### method `ReDefinition.Scaling.ScalingHooks.GalleryPostfix(float,float,int)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scaling/ScalingHooks.cs#L127)

The room in the screen's pixels, the portrait at the UI scale and the crew
element's scale (FlightUIModeController.SetUIElementScale, while element
scaling is on).

