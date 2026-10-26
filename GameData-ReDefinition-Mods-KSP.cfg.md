# GameData/ReDefinition/Mods/KSP.cfg

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg)

## config `GameData/ReDefinition/Mods/KSP.cfg`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1)

KSP's own settings (KSP 1.12.5, decompiled): every control of its settings screen,
as its SettingsScreenSetup in sharedassets3.assets lists them, with KSP's defaults
from GameSettings.SetDefaultValues, except four ReDefinition recommends, each
noted where it stands. The graphics settings are bundled: the profiles
and the reset set them. The rest -- audio, gameplay, system, input -- is never
bundled (`bundled = False`) and is set directly, as KSP's own screen sets it. With
the bundling off, the graphics rows are set directly as well (`direct`). What follows
a change, the terrain detail preset, the screen resolution, the temperature gauges'
bits and what another mod holds for itself are its behaviour's.

The format: docs/modders/registering-a-mod.md in ReDefinition's repository.

### node `MOD_SETTINGS[ksp]`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L13)

(documented at its other declaration)

### node `MOD_SETTINGS[ksp]/SETTING[QUALITY_PRESET]`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L25)

KSP keeps Unity's own level names (Fastest ... Fantastic, read from its
build's quality settings).

### node `MOD_SETTINGS[ksp]/SETTING[TEXTURE_QUALITY]`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L40)

Lowest on the left: KSP counts its mipmap limit the other way.

### node `MOD_SETTINGS[ksp]/SETTING[LIGHT_QUALITY]`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L57)

Deferred sets Unity's count to at least 64 at every scene load
(Deferred.OnSceneLoaded, from its source); a change here keeps that floor
(KspBehaviour.PixelLightCount).

### node `MOD_SETTINGS[ksp]/SETTING[SYNC_VBL]`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L73)

Next to frame generation, whose tooltip asks for them.

### node `MOD_SETTINGS[ksp]/SETTING[FRAMERATE_LIMIT]`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L91)

KSP's own choices (its settings screen's SettingsIntButtonsArray in
sharedassets3.assets: -1, which is no limit, and 60 ... 180 FPS, 160 among them,
which it labels "180 FPS"). The in-flight VideoSettings leaves 160 out.
KSP's own reset sets 120 (GameSettings).

### node `MOD_SETTINGS[ksp]/SETTING[SHADOWS_QUALITY]`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L105)

Shadow cascades: More cascades keep shadows sharp near the camera, at some cost.

### node `MOD_SETTINGS[ksp]/SETTING[CELESTIAL_BODIES_CAST_SHADOWS]`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L118)

Planets cast shadows: Terrain and planets cast shadows. KSP's own scatter takes it at once, the terrain from the next scene on, and the planets seen from afar at the next start of KSP.

### node `MOD_SETTINGS[ksp]/SETTING[terrainDetail]`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L129)

Terrain detail: How finely KSP subdivides a planet's surface. Parallax's author recommends High. A change can move the ground slightly under landed vessels.

### node `MOD_SETTINGS[ksp]/SETTING[TERRAIN_SHADER_QUALITY]`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L140)

No default: KSP's own reset leaves it as it is, and no code of KSP assigns one.

### node `MOD_SETTINGS[ksp]/SETTING[PLANET_SCATTER]`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L152)

Terrain scatter: KSP's own rocks and trees on the ground. Parallax brings its own.

### node `MOD_SETTINGS[ksp]/SETTING[PLANET_SCATTER_FACTOR]`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L164)

Terrain scatter density: How many of KSP's own rocks and trees are placed.

### node `MOD_SETTINGS[ksp]/SETTING[AERO_FX_QUALITY]`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L181)

Firefly sets it to its lowest itself (its AssetLoader).

### node `MOD_SETTINGS[ksp]/SETTING[SURFACE_FX]`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L196)

Surface FX: Dust and spray kicked up by engines close to the ground.

### node `MOD_SETTINGS[ksp]/SETTING[REFLECTION_PROBE_REFRESH_MODE]`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L208)

Reflection refresh: How often KSP renders the scene into its reflection probe.

### node `MOD_SETTINGS[ksp]/SETTING[REFLECTION_PROBE_TEXTURE_RESOLUTION]`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L222)

Reflection resolution: The size of KSP's reflection probe.

### node `MOD_SETTINGS[ksp]/SETTING[screenResolution]`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L239)

The rest of KSP's video and rendering settings. MSAA is held off at run time
while the upscaler runs (QualityOverrides), which does the antialiasing.

### node `MOD_SETTINGS[ksp]/SETTING[FULLSCREEN]`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L250)

