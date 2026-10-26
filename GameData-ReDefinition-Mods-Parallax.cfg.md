# GameData/ReDefinition/Mods/Parallax.cfg

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg)

## config `GameData/ReDefinition/Mods/Parallax.cfg`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L1)

Parallax Continued (All Rights Reserved, Gameslinx): its settings as ReDefinition
bundles them.

Its global settings are the static ConfigLoader.parallaxGlobalSettings, read
once while the game loads and saved by its window's Save button
(ParallaxSettings.SaveSettings) -- as a value set here is. Its groups are
structs, written back whole. After a change it does what its window does.
Tessellation and its range go through UpdateTerrainMaterials. The blending and
ambient occlusion go through UpdateTerrainKeywords and, for the quads not loaded
yet, on every body's terrain materials (their behaviour). The smooth planet
shadows and their steps go through UpdateScaledShadowMaterialSettings. Each of
these runs once a frame however many settings ask. Light shadows take effect when a part's light starts, planet
shadows from afar when the scaled system is set up. Scatter density and distance
are baked into every scatter: their behaviour bakes them again as the next scene
is asked for.

The format: docs/modders/registering-a-mod.md in ReDefinition's repository.

### node `MOD_SETTINGS[parallax]`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L19)

(documented at its other declaration)

### node `MOD_SETTINGS[parallax]/SETTING[maxTessellation]`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L34)

Terrain tessellation: How finely Parallax subdivides the terrain up close. Lower is faster.

### node `MOD_SETTINGS[parallax]/SETTING[maxTessellationRange]`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L48)

Tessellation distance: How far out the terrain is subdivided. Cheap on its own; how cheap depends on the edge length Parallax uses.

### node `MOD_SETTINGS[parallax]/SETTING[tessellationEdgeLength]`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L64)

In hundredths, as the window rounds a slider that is not whole and Parallax's
own free-text float field allows: the useful range is narrow and 1.5 lies in it.

### node `MOD_SETTINGS[parallax]/SETTING[advancedTextureBlending]`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L78)

Height-based texture blending: Blends the terrain's textures by their height maps rather than straight across. Costs very little. Planets seen from afar take it at the next start of KSP.

### node `MOD_SETTINGS[parallax]/SETTING[ambientOcclusion]`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L90)

Terrain ambient occlusion: The shading baked into the terrain textures, where rock meets ground. Costs very little. Planets seen from afar take it at the next start of KSP.

### node `MOD_SETTINGS[parallax]/SETTING[densityMultiplier]`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L102)

Scatter density: How many rocks, trees and grass Parallax places. 2 doubles them, 0.5 halves them.

### node `MOD_SETTINGS[parallax]/SETTING[rangeMultiplier]`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L117)

Scatter distance: How far out the scatter is drawn. 2 doubles the distance -- four times the objects.

### node `MOD_SETTINGS[parallax]/SETTING[fadeOutStartRange]`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L132)

Not baked into the scatters like the two above: Parallax hands it to the
scatter shader as the distribution is set up (ScatterData.SetDistributionVars).

### node `MOD_SETTINGS[parallax]/SETTING[lightShadows]`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L144)

Shadows from part lights: Part lights cast shadows. Costs frame rate with many lights.

### node `MOD_SETTINGS[parallax]/SETTING[lightShadowsQuality]`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L153)

Part light shadow quality: Resolution of the part lights' shadows.

### node `MOD_SETTINGS[parallax]/SETTING[scaledSpaceShadows]`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L163)

Planet self-shadows from afar: Mountains cast shadows on their planet seen from orbit.

### node `MOD_SETTINGS[parallax]/SETTING[smoothScaledSpaceShadows]`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L173)

Smooth planet shadows from afar: Softens the planet shadows seen from orbit, at no cost. If they flicker, switch it off or raise the steps.

### node `MOD_SETTINGS[parallax]/SETTING[scaledRaymarchedShadowStepCount]`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L184)

Planet shadow quality from afar: Steps for the planet shadows seen from orbit. More is finer and costs more.

### node `MOD_SETTINGS[parallax]/SETTING[collisionLevel]`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L204)

Which of its scatter objects are solid, as its window's tooltip names the
levels (installed DLL, ToolbarMenu): a scatter collides where its own level is
at least this one, and -1 switches colliders off (ConfigLoader). Parallax
reads it as the game loads -- its window marks it "Restart Required". A matter
of play, not of quality: no profile sets it.

### node `MOD_SETTINGS[parallax]/SETTING[colliderLookaheadTime]`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L220)

The rest of its settings file, for the reset -- not shown.

### node `MOD_SETTINGS[parallax]/SETTING[loadTexturesImmediately]`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L226)

(with the comment of the run above)

### node `MOD_SETTINGS[parallax]/SETTING[wireframeTerrain]`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L232)

(with the comment of the run above)

### node `MOD_SETTINGS[parallax]/SETTING[suppressCriticalMessages]`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L239)

(with the comment of the run above)

### node `MOD_SETTINGS[parallax]/SETTING[cachedColliderCount]`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L247)

(with the comment of the run above)

### node `MOD_SETTINGS[parallax]/REQUIRES`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L263)

What Parallax needs of KSP's settings while it is installed. Its
ConfigLoader.CheckSettings (installed DLL, decompiled) shows an error popup
unless the terrain detail preset is the list's last. It warns in a popup
above 256 for the reflections. Its installation instructions, steps 10 and 11,
ask for the highest terrain detail and reflections "Minimum (NOT off!)". It
removes KSP's scatter on Eeloo only and never reads PLANET\_SCATTER: elsewhere
both are drawn.

### node `MOD_SETTINGS[parallax]/REQUIRES(#2)`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L270)

(with the comment of the run above)

### node `MOD_SETTINGS[parallax]/REQUIRES(#3)`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L277)

(with the comment of the run above)

### node `MOD_SETTINGS[parallax]/REQUIRES(#4)`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L283)

(with the comment of the run above)

### node `MOD_SETTINGS[parallax]/PROFILE[low]`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L292)

What each graphics profile sets over the defaults: quality settings only. High
is the defaults; a block for it names only what High raises beyond them.

### node `MOD_SETTINGS[parallax]/PROFILE[medium]`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L304)

(with the comment of the run above)

### node `MOD_SETTINGS[parallax]/PROFILE[ultra]`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L314)

(with the comment of the run above)

### node `MOD_SETTINGS[parallax]/PROFILE[max]`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/Parallax.cfg#L324)

(with the comment of the run above)

