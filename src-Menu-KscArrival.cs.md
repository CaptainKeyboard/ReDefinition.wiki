# src/Menu/KscArrival.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs)

### class `ReDefinition.Menu.KscArrival`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L20)

The way from the main menu to the space centre as one flight: the menu's camera
closes in on Kerbin over the space centre's place; while KSP loads -- the game
stands still for seconds there and draws nothing (measured 2026-10-05: 2.5 s and
1.6 s) -- the last picture of it stays on the screen in place of KSP's black
loading screen; in the space centre the camera starts over the same place at the
same height, the picture fades and the camera comes down to KSP's own view. On the
way in the menu's sun turns to stand over the space centre as the save's does, so
that a save at night is flown into the night side (MenuSun).
A click or a key ends the descent there. OwnSettings.MenuKscZoom switches it.

### constant `ReDefinition.Menu.KscArrival.Latitude`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L23)

The space centre's place on Kerbin (KSP's launch pad).

### constant `ReDefinition.Menu.KscArrival.Longitude`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L24)

(with the comment of the run above)

### constant `ReDefinition.Menu.KscArrival.Height`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L27)

How high over the place the menu's camera ends and the space centre's starts,
in Kerbin's radii.

### field `ReDefinition.Menu.KscArrival.installed`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L30)

Whether the LoadScene prefix is installed, and whether the space centre's load is the one the way in starts.

### field `ReDefinition.Menu.KscArrival.passing`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Menu.KscArrival.Overlay`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L33)

The picture left from the menu, waiting for the space centre.

### field `ReDefinition.Menu.KscArrival.Test`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L36)

-redefinitionKscArrivalTest: from the menu into the probe's save by itself, with
screenshots on the way into ReDefinitionCaptures, then quit.

### field `ReDefinition.Menu.KscArrival.testFolder`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L37)

(with the comment of the run above)

### method `ReDefinition.Menu.KscArrival.TestShot(string)`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L40)

In the test, a screenshot of that name into this run's capture folder, made at the first.

### method `ReDefinition.Menu.KscArrival.Enabled`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L53)

Whether the player's setting (Zoom to the space centre) asks for the way in.

### method `ReDefinition.Menu.KscArrival.Install`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L60)

Installs the prefix on HighLogic.LoadScene once.

### method `ReDefinition.Menu.KscArrival.LoadScenePrefix(GameScenes)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L73)

The menu's load of the space centre waits for the camera's way in.

### method `ReDefinition.Menu.KscArrival.LoadSpaceCentre`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L82)

Loads the space centre past the prefix, at the end of the way in.

### method `ReDefinition.Menu.KscArrival.LocalFrame(CelestialBody,Vector3,Vector3)`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L97)

The direction from Kerbin's centre to the space centre in the body's own frame,
and its north there.

### method `ReDefinition.Menu.KscArrival.HourAngle(Vector3,Vector3,Vector3)`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L113)

The sun's hour angle over the space centre, in degrees: 0 at noon, -90 at sunrise,
+90 at sunset, from the sun's direction there in the local up and north.

### method `ReDefinition.Menu.KscArrival.SunAt(float,Vector3,Vector3)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L120)

The direction of the sun at that hour angle, in the local up and north.

### method `ReDefinition.Menu.KscArrival.HourAngleNow(CelestialBody,float)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L127)

The sun's hour angle over the space centre now, as the bodies stand.

### method `ReDefinition.Menu.KscArrival.SaveHourAngle`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L143)

