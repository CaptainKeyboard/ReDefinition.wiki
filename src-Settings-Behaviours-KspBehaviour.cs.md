# src/Settings/Behaviours/KspBehaviour.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs)

## class `ReDefinition.Settings.Behaviours.KspBehaviour`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L32)

KSP's own settings (KSP 1.12.5, decompiled): what their registration
cannot say in data.

They are static fields of GameSettings. KSP hands the quality ones to Unity
in GameSettings.ApplySettings: the quality level, the texture mipmap limit,
V-Sync, the pixel light count and the shadow cascades. The frame limit goes
through Application.targetFrameRate.
The others are read where they matter.
The terrain shader quality and the terrain detail preset are read when a planet's
surface is built, and terrain scatter likewise. Surface FX is read when a part's module
starts. Aerodynamic FX (FXCamera, AerodynamicsFX) and the reflection probe read it on
OnGameSettingsApplied.
A value set here is saved as KSP's own settings
screens save it: GameSettings.SaveSettings, the registration's `save`.

This class handles what follows a change (FollowUp), the terrain detail preset and the
screen resolution. It handles the two bits of the temperature gauges' mode and Making
History's settings, which exist only with the expansion.
It also handles what another mod holds for itself: the reflection refresh while Deferred caps it,
and the terrain shader quality while Kopernicus enforces or warns about a level.
EngineFollow and QualityFollow say how the engine settings and antialiasing take effect.

### enum member `ReDefinition.Settings.Behaviours.KspBehaviour.Follow.None`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L38)

Nothing to do now: read where it is used, at the next scene or start.

### enum member `ReDefinition.Settings.Behaviours.KspBehaviour.Follow.Quality`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L40)

Unity's quality settings from GameSettings, then the event.

### enum member `ReDefinition.Settings.Behaviours.KspBehaviour.Follow.Event`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L43)

OnGameSettingsApplied alone: the reflection probe, terrain
scatter's shadows and the aerodynamic FX listen to it.

### enum member `ReDefinition.Settings.Behaviours.KspBehaviour.Follow.Engine`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L45)

The engine settings of GameSettings.ApplySettings, then the event.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.QualityFollow`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L52)

The settings Unity's quality settings are set again for, then the event.
Antialiasing is kept for the reset only: while the upscaler runs it
switches MSAA off again whenever KSP's settings are applied
(ReDefinitionAddon.OnGameSettingsApplied), which FollowUp fires after every change here.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.NoFollow`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L59)

The settings read where they are used: nothing follows a change of them.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.EngineFollow`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L66)

The settings GameSettings.ApplySettings hands the engine, set again, then the event.
They take effect as GameSettings.ApplySettings sets them, the resolution only where it differs from the screen's.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.MakingHistory`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L74)

Making History's settings, which KSP's own screen shows only with the
expansion installed (SettingsExpansion).

### field `ReDefinition.Settings.Behaviours.KspBehaviour.qualityDue`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L81)

Which of Unity's quality settings the end-of-frame follow-up sets again,
and whether the engine settings, besides firing the event.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.engineDue`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L82)

(with the comment of the run above)

### constant `ReDefinition.Settings.Behaviours.KspBehaviour.DlssEveryRefreshCheck`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L90)

KSP.cfg's REQUIRES on V-Sync while DLSS frame generation runs.
V-Sync is on every refresh at most -- "SyncInterval &gt; 1: Not supported" -- and off where its
build does not support V-Sync -- "hide or disable VSync toggle"
(ProgrammingGuideDLSS\_G.md 22.1, 22.2).
Held at run time: Unity's V-Sync count while it runs, KSP's SYNC\_VBL left as the player set it (Hold).
The proxy holds the same at Present.

### constant `ReDefinition.Settings.Behaviours.KspBehaviour.DlssVsyncCheck`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L91)

(with the comment of the run above)

### constant `ReDefinition.Settings.Behaviours.KspBehaviour.XellEveryRefreshCheck`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L99)

KSP.cfg's REQUIRES on V-Sync while Intel's XeLL lowers the latency.
That is always so with XeSS frame generation, and alone on an Intel GPU in its low latency mode.
V-Sync is on every refresh at most, "when VSync is enabled, sync interval for
IDXGISwapChain::Present must always be 1 when Low Latency is active"
(xell\_developer\_guide\_english.md, Integration Checklist). Held at run time like
DLSS's; the proxy holds the same at Present.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.SettingsApplied`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L103)