Full screen: KSP fills the monitor instead of running in a window.

### node `MOD_SETTINGS[ksp]/SETTING[ANTI_ALIASING]`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L262)

Anti-aliasing: KSP's own multisample antialiasing. While the upscaler runs it holds MSAA off and does the antialiasing itself.

### node `MOD_SETTINGS[ksp]/SETTING[AMBIENTLIGHT_BOOSTFACTOR]`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L275)

Ambient light boost: Brightens what the sun does not light, in flight. Below 0 it darkens it.

### node `MOD_SETTINGS[ksp]/SETTING[AMBIENTLIGHT_BOOSTFACTOR_MAPONLY]`

[line 291](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L291)

Ambient light boost: map: Brightens what the sun does not light, in the map view. Below 0 it darkens it.

### node `MOD_SETTINGS[ksp]/SETTING[AMBIENTLIGHT_BOOSTFACTOR_EDITONLY]`

[line 307](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L307)

Ambient light boost: editor: Brightens what the lights do not reach, in the VAB and SPH. Below 0 it darkens it.

### node `MOD_SETTINGS[ksp]/SETTING[FALLBACK_UNDERWATER_MODE]`

[line 327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L327)

Only KSP's settings code touches it (Assembly-CSharp, decompiled; no other
assembly names it). Both of its screens take 1 for on. For off, its settings
screen's toggle writes its intDisabled (0 in the class), the in-flight
VideoSettings 2.

### node `MOD_SETTINGS[ksp]/SETTING[HIGHLIGHT_FX]`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L339)

Highlight FX: The glow around a part under the mouse or selected.

### node `MOD_SETTINGS[ksp]/SETTING[INFLIGHT_HIGHLIGHT]`

[line 351](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L351)

Part highlighter in flight: Parts are highlighted under the mouse in flight as well as in the editors.

### node `MOD_SETTINGS[ksp]/SETTING[PART_HIGHLIGHTER_BRIGHTNESSFACTOR]`

[line 363](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L363)

Part highlighter brightness: How bright a highlighted part glows.

### node `MOD_SETTINGS[ksp]/SETTING[CONIC_PATCH_DRAW_MODE]`

[line 380](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L380)

The map view's lines, in KSP's rendering section: in Gameplay here, where
the map's other switches are.

### node `MOD_SETTINGS[ksp]/SETTING[CONIC_PATCH_LIMIT]`

[line 395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L395)

ReDefinition's default, recommended: six encounters ahead, for transfers past several bodies; KSP's own is 3.

### node `MOD_SETTINGS[ksp]/SETTING[ORBIT_FADE_STRENGTH]`

[line 410](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L410)

Orbit line fade strength: How strongly an orbit line fades along its length.

### node `MOD_SETTINGS[ksp]/SETTING[ORBIT_FADE_DIRECTION_INV]`

[line 424](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L424)

Orbit line fade reversed: Orbit lines fade the other way.

### node `MOD_SETTINGS[ksp]/SETTING[ALWAYS_SHOW_TARGET_APPROACH_MARKERS]`

[line 436](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L436)

ReDefinition's default, recommended: the closest approach shows without hovering; KSP's own is False.

### node `MOD_SETTINGS[ksp]/SETTING[COMMNET_LOWCOLOR_BRIGHTNESSFACTOR]`

[line 448](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L448)

CommNet line brightness: How bright the CommNet links are drawn in the map view.

### node `MOD_SETTINGS[ksp]/SETTING[MASTER_VOLUME]`

[line 470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L470)

KSP's settings read every frame or at each use -- where KSP's own code reads
them (decompiled) -- take effect at once (`takesEffect = Live`).

KSP's Audio tab. Music and ambience follow OnGameSettingsApplied (MusicLogic),
the master volume is Unity's AudioListener (GameSettings.ApplySettings), the
other channels are read as their sounds play (AudioFX.SetSourceVolume), the
normalizer as it filters (VolumeNormalizer).

### node `MOD_SETTINGS[ksp]/SETTING[SHIP_VOLUME]`

[line 486](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L486)

Spacecraft: Engines, parts and everything else a vessel makes.

### node `MOD_SETTINGS[ksp]/SETTING[AMBIENCE_VOLUME]`

[line 502](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L502)

Ambience: Wind, the space centre and the buildings' background sounds.

### node `MOD_SETTINGS[ksp]/SETTING[UI_VOLUME]`

[line 518](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L518)

UI: Clicks and the other sounds of the interface.

### node `MOD_SETTINGS[ksp]/SETTING[MUSIC_VOLUME]`

[line 534](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L534)

Music: The music of the menus, the space centre and flight.

