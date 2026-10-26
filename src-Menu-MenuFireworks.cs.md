# src/Menu/MenuFireworks.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs)

## class `ReDefinition.Menu.MenuFireworks`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L31)

Fireworks on Kerbin's night side in the main menu (OwnSettings.MenuFireworks).

The main menu scene (level2, read with UnityPy) has two areas, of which
MainMenuEnvLogic.Awake activates one (decompiled): OrbitScene, Kerbin
large with the Mun, and MunScene, Kerbin small over the Mun's ground. In
each, "Kerbin" is a sphere mesh of radius 1000 (GeoSphere1000mSphereMapped)
under a scale, on layer 15, which only one directional light lights
(PlanetLight, "Directional light": culling mask 1 &lt;&lt; 15). Rotato turns the
sphere; the light stands still. The light shines along its forward, so the
sun lies against it. The menu's camera is MainMenuEnvLogic.landscapeCamera,
which draws layer 15.

A burst is a rocket rising from a point of the sphere, then a ball of sparks
that slow, fall towards the planet and fade. Points are taken where the sun
is below the horizon (normal against the sun below NightDot), the camera
sees the ground, and the menu's buttons on the left of the screen are not.
Sizes follow the sphere's radius, with a least angle on the screen so the
small Kerbin over the Mun shows them too. MenuFireworks.BurstArgument fires bursts for screenshots.

Anything that fails ends the fireworks with one line in KSP.log and leaves
the menu as KSP built it.

### constant `ReDefinition.Menu.MenuFireworks.BurstArgument`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L35)

The command-line switch that fires a burst every half second, for screenshots.

### constant `ReDefinition.Menu.MenuFireworks.ShotArgument`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L38)

With it as well: a screenshot into the session's capture folder (CaptureFolder.Run)
after some bursts, then quit.

### constant `ReDefinition.Menu.MenuFireworks.NightDot`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L41)

Below this, the sun stands under the ground's horizon.

### constant `ReDefinition.Menu.MenuFireworks.FacingDot`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L44)

Points closer to the planet's rim than this, in the cosine between the
ground and the view, lie too flat to see.

### constant `ReDefinition.Menu.MenuFireworks.ButtonsRight`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L46)

The menu's buttons stand left of this, in the screen's width.

### constant `ReDefinition.Menu.MenuFireworks.ScreenMargin`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L47)

(with the comment of the run above)

### constant `ReDefinition.Menu.MenuFireworks.SizeOfRadius`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L51)

A burst's size in the sphere's radius, and at least this angle on the
screen, in radians.

### constant `ReDefinition.Menu.MenuFireworks.LeastAngle`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L52)

(with the comment of the run above)

### constant `ReDefinition.Menu.MenuFireworks.PoolSize`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L56)

The pool's size, the most particles a burst's system holds, a rocket's rise in seconds, its trail's particles
per second, and the burst interval with the test switch.

### constant `ReDefinition.Menu.MenuFireworks.MaxParticles`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L57)

(with the comment of the run above)

### constant `ReDefinition.Menu.MenuFireworks.RiseSeconds`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L58)

(with the comment of the run above)

### constant `ReDefinition.Menu.MenuFireworks.TrailPerSecond`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L59)

(with the comment of the run above)

### constant `ReDefinition.Menu.MenuFireworks.TestInterval`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.Colours`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L63)

The bursts' colours; a burst takes one, sometimes a second for half its sparks.

### field `ReDefinition.Menu.MenuFireworks.Burst.System`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L77)

Its system, whether it is in use, whether it has exploded and its age.
Its ground point and the planet's up there, its size and its two colours.
The last field holds the trail's particles not yet emitted.

### field `ReDefinition.Menu.MenuFireworks.Burst.Busy`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.Burst.Exploded`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L79)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.Burst.Age`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L80)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.Burst.Ground`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.Burst.Up`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L82)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.Burst.Size`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L83)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.Burst.Colour`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L84)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.Burst.Second`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L85)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.Burst.Trail`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L86)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.pool`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L93)

The pool, then the active area's Kerbin, the light that stands for the sun, the menu's camera and Kerbin's radius.
Then whether the test switch is on, and when the next burst and the extra ones of a salvo go.
Then the shared material and spark texture, whether the first burst was logged,
and whether the fireworks have stopped on a failure.

### field `ReDefinition.Menu.MenuFireworks.kerbin`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L94)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.sun`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L95)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.view`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L96)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.radius`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L97)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.test`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L98)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.nextBurst`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L99)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.salvo`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L100)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.material`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L101)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.dot`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L102)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.firstLogged`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuFireworks.failed`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L104)

(with the comment of the run above)

### method `ReDefinition.Menu.MenuFireworks.Start`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L108)

A frame after the menu starts: the scene found, the pool built and the scene logged; with the test switches a
screenshot after six seconds, then quit.

### method `ReDefinition.Menu.MenuFireworks.Update`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L136)

Advances every burst in flight, and launches the next and a salvo's extras when they are due while switched on.

### method `ReDefinition.Menu.MenuFireworks.OnDestroy`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L173)

Frees the material, the texture and the pool's objects.

### method `ReDefinition.Menu.MenuFireworks.Enabled`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L182)

Whether the player's Fireworks setting is on.

### method `ReDefinition.Menu.MenuFireworks.Fail(string,Exception)`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L189)

Stops the fireworks for good, with one line in the log.

### method `ReDefinition.Menu.MenuFireworks.FindScene`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L196)

The active area's Kerbin, the light that lights it, and the menu's camera.

### method `ReDefinition.Menu.MenuFireworks.Rank(Light)`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L238)

How well a light's name says it is the menu's sun: PlanetLight or "Directional light" 2, a back light 0, any
other 1.

### method `ReDefinition.Menu.MenuFireworks.BuildPool`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L246)

The shared material and spark texture, and PoolSize particle systems on Kerbin's layer, each its sparks fading,
shrinking, slowing and falling.

### method `ReDefinition.Menu.MenuFireworks.FindShader(string[])`

[line 310](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L310)

The first of the shaders that is there; null for none.

### method `ReDefinition.Menu.MenuFireworks.SoftDot(int)`

[line 321](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L321)

A round spot, bright in the middle and falling off to nothing at the edge.

### method `ReDefinition.Menu.MenuFireworks.PickPoint(Vector3,Vector3)`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L345)

A point of the night side the camera sees, with the planet's up there.

### method `ReDefinition.Menu.MenuFireworks.Launch`

[line 368](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L368)

Starts a free burst at a point of the night side, sized for the planet and the camera's distance; nothing where
no burst is free or no point is found.

### method `ReDefinition.Menu.MenuFireworks.Advance(Burst,float)`

[line 412](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L412)

The rocket rising with its trail until it explodes; the burst is free again once its sparks are gone.

### method `ReDefinition.Menu.MenuFireworks.Explode(Burst)`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L441)

A flash and 70 to 110 sparks in every direction from the top of the rise.

### method `ReDefinition.Menu.MenuFireworks.Describe`

[line 475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L475)

The self-check: where the scene put Kerbin, the sun and the camera, and
how much of the night side the camera sees, from points taken as a burst
takes them.

## class `ReDefinition.Menu.MenuFireworks.Burst`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/MenuFireworks.cs#L72)

One burst's particle system from the pool and where it stands in its life.
Each burst has a system of its own, so its sparks fall towards its own ground.

