# src/Modules/OwnSettings.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs)

## class `ReDefinition.Modules.OwnSettings`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L21)

What the player chose, kept across sessions.

Not kept here: the state taken from other mods for the upscaler
(HostStack). It is captured fresh each time it is taken, so a restore
returns to what the player chose in TUFX or Scatterer in the meantime.

### field `ReDefinition.Modules.OwnSettings.Enabled`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L26)

The upscaler: whether it runs, its quality mode and sharpening. Then what it sets around it: auto exposure, the
mipmap and LOD bias, MSAA off, anisotropic filtering, the jitter, skinned motion vectors, TUFX after the upscale,
the transparency and reactive masks. Then whether frame generation is on.

### field `ReDefinition.Modules.OwnSettings.Quality`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.Sharpness`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.AutoExposure`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.MipmapBias`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L30)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.CompensateLodBias`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L31)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.DisableMsaa`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.ForceAnisotropic`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.Jitter`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.SkinnedMotionVectors`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.TufxAfterUpscaling`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.TransparencyMask`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.ReactiveMask`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.FrameGeneration`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.FrameGenerationTechnique`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L42)

The technique frame generation is made for when it is on (FrameGenerationTechniqueSetting): the
proxy's ini holds it, read when the swapchain is made.

### field `ReDefinition.Modules.OwnSettings.FrameGenerationMultiplier`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L46)

How many frames frame generation shows per rendered frame, 2x to 6x, or Dynamic where
DLSS-G chooses (FrameGenerationChoice). Held while frame generation is off; never more
than the technique that runs allows.

### field `ReDefinition.Modules.OwnSettings.Raytracing`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L48)

How much of the lighting is raytraced, and how often its light bounces.

### field `ReDefinition.Modules.OwnSettings.RaytracingBounces`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.RayReconstruction`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L53)

DLSS Ray Reconstruction denoises and upscales the raytraced frame where it runs;
off, the raytracing's own denoiser and DLSS Super Resolution do
(Upscaler/UpscalerRig.Reconstruction).

### field `ReDefinition.Modules.OwnSettings.RayReconstructionFrom`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L58)

The least raytracing mode it runs in: below it the raytracing's own denoiser and DLSS
Super Resolution take the frame. Ray Reconstruction takes about 9 ms of GPU time on an
RTX A4500 in every mode, against the own denoiser's 0.7 ms (Shadows), 2.7 (Light) and
3.7 (Full) plus Super Resolution's 1.5. Shadows: every mode, as before.

### field `ReDefinition.Modules.OwnSettings.BackendAuto`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L62)

The technique, the mode and Ray Reconstruction follow the graphics card and the
screen (AutoSettings): Backend, Quality, RayReconstruction and RayReconstructionFrom
hold what Auto resolved to, and are the player's own value once the flag is off.

### field `ReDefinition.Modules.OwnSettings.QualityAuto`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.RayReconstructionAuto`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.RenderTargetHeight`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L67)

The render height, at the display's height of 1440, the mode Auto aims for; a profile
sets it (Upscaler/AutoSettings.Mode).

### field `ReDefinition.Modules.OwnSettings.LowLatency`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L69)

Auto: the latency brake and the card's own technique; Off: neither (LowLatencySetting).

### field `ReDefinition.Modules.OwnSettings.RaytracingMoonlight`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L72)

How bright the moons' and planets' light is, in percent of the raytracing's
artistic scale (Raytracing/Ksp/RtReflectors).

### field `ReDefinition.Modules.OwnSettings.MoonGlow`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L74)

The moons' discs made to stand out in the night sky (Raytracing/Ksp/MoonGlow).

### field `ReDefinition.Modules.OwnSettings.RaytracingMoonReflection`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L77)

How strongly water mirrors the moons, in percent of their discs as the eye sees
them at night (NightAdaptation).

### field `ReDefinition.Modules.OwnSettings.SunReflection`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L80)

How strongly water mirrors the sun, in percent of SunReflectionAt100 times the
sun's own brightness and Scatterer's configured glint (RtKsp, SeaHighlights).

### constant `ReDefinition.Modules.OwnSettings.SunReflectionAt100`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L83)