### node `MOD_SETTINGS[ksp]/SETTING[VOICE_VOLUME]`

[line 550](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L550)

Voices: The instructors' voices in the space centre's buildings.

### node `MOD_SETTINGS[ksp]/SETTING[SOUND_NORMALIZER_ENABLED]`

[line 566](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L566)

Sound normalizer: Evens out loud and quiet sounds.

### node `MOD_SETTINGS[ksp]/SETTING[SOUND_NORMALIZER_THRESHOLD]`

[line 579](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L579)

Threshold: The loudness above which the normalizer lowers the sound.

### node `MOD_SETTINGS[ksp]/SETTING[SOUND_NORMALIZER_RESPONSIVENESS]`

[line 594](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L594)

Responsiveness: How quickly the normalizer follows the loudness.

### node `MOD_SETTINGS[ksp]/SETTING[FLT_VESSEL_LABELS]`

[line 612](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L612)

KSP's General tab, its Gameplay section.

### node `MOD_SETTINGS[ksp]/SETTING[SHOW_SPACE_CENTER_CREW]`

[line 625](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L625)

Space center crew: Kerbals walk around the space centre.

### node `MOD_SETTINGS[ksp]/SETTING[KERBIN_TIME]`

[line 637](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L637)

Kerbin time: On: Kerbin's 6-hour days and 426-day years. Off: Earth's 24-hour days and 365-day years.

### node `MOD_SETTINGS[ksp]/SETTING[SHOW_DEADLINES_AS_DATES]`

[line 650](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L650)

Contract deadlines as dates: A contract's deadline shows as a date rather than as the time left.

### node `MOD_SETTINGS[ksp]/SETTING[temperatureGauges]`

[line 663](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L663)

Temperature gauges: Gauges beside parts that are heating up.

### node `MOD_SETTINGS[ksp]/SETTING[thermalHighlights]`

[line 675](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L675)

Thermal highlights: Parts that are heating up glow.

### node `MOD_SETTINGS[ksp]/SETTING[CAMERA_DOUBLECLICK_MOUSELOOK]`

[line 687](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L687)

Double click mouse look: A double click switches the mouse look on and off.

### node `MOD_SETTINGS[ksp]/SETTING[EVA_ROTATE_ON_MOVE]`

[line 700](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L700)

EVAs auto-rotate to camera: A kerbal on EVA turns to face where the camera looks as it moves.

### node `MOD_SETTINGS[ksp]/SETTING[IVA_RETAIN_CONTROL_POINT]`

[line 713](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L713)

Retain control point on IVA: Going IVA keeps the vessel's control point instead of controlling from the kerbal's seat.

### node `MOD_SETTINGS[ksp]/SETTING[UI_SCALE]`

[line 730](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L730)

KSP's default is 100 % on every screen; the default here follows the screen's
height in the game (KspBehaviour.Default): 150 % from 1440 lines, 200 % from
2160. KSP's own screen offers 80 to 200 % in tenths (GameplaySettingsScreen);
up to 400 % here, for large screens seen from afar.

### node `MOD_SETTINGS[ksp]/SETTING[CAMERA_FX_EXTERNAL]`

[line 747](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L747)

Camera wobble external: How much the camera shakes outside the vessel.

### node `MOD_SETTINGS[ksp]/SETTING[CAMERA_FX_INTERNAL]`

[line 762](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L762)

Camera wobble internal: How much the camera shakes inside the vessel.

### node `MOD_SETTINGS[ksp]/SETTING[ADVANCED_TWEAKABLES]`

[line 778](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L778)

ReDefinition's default, recommended: autostrut and the other options in the parts' menus; KSP's own is False.

### node `MOD_SETTINGS[ksp]/SETTING[PRELAUNCH_DEFAULT_THROTTLE]`

[line 791](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L791)

Default throttle in prelaunch: The throttle a vessel stands at on the launch pad.

### node `MOD_SETTINGS[ksp]/SETTING[AUTOHIDE_NAVBALL]`

[line 807](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L807)

Autohide navball in map view: The navball hides in the map view.

### node `MOD_SETTINGS[ksp]/SETTING[EXTENDED_BURNTIME]`

[line 821](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L821)

ReDefinition's default, recommended: when to start a manoeuvre burn, on the navball; KSP's own is False.

### node `MOD_SETTINGS[ksp]/SETTING[KERBNET_ALIGNS_WITH_ORBIT]`

[line 834](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L834)

KerbNet map aligns with orbit: The KerbNet map turns with the vessel's orbit.

### node `MOD_SETTINGS[ksp]/SETTING[ADVANCED_MESSAGESAPP]`

