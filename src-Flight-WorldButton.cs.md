# src/Flight/WorldButton.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs)

### class `ReDefinition.Flight.WorldButton`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L26)

A button standing in the world, on a canvas of its own in world space that
the scene's camera draws with the rest (Canvas.renderMode WorldSpace, on the
layer of the vessel's parts): what stands before it, a vessel, a building,
the ground, hides it, and a click on it where a part stands before it goes
to the part (GraphicRaycaster.blockingObjects ThreeD). It turns to face the
camera and has a size in the world, so that it grows smaller as the camera
draws away; on the screen it is kept between MinPixels and MaxPixels, and
it goes where it would be smaller than MinPixels. Clicks are measured with a
camera of its own that follows the scene's and draws nothing (Eyes): the
upscaler has the scene's camera draw into a texture of the render size, and
a ray from the screen's pixels would miss there. It looks like one of the
space centre's facility buttons (KscButtons) where those are held, else a
short name in KSP's font on a round plate. It goes with the add-on that made
it (Destroy).

### constant `ReDefinition.Flight.WorldButton.Size`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L30)

The canvas's units: the button's size in them, and its pixels on the
screen at KSP's UI scale of 1.

### constant `ReDefinition.Flight.WorldButton.MinPixels`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L31)

(with the comment of the run above)

### constant `ReDefinition.Flight.WorldButton.MaxPixels`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Flight.WorldButton.Plate`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Flight.WorldButton.BlockingMask`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L37)

GraphicRaycaster keeps its mask in a field of its own, without a setter
in this Unity (UnityEngine.UI.dll, decompiled).

### field `ReDefinition.Flight.WorldButton.root`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L43)

The canvas in the world and its object; its size in metres; the button's rectangle, picture, fallback label,
Button and tooltip; its name, for the log; the space centre's button it was asked to look like, and whether it
shows that one rather than the fallback.

### field `ReDefinition.Flight.WorldButton.canvas`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Flight.WorldButton.metres`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Flight.WorldButton.rect`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Flight.WorldButton.face`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Flight.WorldButton.label`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Flight.WorldButton.button`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Flight.WorldButton.tooltip`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Flight.WorldButton.name`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Flight.WorldButton.look`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Flight.WorldButton.kscLook`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L53)

(with the comment of the run above)

### constructor `ReDefinition.Flight.WorldButton.WorldButton(string,UnityAction,float)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L56)

`metres`: how large it stands in the world.

### method `ReDefinition.Flight.WorldButton.KspFont`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L103)

KSP's interface font; null before its skin manager stands.

### property `ReDefinition.Flight.WorldButton.Tooltip`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L116)

The tooltip's text, set only where it changes.

### method `ReDefinition.Flight.WorldButton.Look(string,string)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L124)

The space centre's button of that name (Buttons\_VAB, ...) with its states,
else `fallback`, a short name, on the round plate. What it took is logged
where that changes.

### method `ReDefinition.Flight.WorldButton.Place(Vector3,Camera,float,bool,Collider[])`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L178)

At the world point, brought `pull` metres towards the camera -- a
building's middle lies inside it -- and facing it; false, and hidden,
where it is behind the camera or would be too small to see. `standing`:
the point is under its lower edge, not its middle, so that it stands on
what is there rather than halfway in it. `solid`: colliders it must stand
before as a whole -- its middle and its four corners are looked at from
the camera, and it is brought nearer until none of them lies behind one;
its size on the screen stays. Hidden too while KSP's interface is (F2, or a
mod that hides it) -- it is interface, though it stands in the world --,
and where the player switched these buttons off.

### method `ReDefinition.Flight.WorldButton.InterfaceShows`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L218)

KSP's own flag for whether its interface shows (UIMasterController
.isUIShowing), which F2 and onHideUI/onShowUI set and TUFX reads the same
way; where there is no controller, it shows. And the player's setting for
these buttons (OwnSettings.WorldButtons).

### method `ReDefinition.Flight.WorldButton.FromInside`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L231)

The camera inside the vessel (CameraManager: IVA, or Internal for a
part's interior): the main camera still draws the world through the
windows there, following the inside camera (CameraManager.SetCameraIVA
keeps FlightCamera enabled; decompiled), so a button in the world would
show and take clicks. The flight's buttons stand only in flight view.

### method `ReDefinition.Flight.WorldButton.Before(Collider[],Vector3,Vector3,Transform,float)`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L242)

How far along from the eye towards the button its middle and corners are
clear of `solid`, as a share of the way, with a margin; 1 where nothing
stands before them.

### method `ReDefinition.Flight.WorldButton.Hide`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L265)

Hidden until it is placed again.

### field `ReDefinition.Flight.WorldButton.eyes`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L271)

The camera that measures the clicks, one for every button (Eyes).

### method `ReDefinition.Flight.WorldButton.Eyes(Camera)`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L277)

A camera where `scene` stands, looking as it looks, on the screen, drawing
nothing: for the canvas's rays. It takes the scene camera's projection
too: KSP sets an off-centre one in the editors (CameraOffCenter, every
LateUpdate), and rays with a centred one missed the button to the side.

### method `ReDefinition.Flight.WorldButton.Destroy`

[line 300](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L300)

The button goes with the add-on that made it.

### method `ReDefinition.Flight.WorldButton.Reach(Transform)`

[line 306](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L306)

How far what a transform draws reaches from its middle.

### field `ReDefinition.Flight.WorldButton.disc`

[line 316](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L316)

The round plate of the fallback look, made once.

### method `ReDefinition.Flight.WorldButton.Disc`

[line 319](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L319)

A white disc, its edge smoothed over a texel.

### method `ReDefinition.Flight.WorldButton.Middle(Transform)`

[line 340](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/WorldButton.cs#L340)

The middle of what a transform draws, in the world; its own place where it
draws nothing.