KSP's settings applied, with the id of KSP's registration: the settings
window reads them all at its next sync (SettingsWindow.FollowModSoon).

### field `ReDefinition.Settings.Behaviours.KspBehaviour.DlssFrameGenerationRuns`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L108)

Set by the upscaler's add-on in the game: whether DLSS frame generation
presents ReDefinition's frame generation now, and whether its build
presents with V-Sync. Unset outside the game, where every value passes.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.DlssFrameGenerationVsync`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L109)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.KspBehaviour.XellEveryRefresh`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L113)

Set alike: whether XeLL's low latency mode holds the proxy's Present to every
refresh at most now. Unset outside the game, where every value passes.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.vSyncHeld`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L116)

Whether Unity's V-Sync count is held apart from SYNC\_VBL now.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.deferred`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L120)

Whether Deferred is loaded, and whether it caps the reflection refresh and resolution; the terrain
shader level Kopernicus holds, or -1.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.capRefresh`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.KspBehaviour.capResolution`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L122)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.KspBehaviour.kopernicusLevel`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L123)

(with the comment of the run above)

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Attach(RegisteredMod)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L126)

What other mods hold of KSP's settings, asked once: Deferred's caps, Kopernicus' shader level.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Default(RegisteredMod,string)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L136)

KSP's interface at the size the screen's height asks for, where KSP's own
default is 100 % on every screen.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.UiScaleFor(int)`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L150)

100 % below 1440 lines, 150 % from 1440, 200 % from 2160 (4K).

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Version(RegisteredMod)`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L158)

Versioning asks the game's own object, which is there only in the game.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.InstallHooks(RegisteredMod)`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L173)

KSP's own settings screen is no window the settings window's sync sees
open: all of KSP's settings are read at its next tick once they are
applied.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Reach(RegisteredMod,SettingRegistration,Func<string>,Action<string>,Type)`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L185)

The settings a member path cannot give as their rows show them, and those another mod holds or that
need Making History, left out.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.MakingHistoryInstalled`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L261)

Whether the Making History expansion is installed; false where that cannot be asked.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Bit(int)`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L274)

A bit of the temperature gauges' mode as a switch's text.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.SetBit(int,string)`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L280)

A bit of the temperature gauges' mode set from a switch's text.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.ResolutionText(int,int)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L290)

A resolution as its row writes it: "1920 x 1080".

### method `ReDefinition.Settings.Behaviours.KspBehaviour.ParseResolution(string,int,int)`

[line 296](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L296)

A resolution as ResolutionText writes it, x or X between; false for anything else.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Resolutions`

[line 310](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L310)

The resolutions this monitor offers, each once, smallest first, with
the one KSP holds among them -- a window dragged to a size of its own.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Check(RegisteredMod,string,string)`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L337)

The V-Sync checks: while DLSS frame generation runs, every refresh at most, or V-Sync off where its
build cannot present with it; while XeLL holds the Present, every refresh at most. Null for another
check or a value that is no number.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Provides(string)`

[line 355](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L355)

The three V-Sync checks above.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.HeldAtRunTime(string)`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L361)

All three: Unity's V-Sync count is held while they apply, SYNC\_VBL left as the player set it.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Hold(RegisteredMod,BundledSetting,string)`

[line 368](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L368)

V-Sync as KSP hands it to Unity (GameSettings.ApplySettings), set again
after every time KSP's settings are applied, which hands it SYNC\_VBL.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Finish(RegisteredMod,BundledSetting,SettingRegistration)`

[line 386](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L386)

Choices only the running game knows -- terrain presets, resolutions --, what Deferred's caps leave of
the reflection probe's, and the follow-up of each setting after a write.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.DeferredCaps(bool,bool)`

[line 432](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L432)

Deferred's two caps as its loader reads them -- the first Deferred\_config
node of a Deferred config (Settings.LoadSettings) -- each on where it
cannot be read: its own default, and outside the game.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.DeferredConfig`

[line 452](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L452)

Apart, so that a GameDatabase missing outside the game is an exception
the caller catches, not one thrown as the caller is compiled.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.KopernicusShaderLevel`

[line 470](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L470)