[line 847](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L847)

Advanced message application: The message app sorts and filters its messages.

### node `MOD_SETTINGS[ksp]/SETTING[NAVIGATION_GHOSTING]`

[line 859](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L859)

Ghosted navigation markers: Markers on the far side of the navball show faintly.

### node `MOD_SETTINGS[ksp]/SETTING[EVA_DEFAULT_HELMET_ON]`

[line 872](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L872)

Helmet on by default: A kerbal going on EVA wears the helmet.

### node `MOD_SETTINGS[ksp]/SETTING[EVA_DEFAULT_NECKRING_ON]`

[line 885](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L885)

Neck ring on by default: A kerbal going on EVA wears the neck ring.

### node `MOD_SETTINGS[ksp]/SETTING[EVA_LADDER_CHECK_END]`

[line 898](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L898)

Kerbals stop at end of ladder: A kerbal climbing a ladder stops at its end rather than stepping off.

### node `MOD_SETTINGS[ksp]/SETTING[SHOW_EXIT_TO_MENU_CONFIRMATION]`

[line 914](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L914)

KSP's General tab, its System section and Making History's: sections of the
Gameplay tab here, as KSP's own General tab holds them beside its gameplay.

### node `MOD_SETTINGS[ksp]/SETTING[SHOW_WRONG_VESSEL_TYPE_CONFIRMATION]`

[line 927](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L927)

Wrong vessel type confirmation: KSP asks before it launches a vessel built for the other launch site.

### node `MOD_SETTINGS[ksp]/SETTING[SHOW_DELETE_ALARM_CONFIRMATION]`

[line 940](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L940)

Delete alarm confirmation: KSP asks before it deletes an alarm.

### node `MOD_SETTINGS[ksp]/SETTING[SIMULATE_IN_BACKGROUND]`

[line 953](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L953)

Simulate in background: KSP keeps running while another window has the focus.

### node `MOD_SETTINGS[ksp]/SETTING[dontShowLauncher]`

[line 966](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L966)

Don't show game launcher: KSP starts without its launcher.

### node `MOD_SETTINGS[ksp]/SETTING[SHOW_VERSION_WATERMARK]`

[line 979](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L979)

Version watermark in game: KSP's version shows in a corner of the screen.

### node `MOD_SETTINGS[ksp]/SETTING[SHOW_ANALYTICS_DIALOG]`

[line 991](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L991)

Unity analytics dialog at next start only: KSP asks about Unity's analytics once more at the next start.

### node `MOD_SETTINGS[ksp]/SETTING[MAX_VESSELS_BUDGET]`

[line 1004](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1004)

Max persistent debris: How many pieces of debris KSP keeps before it removes the oldest.

### node `MOD_SETTINGS[ksp]/SETTING[DECLUTTER_KSC]`

[line 1019](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1019)

Tidy up debris at KSC: Debris lying at the space centre is removed.

### node `MOD_SETTINGS[ksp]/SETTING[PHYSICS_FRAME_DT_LIMIT]`

[line 1031](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1031)

Max physics delta-time per frame: How much game time one frame may advance at most. Lower keeps the frame rate up when the physics is heavy, and the game then runs slower than real time; higher lets it catch up with several physics steps in one frame, at the frame rate's cost. The physics step itself stays the same.

### node `MOD_SETTINGS[ksp]/SETTING[ORBIT_DRIFT_COMPENSATION]`

[line 1046](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1046)

Orbital drift compensation: Keeps an orbit from drifting while the vessel is under physics without thrust.

### node `MOD_SETTINGS[ksp]/SETTING[PHYSICS_EASE]`

[line 1059](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1059)

Ease in gravity: Gravity comes in gently as a vessel is loaded on the ground.

### node `MOD_SETTINGS[ksp]/SETTING[VERBOSE_DEBUG_LOG]`

[line 1072](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1072)

Verbose logging: KSP writes more into its log.

### node `MOD_SETTINGS[ksp]/SETTING[MISSION_GAP_CAMERA_VAB_CONTROLS]`

[line 1085](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1085)

VAB camera controls in GAP: The mission builder's part editor uses the VAB's camera controls.

### node `MOD_SETTINGS[ksp]/SETTING[MISSION_MINIMUM_CANVAS_ZOOM]`

[line 1097](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1097)

Minimum canvas zoom: How far the mission builder's canvas zooms out.

### node `MOD_SETTINGS[ksp]/SETTING[mouseWheelSensitivity]`

[line 1115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1115)

KSP's Input screen: Mouse, Track IR and 6-DOF. Track IR's switches are fields
of its running object, which saves them with KSP's settings (TrackIR.Settings).

