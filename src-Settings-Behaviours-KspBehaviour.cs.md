# src/Settings/Behaviours/KspBehaviour.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs)

### class `ReDefinition.Settings.Behaviours.KspBehaviour`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L37)

KSP's own settings (KSP 1.12.5, decompiled) -- what their registration
cannot say in data.

They are static fields of GameSettings. KSP hands the quality ones to Unity
in GameSettings.ApplySettings -- the quality level, the texture mipmap limit,
V-Sync, the pixel light count, the shadow cascades -- and the frame limit
through Application.targetFrameRate. The others are read where they matter:
the terrain shader quality and the terrain detail preset when a planet's
surface is built, terrain scatter likewise, surface FX when a part's module
starts, aerodynamic FX (FXCamera, AerodynamicsFX) and the reflection probe on
OnGameSettingsApplied. A value set here is saved as KSP's own settings
screens save it -- GameSettings.SaveSettings, the registration's `save`.

Here: what follows a change (FollowUp), the terrain detail preset, the
screen resolution, the two bits of the temperature gauges' mode, Making
History's settings only with the expansion, and what another mod holds for
itself -- the reflection refresh while Deferred caps it, the terrain shader
quality while Kopernicus enforces or warns about a level.

The engine settings take effect as GameSettings.ApplySettings sets them:
the physics step limit, running in the background, the UI scale, the
master volume, the highlighting, and the resolution where it differs from
the screen's. Antialiasing is kept for the reset only: while the upscaler runs it
switches MSAA off again whenever KSP's settings are applied
(ReDefinitionAddon.OnGameSettingsApplied), which FollowUp fires after every
change here.

### enum `ReDefinition.Settings.Behaviours.KspBehaviour.Follow`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L40)

What follows a change of one of KSP's settings, at the end of the frame (FollowUp).

### enum member `ReDefinition.Settings.Behaviours.KspBehaviour.Follow.None`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L43)

Nothing to do now: read where it is used, at the next scene or start.

### enum member `ReDefinition.Settings.Behaviours.KspBehaviour.Follow.Quality`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L45)

Unity's quality settings from GameSettings, then the event.

### enum member `ReDefinition.Settings.Behaviours.KspBehaviour.Follow.Event`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L48)

OnGameSettingsApplied alone: the reflection probe, terrain
scatter's shadows and the aerodynamic FX listen to it.

### enum member `ReDefinition.Settings.Behaviours.KspBehaviour.Follow.Engine`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L50)

The engine settings of GameSettings.ApplySettings, then the event.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.QualityFollow`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L54)

The settings Unity's quality settings are set again for, then the event.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.NoFollow`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L61)

The settings read where they are used: nothing follows a change of them.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.EngineFollow`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L67)

The settings GameSettings.ApplySettings hands the engine, set again, then the event.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.MakingHistory`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L75)

Making History's settings, which KSP's own screen shows only with the
expansion installed (SettingsExpansion).

### field `ReDefinition.Settings.Behaviours.KspBehaviour.qualityDue`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L82)

Which of Unity's quality settings the end-of-frame follow-up sets again,
and whether the engine settings, besides firing the event.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.engineDue`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L83)

(with the comment of the run above)

### constant `ReDefinition.Settings.Behaviours.KspBehaviour.DlssEveryRefreshCheck`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L91)

KSP.cfg's REQUIRES on V-Sync while DLSS frame generation runs: every
refresh at most -- "SyncInterval &gt; 1: Not supported" -- and none where its
build does not support V-Sync -- "hide or disable VSync toggle"
(ProgrammingGuideDLSS\_G.md 22.1, 22.2). Held at run time: Unity's V-Sync
count while it runs, KSP's SYNC\_VBL left as the player set it (Hold). The
proxy holds the same at Present.

### constant `ReDefinition.Settings.Behaviours.KspBehaviour.DlssVsyncCheck`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L92)

(with the comment of the run above)

### constant `ReDefinition.Settings.Behaviours.KspBehaviour.XellEveryRefreshCheck`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L100)

KSP.cfg's REQUIRES on V-Sync while Intel's XeLL lowers the latency -- with XeSS
frame generation always, alone on an Intel GPU in its low latency mode: every
refresh at most, "when VSync is enabled, sync interval for
IDXGISwapChain::Present must always be 1 when Low Latency is active"
(xell\_developer\_guide\_english.md, Integration Checklist). Held at run time like
DLSS's; the proxy holds the same at Present.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.SettingsApplied`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L104)

