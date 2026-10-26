# GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg)

## config `GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L1)

ReDefinition's graphics profiles: Low, Medium, High, Ultra, Max.

A profile sets quality, never a mod's taste. For ReDefinition's own part it sets the
upscaler, frame generation, the low latency mode and raytracing, by the class of
graphics card where that differs ("value (Class Class), value"). It sets Auto where the
right value is the card's and the screen's. It starts from the defaults of the
installed builds; what it sets over them for a mod stands in that mod's
registration, in PROFILE blocks (GameData/ReDefinition/Mods, or the mod's own
folder). High is the defaults. What an installed mod requires counts over every
profile. Here stand what the chooser shows, and the values of ReDefinition's own
modules.

No graphics card is named: which tier a card holds has not been measured. A tier
says what it sets; the player tries one and takes the tier below it if the frame
rate does not hold.

A visual pack adds a profile here and PROFILE blocks of its name to the mods it covers.
It can also change a mod's values for a profile in the mod's registration:
@MOD\_SETTINGS[parallax]:NEEDS[ReDefinition] { @PROFILE[medium]:HAS[~build[]] { @densityMultiplier = 0.9 } }

### node `GRAPHICS_PROFILE[low]`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L23)

The lowest tier: every installed visual mod on, at its authors' lowest useful levels.
What it sets for a mod stands in that mod's PROFILE blocks, the values of ReDefinition's own modules below.

### node `GRAPHICS_PROFILE[low]/MODULE[upscaler]`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L34)

ReDefinition's own modules at this tier, a MODULE each, named as OurModules names them;
each key is one of that module's graphics settings, with a value per class of card
where it differs (ModuleProfiles.Values).

### node `GRAPHICS_PROFILE[low]/MODULE[frameGeneration]`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L43)

(with the comment of the run above)

### node `GRAPHICS_PROFILE[low]/MODULE[latency]`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L49)

(with the comment of the run above)

### node `GRAPHICS_PROFILE[low]/MODULE[raytracing]`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L55)

(with the comment of the run above)

### node `GRAPHICS_PROFILE[medium]`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L64)

Medium: Scatterer's ocean with less wave detail and without screen-space reflections, no cloud light shafts, clouds at x12, half the tessellation and three-quarter scatter; everything else at its authors' defaults. The upscaler renders about 960 lines high; frame generation, no raytracing.

### node `GRAPHICS_PROFILE[medium]/MODULE[upscaler]`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L75)

ReDefinition's own modules at this tier, a MODULE each, named as OurModules names them;
each key is one of that module's graphics settings, with a value per class of card
where it differs (ModuleProfiles.Values).

### node `GRAPHICS_PROFILE[medium]/MODULE[frameGeneration]`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L84)

(with the comment of the run above)

### node `GRAPHICS_PROFILE[medium]/MODULE[latency]`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L91)

(with the comment of the run above)

### node `GRAPHICS_PROFILE[medium]/MODULE[raytracing]`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L97)

(with the comment of the run above)

### node `GRAPHICS_PROFILE[high]`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L108)

The default tier: every mod as its authors ship it, and KSP's own settings raised where its defaults are lower than
the mods ask for. The values of ReDefinition's own modules stand below.

### node `GRAPHICS_PROFILE[high]/MODULE[upscaler]`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L119)

ReDefinition's own modules at this tier, a MODULE each, named as OurModules names them;
each key is one of that module's graphics settings, with a value per class of card
where it differs (ModuleProfiles.Values).

### node `GRAPHICS_PROFILE[high]/MODULE[frameGeneration]`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L128)

(with the comment of the run above)

### node `GRAPHICS_PROFILE[high]/MODULE[latency]`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L135)

(with the comment of the run above)

### node `GRAPHICS_PROFILE[high]/MODULE[raytracing]`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L141)

(with the comment of the run above)

### node `GRAPHICS_PROFILE[ultra]`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L152)

The tier above High: it raises Scatterer's terrain shadows to 25 km and takes DLSS's sharpest model.
What it sets for a mod stands in that mod's PROFILE blocks, the values of ReDefinition's own modules below.

### node `GRAPHICS_PROFILE[ultra]/MODULE[upscaler]`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L163)

ReDefinition's own modules at this tier, a MODULE each, named as OurModules names them;
each key is one of that module's graphics settings, with a value per class of card
where it differs (ModuleProfiles.Values).

### node `GRAPHICS_PROFILE[ultra]/MODULE[frameGeneration]`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L172)

(with the comment of the run above)

### node `GRAPHICS_PROFILE[ultra]/MODULE[latency]`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L179)

(with the comment of the run above)

### node `GRAPHICS_PROFILE[ultra]/MODULE[raytracing]`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L185)

(with the comment of the run above)

### node `GRAPHICS_PROFILE[max]`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L194)

Max: Scatterer's "Very High" preset -- terrain shadows to 50 km at 8192 -- clouds at x4, the finest tessellation, double scatter density, the most part-light shadow detail, distant vessels all drawn and kept, and DLSS's sharpest model. The upscaler renders at full resolution; frame generation and the fullest raytracing.

### node `GRAPHICS_PROFILE[max]/MODULE[upscaler]`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L205)

ReDefinition's own modules at this tier, a MODULE each, named as OurModules names them;
each key is one of that module's graphics settings, with a value per class of card
where it differs (ModuleProfiles.Values).

### node `GRAPHICS_PROFILE[max]/MODULE[frameGeneration]`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L214)

(with the comment of the run above)

### node `GRAPHICS_PROFILE[max]/MODULE[latency]`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L221)

(with the comment of the run above)

### node `GRAPHICS_PROFILE[max]/MODULE[raytracing]`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Profiles/ReDefinition-Profiles.cfg#L227)

(with the comment of the run above)