What 100 % of SunReflection stands for: three times the sun's own brightness and
Scatterer's glint, the player's choice as the standard (2026-10-13, then 300 %).

### field `ReDefinition.Modules.OwnSettings.RaytracingNightAmbient`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L86)

How much of KSP's night light stays under raytracing, in percent: the least
light a point gets where neither the sun nor a moon reaches it.

### field `ReDefinition.Modules.OwnSettings.RaytracingLightColour`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L89)

The colour of the raytraced light from the sky and the surroundings
(Raytracing/Ksp/RtKsp, RaytracingLightColour).

### field `ReDefinition.Modules.OwnSettings.DashboardNetwork`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L93)

Whether phones and tablets on the network may open the dashboard (Dashboard/DashboardServer),
and the key such a device needs, random where the file has none (the phone's address carries it).

### field `ReDefinition.Modules.OwnSettings.DashboardKey`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L94)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.PauseWhileOpen`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L97)

Whether the settings window holds the flight while it is open.

### field `ReDefinition.Modules.OwnSettings.DebugMode`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L101)

The diagnostic measurements -- audits, read-backs and per-frame checks of the
upscaler's inputs, with their log lines -- run only with this on (the diagnostics window, Capture & log).

### field `ReDefinition.Modules.OwnSettings.ReplaceKspSettings`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L105)

Whether KSP's own Settings buttons open ReDefinition's window instead
of KSP's screens (PauseMenuEntry, MainMenuEntry).

### field `ReDefinition.Modules.OwnSettings.Backend`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L106)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.DlssModel`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L107)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.UpscalerKey`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L113)

The hotkeys, as KeyCombination writes them. Unbound until the player
sets one in the Keys tab. KSP's own bindings fire on their key whatever
modifiers are held, and KSP binds nearly every letter, digit and
function key. A default would set off one of KSP's as well.

### field `ReDefinition.Modules.OwnSettings.DiagnosticsKey`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L114)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.CameraListKey`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L115)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.SettingsWindowKey`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L116)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.NavballOffset`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L121)

How far the navball stands from the bottom centre, in the flight UI's
units: negative to the left (NavballDrag); and the screen, width by
height, it was put there on. On another screen it stands in the centre.

### field `ReDefinition.Modules.OwnSettings.NavballScreen`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L122)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.DiagnosticsPins`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L125)

The options pinned to the strip at the diagnostics window's foot, their ids
separated by commas (DebugPins).

### field `ReDefinition.Modules.OwnSettings.DiagnosticsPage`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L127)

The diagnostics window's last page and where it stands.

### field `ReDefinition.Modules.OwnSettings.DiagnosticsX`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L128)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.DiagnosticsY`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L129)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.ScaleModWindows`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L131)

Other mods' IMGUI windows at KSP's UI scale (Scaling/ModWindowScale).

### field `ReDefinition.Modules.OwnSettings.TimeWarpToolbarButton`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L134)

Better Time Warp Continued's own toolbar button: hidden while off, since
its button stands in the time panel (Hud/TimeWarpButton).

### field `ReDefinition.Modules.OwnSettings.FlightStartsInManeuverMode`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L136)

The flight scene starts in KSP's maneuver mode (Hud/FlightStartMode).

### field `ReDefinition.Modules.OwnSettings.AutoAltimeter`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L138)

The altimeter switches between sea level and the ground itself (Hud/AutoAltimeter).

### field `ReDefinition.Modules.OwnSettings.FlightPanelAuto`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L140)

The flight panel switches to the profile of the situation (Hud/Panel/FlightPanel).

### field `ReDefinition.Modules.OwnSettings.WorldButtons`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L143)

The buttons standing over the space centre's buildings in flight and over
the launch site in the editors (Hud/WorldButton).

### field `ReDefinition.Modules.OwnSettings.MenuFireworks`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L145)

Fireworks on Kerbin's night side in the main menu (Menu/MenuFireworks).

### field `ReDefinition.Modules.OwnSettings.MenuKscZoom`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L147)

From the main menu to the space centre as one camera flight (Menu/KscArrival).

### field `ReDefinition.Modules.OwnSettings.KscGrass`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L149)

Parallax's grass on the space centre's lawns (Scenery/KscGrass).

### field `ReDefinition.Modules.OwnSettings.KscLawnTerrain`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L151)

The space centre's lawns drawn as Parallax's terrain beside them (Scenery/KscGround).

### field `ReDefinition.Modules.OwnSettings.FireflyIdle`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L153)

Firefly's re-entry effects not drawn while they show nothing (Scenery/FireflyIdle).

### field `ReDefinition.Modules.OwnSettings.OneAntialiasing`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L156)

The mods' antialiasing not twice on one camera with the upscaler and frame
generation off (Upscaler/HostStack.Duplicates).

### field `ReDefinition.Modules.OwnSettings.RoundGauge`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L158)

The round gauge in place of the vertical speed's (Hud/RoundGauge).

### field `ReDefinition.Modules.OwnSettings.NavballSpeeds`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L160)

The vertical and horizontal speed at the navball (Hud/NavballSpeeds).

### field `ReDefinition.Modules.OwnSettings.NavballDockingMarker`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L162)

The navball's marker for a docking port as the target (Hud/NavballDockingMarker).

### field `ReDefinition.Modules.OwnSettings.NavballDrag`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L164)

The navball moved by dragging (Hud/NavballDrag).

### field `ReDefinition.Modules.OwnSettings.FlightPanel`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L166)

The flight panel's profiles in the maneuver mode (Hud/Panel/FlightPanel).

### field `ReDefinition.Modules.OwnSettings.StageDetailColumns`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L168)

The stage details in two columns (Hud/StageInfoColumns).

### field `ReDefinition.Modules.OwnSettings.StageTwrRange`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L170)

The stage details' TWR at the stage's start and end (Hud/StageInfoColumns).

### field `ReDefinition.Modules.OwnSettings.DeltaVTools`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L172)

KSP's delta-v tools as part of the staging stack (Hud/DeltaVTools).

### field `ReDefinition.Modules.OwnSettings.HudTooltips`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L174)

Tooltips on the HUD's buttons (Hud/HudTooltips).

### field `ReDefinition.Modules.OwnSettings.StagingResetAsks`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L176)

The editors' staging reset asks first (Hud/HudTooltips).

### field `ReDefinition.Modules.OwnSettings.CrewSlotButtons`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L178)

The crew slot buttons in the staging stack's look (Hud/CrewSlotButtons).

### field `ReDefinition.Modules.OwnSettings.TimeWarpPanelButton`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L180)

Better Time Warp's button in the time panel (Hud/TimeWarpBar).

### constant `ReDefinition.Modules.OwnSettings.RootName`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L183)

The settings file's node, which holds every key.

### property `ReDefinition.Modules.OwnSettings.Path`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L186)

The settings file, GameData/ReDefinition/PluginData/settings.cfg.

### field `ReDefinition.Modules.OwnSettings.Field.Key`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L197)

The key in the file, and whether the add-on reads it live from its settings object.

### field `ReDefinition.Modules.OwnSettings.Field.Live`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L198)

(with the comment of the run above)

### method `ReDefinition.Modules.OwnSettings.Field.Text(OwnSettings)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L200)

The value as the file writes it.

### method `ReDefinition.Modules.OwnSettings.Field.Read(OwnSettings,string)`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L202)

From the file's text; a text that is no such value leaves the default.

### method `ReDefinition.Modules.OwnSettings.Field.Copy(OwnSettings,OwnSettings)`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L204)

Copies the value from one settings object to another.

### method `ReDefinition.Modules.OwnSettings.Field.Same(OwnSettings,OwnSettings)`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L206)

Whether two settings objects hold the same value (ChangeLive).

### field `ReDefinition.Modules.OwnSettings.Field.Get`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L216)

The getter and setter on a settings object, the text the file writes, and the parse that reads it back.

### field `ReDefinition.Modules.OwnSettings.Field.Set`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L217)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.Field.Format`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L218)

(with the comment of the run above)

### field `ReDefinition.Modules.OwnSettings.Field.Parse`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L219)

(with the comment of the run above)

### method `ReDefinition.Modules.OwnSettings.Field.Text(OwnSettings#2)`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L222)

The value of this object formatted as the file writes it.

### method `ReDefinition.Modules.OwnSettings.Field.Read(OwnSettings,string#2)`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L225)

Sets the parsed value; a text the parse refuses leaves the value as it is.

### method `ReDefinition.Modules.OwnSettings.Field.Copy(OwnSettings,OwnSettings#2)`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L232)

Sets the value of `to` to that of `from`.

### method `ReDefinition.Modules.OwnSettings.Field.Same(OwnSettings,OwnSettings#2)`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L235)

Whether the two objects hold the same value, by the type's default equality.

### method `ReDefinition.Modules.OwnSettings.Bool(string,Func<OwnSettings,bool>,Action<OwnSettings,bool>,bool)`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L242)

A True/False setting.

### method `ReDefinition.Modules.OwnSettings.Float(string,string,Func<OwnSettings,float>,Action<OwnSettings,float>,bool)`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L248)

A number, written in the given format in the invariant culture; NaN and the infinities never read back.

### method `ReDefinition.Modules.OwnSettings.ParseFloat(string,float)`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L261)

A finite number: NaN and the infinities parse, but no setting is one, and a
window position of NaN is a window nobody sees.

### method `ReDefinition.Modules.OwnSettings.ParseEnum(string,T)`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L268)

A name or number of a value the enum has: Enum.Parse takes any number, 99 included.

### method `ReDefinition.Modules.OwnSettings.Enum(string,Func<OwnSettings,T>,Action<OwnSettings,T>,bool)`

[line 284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L284)

An enum by its value's name; a number or a name the enum lacks never reads back.

### method `ReDefinition.Modules.OwnSettings.Binding(string,Func<OwnSettings,string>,Action<OwnSettings,string>)`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L295)

A key combination the file holds; what is no binding leaves the default.

### field `ReDefinition.Modules.OwnSettings.Fields`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L309)

Every setting with its key in the file, in the order the file writes them.

### method `ReDefinition.Modules.OwnSettings.Load`

[line 443](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L443)

The settings from the file; defaults where the file or its node is missing, and per key where one is.

### method `ReDefinition.Modules.OwnSettings.Save`

[line 458](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L458)

Writes every setting to the file, making the folder where it is missing.

### method `ReDefinition.Modules.OwnSettings.Snapshot`

[line 476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L476)

Change detection without a dirty flag at every call site: Update
compares this string a couple of times a second and writes only when it
differs.

### method `ReDefinition.Modules.OwnSettings.CopyLive(OwnSettings)`

[line 486](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L486)

The settings the add-on reads live from its settings object -- the hotkeys,
the flight interface's, the raytraced moonlight and reflections -- from another.

### method `ReDefinition.Modules.OwnSettings.ChangeLive(OwnSettings,OwnSettings)`

[line 495](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L495)

Of those, only what a view changed between `before` and `after`: KSP's settings
dialog holds a copy from when it opened, and its Apply must not bring back a value
another view set meanwhile.

### method `ReDefinition.Modules.OwnSettings.SetValue(string,string)`

[line 503](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L503)

A setting by its key in the file, from its text there; false for a key there
is none of, or a text that is no such value (the probe's ini shots, mod.&lt;key&gt;).

### method `ReDefinition.Modules.OwnSettings.ValueOf(string)`

[line 526](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L526)

A setting's text as the file holds it, by its key; null for a key there is none of.

### method `ReDefinition.Modules.OwnSettings.Clone`

[line 537](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L537)

For KSP's settings dialog, which edits a copy and commits it only on
Apply or Accept -- Cancel has to leave the live values untouched.

## class `ReDefinition.Modules.OwnSettings.Field`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L194)

Every setting once: its key in the file, how it is read from and written to a
settings object, and its text. It says whether the add-on reads the value live from its settings
object (CopyLive, ChangeLive) rather than keeping it in a field of its own.

## delegate `ReDefinition.Modules.OwnSettings.Parser`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L210)

A TryParse of a text into T, as bool.TryParse has it.

## class `ReDefinition.Modules.OwnSettings.Field1`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Modules/OwnSettings.cs#L213)

A field of one type: how it is read from and written to a settings object, written as text, and parsed.