### node `MOD_SETTINGS[ksp]/SETTING[TRACKIR_ENABLED]`

[line 1130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1130)

Track IR enabled: KSP follows a Track IR head tracker.

### node `MOD_SETTINGS[ksp]/SETTING[trackIrFlight]`

[line 1143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1143)

Flight external: Track IR moves the camera outside the vessel.

### node `MOD_SETTINGS[ksp]/SETTING[trackIrIva]`

[line 1157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1157)

Flight internal: Track IR moves the camera inside the vessel.

### node `MOD_SETTINGS[ksp]/SETTING[trackIrEva]`

[line 1171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1171)

Flight EVA: Track IR moves the camera on EVA.

### node `MOD_SETTINGS[ksp]/SETTING[trackIrMap]`

[line 1185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1185)

Flight map view: Track IR moves the camera in the map view.

### node `MOD_SETTINGS[ksp]/SETTING[trackIrKsc]`

[line 1199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1199)

Space center: Track IR moves the camera at the space centre.

### node `MOD_SETTINGS[ksp]/SETTING[trackIrTrackingStation]`

[line 1213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1213)

Tracking station: Track IR moves the camera in the tracking station.

### node `MOD_SETTINGS[ksp]/SETTING[trackIrEditors]`

[line 1227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1227)

Editors: Track IR moves the camera in the VAB and SPH.

### node `MOD_SETTINGS[ksp]/SETTING[SPACENAV_CAMERA_SENS_ROT]`

[line 1241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1241)

Camera pitch, yaw, roll: sensitivity: How fast a 6-DOF device turns the camera. Its two keys are in the Keys tab, under Flight.

### node `MOD_SETTINGS[ksp]/SETTING[SPACENAV_CAMERA_SHARPNESS_ROT]`

[line 1257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1257)

Camera pitch, yaw, roll: sharpness: How directly the camera follows a 6-DOF device's turns.

### node `MOD_SETTINGS[ksp]/SETTING[SPACENAV_CAMERA_SENS_LIN]`

[line 1272](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1272)

Camera translation: sensitivity: How fast a 6-DOF device moves the camera.

### node `MOD_SETTINGS[ksp]/SETTING[SPACENAV_CAMERA_SHARPNESS_LIN]`

[line 1288](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1288)

Camera translation: sharpness: How directly the camera follows a 6-DOF device's moves.

### node `MOD_SETTINGS[ksp]/SETTING[SPACENAV_FLIGHT_SENS_ROT]`

[line 1303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1303)

Flight pitch, yaw, roll: sensitivity: How strongly a 6-DOF device steers the vessel.

### node `MOD_SETTINGS[ksp]/SETTING[SPACENAV_FLIGHT_SENS_LIN]`

[line 1318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1318)

Flight translation: sensitivity: How strongly a 6-DOF device translates the vessel.

### node `MOD_SETTINGS[ksp]/REQUIRES`

[line 1338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1338)

V-Sync while DLSS frame generation runs, as NVIDIA's DLSS-G programming guide
has it (22.1, 22.2): every refresh at most, and none with a build of DLSS-G
that does not support V-Sync. Judged while ReDefinition's frame generation is
on and DLSS presents it (KspBehaviour.Check); any value passes otherwise.

### node `MOD_SETTINGS[ksp]/REQUIRES(#2)`

[line 1345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1345)

(with the comment of the run above)

### node `MOD_SETTINGS[ksp]/REQUIRES(#3)`

[line 1357](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1357)

V-Sync while Intel's XeLL lowers the latency -- with XeSS frame generation, or
alone on an Intel GPU with lowLatency=1 -- as Intel's XeLL guide has it (Integration
Checklist): every refresh at most. Judged while it does (KspBehaviour.Check); any
value passes otherwise.

### node `MOD_SETTINGS[ksp]/PROFILE[low]`

[line 1369](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1369)

What each graphics profile sets over the defaults: quality settings only. High
is the defaults; a block for it names only what High raises beyond them. Surface
FX stay on in every tier: the dust engines raise near the ground, only while they
fire (ModuleSurfaceFX).

### node `MOD_SETTINGS[ksp]/PROFILE[medium]`

[line 1382](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1382)

(with the comment of the run above)

### node `MOD_SETTINGS[ksp]/PROFILE[high]`

[line 1390](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1390)

(with the comment of the run above)

### node `MOD_SETTINGS[ksp]/PROFILE[ultra]`

[line 1398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1398)

(with the comment of the run above)

### node `MOD_SETTINGS[ksp]/PROFILE[max]`

[line 1407](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/KSP.cfg#L1407)

(with the comment of the run above)