KSP's settings applied, with the id of KSP's registration: the settings
window reads them all at its next sync (SettingsWindow.FollowModSoon).

### field `ReDefinition.Settings.Behaviours.KspBehaviour.DlssFrameGenerationRuns`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L109)

Set by the upscaler's add-on in the game: whether DLSS frame generation
presents ReDefinition's frame generation now, and whether its build
presents with V-Sync. Unset outside the game, where every value passes.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.DlssFrameGenerationVsync`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L110)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.KspBehaviour.XellEveryRefresh`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L114)

Set alike: whether XeLL's low latency mode holds the proxy's Present to every
refresh at most now. Unset outside the game, where every value passes.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.vSyncHeld`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L117)

Whether Unity's V-Sync count is held apart from SYNC\_VBL now.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.deferred`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L121)

Whether Deferred is loaded, and whether it caps the reflection refresh and resolution; the terrain
shader level Kopernicus holds, or -1.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.capRefresh`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L122)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.KspBehaviour.capResolution`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L123)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.KspBehaviour.kopernicusLevel`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L124)

(with the comment of the run above)

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Attach(RegisteredMod)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L127)

What other mods hold of KSP's settings, asked once: Deferred's caps, Kopernicus' shader level.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Default(RegisteredMod,string)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L137)

KSP's interface at the size the screen's height asks for, where KSP's own
default is 100 % on every screen.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.UiScaleFor(int)`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L151)

100 % below 1440 lines, 150 % from 1440, 200 % from 2160 (4K).

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Version(RegisteredMod)`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L159)

Versioning asks the game's own object, which is there only in the game.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.InstallHooks(RegisteredMod)`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L174)

KSP's own settings screen is no window the settings window's sync sees
open: all of KSP's settings are read at its next tick once they are
applied.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Reach(RegisteredMod,SettingRegistration,Func<string>,Action<string>,Type)`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L186)

The settings a member path cannot give as their rows show them, and those another mod holds or that
need Making History, left out.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.MakingHistoryInstalled`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L262)

Whether the Making History expansion is installed; false where that cannot be asked.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Bit(int)`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L275)

A bit of the temperature gauges' mode as a switch's text.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.SetBit(int,string)`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L281)

A bit of the temperature gauges' mode set from a switch's text.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.ResolutionText(int,int)`

[line 291](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L291)

A resolution as its row writes it: "1920 x 1080".

### method `ReDefinition.Settings.Behaviours.KspBehaviour.ParseResolution(string,int,int)`

[line 297](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L297)

A resolution as ResolutionText writes it, x or X between; false for anything else.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Resolutions`

[line 311](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L311)

The resolutions this monitor offers, each once, smallest first, with
the one KSP holds among them -- a window dragged to a size of its own.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Check(RegisteredMod,string,string)`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L338)

The V-Sync checks: while DLSS frame generation runs, every refresh at most, or V-Sync off where its
build cannot present with it; while XeLL holds the Present, every refresh at most. Null for another
check or a value that is no number.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Provides(string)`

[line 356](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L356)

The three V-Sync checks above.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.HeldAtRunTime(string)`

[line 362](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L362)

All three: Unity's V-Sync count is held while they apply, SYNC\_VBL left as the player set it.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Hold(RegisteredMod,BundledSetting,string)`

[line 369](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L369)

V-Sync as KSP hands it to Unity (GameSettings.ApplySettings), set again
after every time KSP's settings are applied, which hands it SYNC\_VBL.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Finish(RegisteredMod,BundledSetting,SettingRegistration)`

[line 387](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L387)

Choices only the running game knows -- terrain presets, resolutions --, what Deferred's caps leave of
the reflection probe's, and the follow-up of each setting after a write.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.DeferredCaps(bool,bool)`

[line 433](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L433)

Deferred's two caps as its loader reads them -- the first Deferred\_config
node of a Deferred config (Settings.LoadSettings) -- each on where it
cannot be read: its own default, and outside the game.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.DeferredConfig`

[line 453](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L453)

Apart, so that a GameDatabase missing outside the game is an exception
the caller catches, not one thrown as the caller is compiled.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.KopernicusShaderLevel`

[line 471](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L471)

