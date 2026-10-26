# src/Settings/BundledSettingsAddon.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs)

## class `ReDefinition.Settings.BundledSettingsAddon`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L29)

When the bundled settings reach their mods. The windows' part is
ModWindowsAddon's.

At every scene change the values are handed over again.
That happens when the next scene is requested, before it loads (OnSceneLoadRequested).
It happens again when the scene has loaded and when its GUI is ready,
after the mods' own per-scene applies (OnLevelLoaded, OnLevelReady).
It also happens at every change of camera mode (OnCameraChange).
Awake says in what order KSP calls the handlers.
Values already in place are left alone (BundledStore).

In the main menu the values are handed over again on the tick below.
EVE sets up that scene's managers late: five physics frames after its
global manager starts there, for Kopernicus
(GlobalEVEManager.waitToRunLateSetup; GenericEVEManager: SceneLoad main
menu, DelayedLoad).
Its apply then puts EVE's own cloud quality back over ReDefinition's.
Physics frames are not seconds, so this asks again while the
menu is up. Handing over values already in place costs nothing and says
nothing.

### constant `ReDefinition.Settings.BundledSettingsAddon.TickInterval`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L33)

Seconds between the ticks below, in unscaled time.

### field `ReDefinition.Settings.BundledSettingsAddon.instance`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L37)

The add-on, for the static queues' scheduling; the follow-ups for the end of the frame and for the next
scene change, by key, a later one replacing an earlier of the same key.

### field `ReDefinition.Settings.BundledSettingsAddon.endOfFrame`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSettingsAddon.beforeScene`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Settings.BundledSettingsAddon.endOfFrameScheduled`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L41)

Whether a coroutine already waits for the end of the frame, and when the next tick is due.

### field `ReDefinition.Settings.BundledSettingsAddon.nextTick`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L42)

(with the comment of the run above)

### method `ReDefinition.Settings.BundledSettingsAddon.Awake`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L49)

Kept across scenes, its handlers on KSP's events subscribed at the start of the game.
KSP's GameEvents call their handlers from the last subscribed to the first (EventData.Fire,
decompiled: while (count-- &gt; 0)).
TUFX subscribes at the end of loading (its ModuleManagerPostLoad), so
ReDefinition's run after TUFX's, in the same frame, and no frame shows its profile first.

### method `ReDefinition.Settings.BundledSettingsAddon.OnDestroy`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L61)

Its handlers off KSP's events.

### method `ReDefinition.Settings.BundledSettingsAddon.AtEndOfFrame(string,Action)`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L75)

Once, at the end of this frame, however often it is asked for.
It serves EVE's rebuild of its clouds, as EveCompatibility does it: a renderer still
rendering in the frame would set itself up again just before it is
destroyed. It also serves Parallax's updates of its materials.

### method `ReDefinition.Settings.BundledSettingsAddon.Schedule`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L89)

Waiting for the end of the frame takes a coroutine; where none can
run, the queue is emptied at once rather than never.

### method `ReDefinition.Settings.BundledSettingsAddon.OnDisable`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L108)

Unity stops a coroutine when this is disabled, so the flag goes with
it -- otherwise nothing would ever be scheduled again, and every
follow-up after that would only be queued.

### method `ReDefinition.Settings.BundledSettingsAddon.AtNextSceneChange(string,Action)`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L118)

Once, as the next scene is asked for: Parallax's scatter
renormalisation, which its own window does with the planet rebuilt
and the game paused. A change made while a scene is already being
left runs with it -- these are emptied after the values are handed
over.

### method `ReDefinition.Settings.BundledSettingsAddon.RunAtEndOfFrame`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L132)

Runs the end-of-frame queue once the frame has been drawn.

### method `ReDefinition.Settings.BundledSettingsAddon.Run(Dictionary<string,Action>,string)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L140)

Every follow-up queued, each on its own: a failure is a warning, the rest run.

### method `ReDefinition.Settings.BundledSettingsAddon.OnSceneLoadRequested(GameScenes)`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L162)

Before the next scene loads: what is kept here to the mods, failures tried again, then the queued
follow-ups.
Scatterer reads its node in the new scene's Awake, and Deferred sets up its reflections as the scene loads.

### field `ReDefinition.Settings.BundledSettingsAddon.caughtUp`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L171)

Once per run, as soon as the mods are built: a mod installed since the
profile was chosen, or one built differently now, has never had that
profile's values. The player should not have to press Apply for that.

### method `ReDefinition.Settings.BundledSettingsAddon.CatchUpProfile(string)`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L174)

The graphics profile to mods that have not had it, once per run, its problems reported.

### method `ReDefinition.Settings.BundledSettingsAddon.OnLevelLoaded(GameScenes)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L194)

The scene has loaded: the profile caught up, what is kept here to the mods, the requirements enforced.
The mods' own per-scene applies come first: EVE's puts its quality values back, and TUFX applies its own
profile (onLevelWasLoaded).

### method `ReDefinition.Settings.BundledSettingsAddon.OnLevelReady(GameScenes)`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L204)

The scene's GUI is ready, after the mods' own applies: what is kept here to the mods again, the
requirements enforced.

### method `ReDefinition.Settings.BundledSettingsAddon.OnGameSettingsApplied`

[line 213](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L213)

KSP's own settings screen, or this mod's KSP rows, applied: what a
loaded mod requires is put back over a value set there. The settings
window follows KSP's settings through KSP's registration (KspBehaviour).

### method `ReDefinition.Settings.BundledSettingsAddon.OnCameraChange(CameraManager.CameraMode)`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L219)

TUFX applies its own profile at a change of camera mode: what is kept here goes back over it.

### method `ReDefinition.Settings.BundledSettingsAddon.Update`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/BundledSettingsAddon.cs#L225)

The end-of-frame queue scheduled where it waits, and every TickInterval the tick described above.