Kopernicus sets the terrain shader quality back to its level in every
frame, and saves KSP's settings as it does, where its config says EnforceShaders.
It posts a warning in every frame outside a game where
it says WarnShaders (TerrainQualitySetter, from its source). Its settings
window switches neither, so they are read once.
The result is the level, or -1 where it holds none or cannot be asked.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.FollowUp(Follow,string)`

[line 504](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L504)

As KSP's own settings screens finish (SettingsScreen, MiniSettings,
decompiled): Unity's quality settings from GameSettings, then
OnGameSettingsApplied -- the event the reflection probe, terrain scatter,
the FX camera and this mod's own quality overrides listen to.

Once at the end of the frame however many settings change, with one event:
every listener runs once -- CommNet builds its network anew on it. The
event fires even where the quality part throws, since it is what puts this
mod's quality overrides back.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.ApplyEngine`

[line 541](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L541)

As GameSettings.ApplySettings and KSP's start (ApplyEngineSettings) set
them. The resolution only where it differs from the screen's, as there:
a change resizes the swapchain.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.ApplyQuality(HashSet<string>)`

[line 579](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L579)

What GameSettings.ApplySettings hands Unity, but only what changed.
A new quality level sets every one of Unity's quality settings anew
(SetQualityLevel), and with it what other mods set over them for the scene.
So the level is set only where it moved, the members KSP hands
over after it all again, and what the others hold put back (OthersHold).
Without a new level only the members that changed are set.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.PixelLightCount`

[line 601](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L601)

KSP's pixel light count as Unity is to have it: with Deferred at 64 at
least, as Deferred sets it at every scene load (Deferred.OnSceneLoaded:
Math.Max(GameSettings.LIGHT\_QUALITY, 64)). Deferred starts in the main
menu and stays, so its type being loaded is enough.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.deferredLoaded`

[line 607](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L607)

Whether Deferred is loaded: -1 not asked yet, 0 no, 1 yes.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.DeferredLoaded`

[line 610](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L610)

Whether Deferred's type is loaded, asked once.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.HeldQuality.Distance`

[line 627](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L627)

Whether Scatterer holds the shadow distance, the distance held, and its originalShadowDistance
field; whether it sets the shadow projection, and the projection held.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.HeldQuality.ShadowDistance`

[line 628](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L628)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.KspBehaviour.HeldQuality.Original`

[line 629](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L629)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.KspBehaviour.HeldQuality.Projection`

[line 630](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L630)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.KspBehaviour.HeldQuality.ShadowProjection`

[line 631](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L631)

(with the comment of the run above)

### method `ReDefinition.Settings.Behaviours.KspBehaviour.OthersHold`

[line 635](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L635)

What other mods hold over Unity's quality level now, taken before a new level is set.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.SetsProjection(Type,object)`

[line 666](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L666)

Whether Scatterer's SetShadows sets the shadow projection with its settings as
they are now.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Flag(object,string)`

[line 678](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L678)

The settings object's bool field of that name; false where it has none.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.PutBack(HeldQuality)`

[line 687](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L687)

After a new quality level -- the settings window's, or KSP's reset
through GameSettings.ApplySettings, which sets the level and the light
count as KSP's own screen does: what OthersHold took set again.

## enum `ReDefinition.Settings.Behaviours.KspBehaviour.Follow`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L35)

What follows a change of one of KSP's settings, at the end of the frame (FollowUp).

## struct `ReDefinition.Settings.Behaviours.KspBehaviour.HeldQuality`

[line 623](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L623)

What other mods set over Unity's quality level for the scene, which a
new level would take back until the next scene.
One is Scatterer's shadow distance, where it holds one. Its static originalShadowDistance is the
level's own while it does, 0 otherwise, and what it puts back when its terrain shadows go off.
The other is its shadow projection, where it sets one: with the unified camera and d3d11ShadowFix
or terrainShadows, or with shadowsOnOcean or oceanLightRays (Scatterer.SetShadows, 0.908, decompiled).
Deferred's light count follows PixelLightCount.

## class `ReDefinition.Settings.Behaviours.KspPresets`

[line 700](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L700)

KSP's terrain detail presets, by name: Low, Default and High unless something
has added more.

### method `ReDefinition.Settings.Behaviours.KspPresets.Index(string)`

[line 704](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L704)

Where the first preset of that name stands -- the one a name selects, as
Parallax's requirement judges it by position among the names -- or -1.

### method `ReDefinition.Settings.Behaviours.KspPresets.Names`

[line 714](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L714)

The presets' names in KSP's order, for the terrain detail row; empty before they are loaded.

### method `ReDefinition.Settings.Behaviours.KspPresets.Select(string)`

[line 728](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L728)

By its index: SetPreset(string) in KSP 1.12.5 compares the current name
rather than the one asked for and never moves presetIndex, which KSP's
settings screens read and write back.