Kopernicus sets the terrain shader quality back to its level in every
frame, and saves KSP's settings as it does, where its config says
EnforceShaders; and posts a warning in every frame outside a game where
it says WarnShaders (TerrainQualitySetter, from its source). Its settings
window switches neither, so they are read once. The level, or -1 where it
holds none or cannot be asked.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.FollowUp(Follow,string)`

[line 505](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L505)

As KSP's own settings screens finish (SettingsScreen, MiniSettings,
decompiled): Unity's quality settings from GameSettings, then
OnGameSettingsApplied -- the event the reflection probe, terrain scatter,
the FX camera and this mod's own quality overrides listen to.

Once at the end of the frame however many settings change, with one event:
every listener runs once -- CommNet builds its network anew on it. The
event fires even where the quality part throws, since it is what puts this
mod's quality overrides back.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.ApplyEngine`

[line 542](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L542)

As GameSettings.ApplySettings and KSP's start (ApplyEngineSettings) set
them. The resolution only where it differs from the screen's, as there:
a change resizes the swapchain.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.ApplyQuality(HashSet<string>)`

[line 580](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L580)

What GameSettings.ApplySettings hands Unity, but only what changed: a new
quality level sets every one of Unity's quality settings anew
(SetQualityLevel), and with it what other mods set over them for the
scene -- so the level is set only where it moved, the members KSP hands
over after it all again, and what the others hold put back (OthersHold).
Without a new level only the members that changed are set.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.PixelLightCount`

[line 602](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L602)

KSP's pixel light count as Unity is to have it: with Deferred at 64 at
least, as Deferred sets it at every scene load (Deferred.OnSceneLoaded:
Math.Max(GameSettings.LIGHT\_QUALITY, 64)). Deferred starts in the main
menu and stays, so its type being loaded is enough.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.deferredLoaded`

[line 608](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L608)

Whether Deferred is loaded: -1 not asked yet, 0 no, 1 yes.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.DeferredLoaded`

[line 611](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L611)

Whether Deferred's type is loaded, asked once.

### struct `ReDefinition.Settings.Behaviours.KspBehaviour.HeldQuality`

[line 625](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L625)

What other mods set over Unity's quality level for the scene, which a
new level would take back until the next scene: Scatterer's shadow
distance where it holds one -- its static originalShadowDistance is the
level's own while it does, 0 otherwise, and what it puts back when its
terrain shadows go off -- and its shadow projection where it sets one:
with the unified camera and d3d11ShadowFix or terrainShadows, or with
shadowsOnOcean or oceanLightRays (Scatterer.SetShadows, 0.908, decompiled).
Deferred's light count follows PixelLightCount.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.HeldQuality.Distance`

[line 629](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L629)

Whether Scatterer holds the shadow distance, the distance held, and its originalShadowDistance
field; whether it sets the shadow projection, and the projection held.

### field `ReDefinition.Settings.Behaviours.KspBehaviour.HeldQuality.ShadowDistance`

[line 630](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L630)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.KspBehaviour.HeldQuality.Original`

[line 631](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L631)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.KspBehaviour.HeldQuality.Projection`

[line 632](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L632)

(with the comment of the run above)

### field `ReDefinition.Settings.Behaviours.KspBehaviour.HeldQuality.ShadowProjection`

[line 633](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L633)

(with the comment of the run above)

### method `ReDefinition.Settings.Behaviours.KspBehaviour.OthersHold`

[line 637](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L637)

What other mods hold over Unity's quality level now, taken before a new level is set.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.SetsProjection(Type,object)`

[line 668](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L668)

Whether Scatterer's SetShadows sets the shadow projection with its settings as
they are now.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.Flag(object,string)`

[line 680](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L680)

The settings object's bool field of that name; false where it has none.

### method `ReDefinition.Settings.Behaviours.KspBehaviour.PutBack(HeldQuality)`

[line 689](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L689)

After a new quality level -- the settings window's, or KSP's reset
through GameSettings.ApplySettings, which sets the level and the light
count as KSP's own screen does: what OthersHold took set again.

### class `ReDefinition.Settings.Behaviours.KspPresets`

[line 702](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L702)

KSP's terrain detail presets, by name: Low, Default and High unless something
has added more.

### method `ReDefinition.Settings.Behaviours.KspPresets.Index(string)`

[line 706](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L706)

Where the first preset of that name stands -- the one a name selects, as
Parallax's requirement judges it by position among the names -- or -1.

### method `ReDefinition.Settings.Behaviours.KspPresets.Names`

[line 716](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L716)

The presets' names in KSP's order, for the terrain detail row; empty before they are loaded.

### method `ReDefinition.Settings.Behaviours.KspPresets.Select(string)`

[line 730](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/KspBehaviour.cs#L730)

By its index: SetPreset(string) in KSP 1.12.5 compares the current name
rather than the one asked for and never moves presetIndex, which KSP's
settings screens read and write back.