The sun's hour angle over the space centre at the save's time: now's, turned on by
the solar day's share of the time between (the body's turn less its way round the
sun). Null where there is no save or no sun. Checked in the space centre against
the sun there (the descent's log line).

### field `ReDefinition.Menu.KscArrival.PlannedHourAngle`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L159)

The hour angle the menu showed, for the space centre's check.

### field `ReDefinition.Menu.KscArrival.MenuFieldOfView`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L163)

The menu camera's vertical field of view at the end of the way in: the space
centre's camera starts with it, so that the planet stands as large on the screen.

### method `ReDefinition.Menu.KscArrival.ScreenShare(float,float,float)`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L167)

How much of the screen's height the planet's disc fills, seen from `distance`
off its centre: its angular radius against half the field of view.

### field `ReDefinition.Menu.KscArrival.nextFrameShot`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L175)

In the test, the way down frame by frame: a picture each tenth of a second and
the planet's share of the screen, to see the whole movement.

### field `ReDefinition.Menu.KscArrival.NoShots`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L176)

(with the comment of the run above)

### field `ReDefinition.Menu.KscArrival.frames`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L179)

Each part's frame times, into the log at its end: how smooth the way was.

### field `ReDefinition.Menu.KscArrival.frameSum, frameMost`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L180)

(with the comment of the run above)

### method `ReDefinition.Menu.KscArrival.FrameTime`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L183)

Notes a frame's time for the part under way, and logs a frame over 100 ms.

### method `ReDefinition.Menu.KscArrival.FrameTimes(string)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L194)

Logs the part's frame count, mean and longest frame time, and starts the counts over.

### method `ReDefinition.Menu.KscArrival.TestFrame(string,float,float)`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L205)

In the test, a screenshot and the planet's screen share every tenth of a second of a part.

### method `ReDefinition.Menu.KscArrival.TestFramesFrom(float)`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L217)

The next test frame due at that time in a part.

### method `ReDefinition.Menu.KscArrival.Home`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L223)

The home world: from FlightGlobals, or in the main menu from the planetary system KSP builds.

### method `ReDefinition.Menu.KscArrival.Ease(float)`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L235)

Smoothstep: 0 to 1 with no speed at either end.

### field `ReDefinition.Menu.KscArrival.resets`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L250)

The temporal antialiasing of the other mods started afresh, each frame of the way
down and once at its end: to them the camera's flight is a cut in every frame.
Scatterer's TAA, left with it, turned the picture to NaN for good, shown black by
TUFX's post-processing -- in the space centre after the way down, with ReDefinition's
upscaler off (which takes that TAA off while it runs), and not after KSP's own load
(KscArrivalCheck, 2026-10-23); it keeps its history when switched off and on, and
makes it anew only on a reset (TemporalAntiAliasing.ResetHistory, CheckHistory;
Scatterer 0.908, decompiled). TUFX's PostProcessing takes the same
(PostProcessLayer.ResetHistory).

### field `ReDefinition.Menu.KscArrival.resetWarned`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L252)

(with the comment of the run above)

### method `ReDefinition.Menu.KscArrival.ResetTemporalHistories`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L255)

Calls ResetHistory on every camera's Scatterer TAA and TUFX PostProcessLayer, the methods looked up once per type.

### class `ReDefinition.Menu.KscArrivalMenu`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L290)

The menu's half: the camera's way in, the picture, then KSP's load.

### field `ReDefinition.Menu.KscArrivalMenu.Instance`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L294)

The one in the current main menu, for the LoadScene prefix; null outside it.

### constant `ReDefinition.Menu.KscArrivalMenu.Seconds`

[line 296](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L296)

How long the way in takes, in seconds.

### field `ReDefinition.Menu.KscArrivalMenu.running`

[line 298](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L298)

Whether the way in runs.

### method `ReDefinition.Menu.KscArrivalMenu.Awake`

[line 301](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L301)

Installs the prefix as the main menu opens.

### method `ReDefinition.Menu.KscArrivalMenu.OnDestroy`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L308)

Gone with the main menu.

### method `ReDefinition.Menu.KscArrivalMenu.Start`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L314)

In the test, loads the probe's save into the space centre a few seconds after the menu opens.

### method `ReDefinition.Menu.KscArrivalMenu.Begin`

[line 327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L327)

True where the way in starts; KSP's load comes at its end.

### method `ReDefinition.Menu.KscArrivalMenu.WayIn(Camera,Transform,float,Vector3,Vector3)`

[line 371](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L371)

The camera from where it stands to over the space centre's place, the sun turned on the way, KSP's interface
hidden; then the last picture kept over the screen and the space centre loaded.

### class `ReDefinition.Menu.MenuSun`

[line 446](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L446)

The menu's sun turned to an hour angle over the space centre. Every directional
light of the menu turns with it. Parallax's main menu sets the direction of
PlanetLight, FillLight and RenderSettings.sun in each Update (ScaledMainMenu.Update),
so the lights are turned each frame after that, from where they stand then; a light
nobody set again since the last turn turns from where it stood before it, so that
it does not turn on and on.

### field `ReDefinition.Menu.MenuSun.lights`

[line 449](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L449)

Every directional light of the menu, each one's rotation before the turns, and the one each turn wrote.

### field `ReDefinition.Menu.MenuSun.before`

[line 450](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L450)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuSun.written`

[line 451](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L451)

(with the comment of the run above)

### field `ReDefinition.Menu.MenuSun.Sun`

[line 453](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L453)

The light that stands for the sun, by MenuFireworks' rank.

### constructor `ReDefinition.Menu.MenuSun.MenuSun`

[line 456](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L456)

Gathers the active directional lights and picks the sun among them.

### method `ReDefinition.Menu.MenuSun.Turn(Vector3,float)`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L474)

The lights turned so that the sun shines from `towards`, `share` of the way from
where it stands now.

### class `ReDefinition.Menu.KscArrivalOverlay`

[line 496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L496)

The picture over everything until the space centre's camera takes over.

### field `ReDefinition.Menu.KscArrivalOverlay.image`

[line 499](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L499)

The image that shows the picture, and the picture, freed with the overlay.

### field `ReDefinition.Menu.KscArrivalOverlay.picture`

[line 500](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L500)

(with the comment of the run above)

### method `ReDefinition.Menu.KscArrivalOverlay.Show(Texture2D)`

[line 503](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L503)

The picture over every canvas, kept across the scene change.

### method `ReDefinition.Menu.KscArrivalOverlay.Fade(float)`

[line 525](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L525)

Sets the picture's opacity.

### method `ReDefinition.Menu.KscArrivalOverlay.Close`

[line 531](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L531)

Removes the overlay with its picture.

### method `ReDefinition.Menu.KscArrivalOverlay.OnDestroy`

[line 537](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L537)

Frees the picture, and forgets the overlay.

### class `ReDefinition.Menu.KscArrivalDescent`

[line 545](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L545)

The space centre's half: from over the place down to KSP's own view.

### constant `ReDefinition.Menu.KscArrivalDescent.Seconds`

[line 549](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L549)

How long the descent and the picture's fade take, in seconds.

### constant `ReDefinition.Menu.KscArrivalDescent.FadeSeconds`

[line 550](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L550)

(with the comment of the run above)

### constant `ReDefinition.Menu.KscArrivalDescent.HoldSeconds`

[line 554](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L554)

The picture held whole this long first, the camera still: the space centre's
first frames are not yet its picture (measured 2026-10-05 under the picture:
rings at 0.05 s, black at 0.4 s, the planet from 0.7 s).

### field `ReDefinition.Menu.KscArrivalDescent.interfaceHidden`

[line 556](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L556)

Whether the descent hid KSP's interface, which has to come back.

### method `ReDefinition.Menu.KscArrivalDescent.OnDestroy`

[line 559](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L559)

Left early: the interface and the picture are put back in order.

### method `ReDefinition.Menu.KscArrivalDescent.Start`

[line 569](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L569)

The descent: KSP's camera held over the place under the picture, then brought down to KSP's own view as the
picture fades; a click or a key ends it. In the test, the check and quit afterwards.

### class `ReDefinition.Menu.KscArrivalCheck`

[line 700](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L700)

In the test, at the end in the space centre: where each camera draws and how bright
that is, the rig's state, and the view with the upscaler switched the other way and
back, each into the log and a screenshot.

### field `ReDefinition.Menu.KscArrivalCheck.Stages`

[line 703](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L703)

The stages of a camera's frame each sampled: where in it the picture goes.

### method `ReDefinition.Menu.KscArrivalCheck.SampleStages(string)`

[line 712](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L712)

Copies each stage of the three main cameras into a 4x4 float texture for five frames, then logs their means.

### method `ReDefinition.Menu.KscArrivalCheck.Run`

[line 745](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L745)

The test's check: the cameras and the stages as arrived, then with the upscaler switched the other way and back.

### method `ReDefinition.Menu.KscArrivalCheck.Report(string)`

[line 769](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L769)

Logs the rig's state and where each camera draws, with the mean of its target.

### method `ReDefinition.Menu.KscArrivalCheck.Mean(RenderTexture)`

[line 787](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Menu/KscArrival.cs#L787)

The texture's mean red and green, rendered down to 4 by 4 in float and read back,
and how many of the 16 texels are not finite (NaN or infinite).

