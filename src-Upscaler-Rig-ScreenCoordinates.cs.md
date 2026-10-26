# src/Upscaler/Rig/ScreenCoordinates.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ScreenCoordinates.cs)

## class `ReDefinition.Upscaler.ScreenCoordinates`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ScreenCoordinates.cs#L26)

The screen's pixels for every camera the rig draws into its texture in place of the
screen.

A camera with a target texture measures its screen space in that texture's pixels:
Unity's WorldToScreenPoint, ScreenPointToRay and the rest take pixelRect, the target's
size times the camera's rect. Everything outside the drawing means the screen's pixels
by them (Scale). At a render size below the screen's, a part was picked away
from the cursor, and the markers sat away from what they mark.

So the five conversions between the screen and the world or the viewport take and
give the screen's pixels for those cameras, outside of their own drawing. Inside it
(Camera.current is the camera) what is drawn into the texture means its pixels, as
Vectrosity's lines drawn in OnPostRender and the mods' GL lines. Unity's mouse
event pass sees the cameras with the screen as their target (UnityMouseEvents), and
nothing is scaled then. The cameras' pixelWidth, pixelHeight and pixelRect stay the
texture's: Scatterer, EVE, TUFX and KSP's highlighting size their render targets by
them. KSPCommunityFixes' faster projection for Vectrosity (OptimisedVectorLines)
reads pixelRect and keeps the texture's pixels both ways, as its 3D lines need.

### method `ReDefinition.Upscaler.ScreenCoordinates.Awake`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ScreenCoordinates.cs#L30)

Patches the five conversions once at start-up, then removes itself.

### method `ReDefinition.Upscaler.ScreenCoordinates.Scale(Camera,float,float)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ScreenCoordinates.cs#L61)

Render pixels per screen pixel for this call, or false where it is to stay as it is. Everything outside
the drawing means the screen's pixels. That is the mouse position (Input.mousePosition), and KSP's markers
on its UI canvases over the map and the flight (UIMasterController, OrbitRendererBase, PatchedConics,
ManeuverGizmo, RectTransformUtility.WorldToScreenPoint). It is also the picking of parts under the cursor
(Mouse, EditorLogic: ScreenPointToRay(Input.mousePosition)), and what the mods draw over the scene or pick
in it. Their DLLs call them: MechJeb, Kerbal Engineer, Trajectories, Waypoint Manager, Distant Object,
Kopernicus, Firefly, FreeIva, EVE's cloud painter.

### method `ReDefinition.Upscaler.ScreenCoordinates.ToScreen(Camera,Vector3)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ScreenCoordinates.cs#L70)

Postfix of WorldToScreenPoint and ViewportToScreenPoint: the texture's pixels Unity answers turned
into the screen's.

### method `ReDefinition.Upscaler.ScreenCoordinates.FromScreen(Camera,Vector3)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ScreenCoordinates.cs#L80)

Prefix of ScreenToWorldPoint and ScreenToViewportPoint: the screen position given turned into the
texture's pixels before Unity reads it.

### method `ReDefinition.Upscaler.ScreenCoordinates.RayFromScreen(Camera,Vector2)`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/ScreenCoordinates.cs#L90)

Prefix of ScreenPointToRay: the screen position turned into the texture's pixels, so the ray goes
through the point under the cursor.

