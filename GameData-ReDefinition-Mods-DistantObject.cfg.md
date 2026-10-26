# GameData/ReDefinition/Mods/DistantObject.cfg

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg)

## config `GameData/ReDefinition/Mods/DistantObject.cfg`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L1)

Distant Object Enhancement /L (SKL 1.0 or GPL-2.0): its settings as ReDefinition
bundles them. Kept per save by the mod: a choice here is for the game, set into
every save as it loads. Committing its switches, its window's copy of the
settings, its fonts and its hooks are its behaviour's.

Its window opens from here through Advanced, for what the settings window does
not show: the flares' look, the sky darkening's values, the names' size and font.
Its debug mode and toolbar switches are bundled for the reset only. What
useToolbar asks for, a button on Blizzy's toolbar, stays there as every mod's
does; its launcher button, where it has one, is hidden. Left out: the situations
its flares show in, a list its Load never reads back.

The format: docs/modders/registering-a-mod.md in ReDefinition's repository.

### node `MOD_SETTINGS[distantobject]`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L15)

(documented at its other declaration)

### node `MOD_SETTINGS[distantobject]/SETTING[flaresEnabled]`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L31)

Flares for planets and vessels: Planets and vessels too far away to see show as points of light. Cheap: a sprite for each.

### node `MOD_SETTINGS[distantobject]/SETTING[flareBrightness]`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L44)

Flare brightness: How bright the flares of planets and vessels shine.

### node `MOD_SETTINGS[distantobject]/SETTING[flareSize]`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L57)

Flare size: How large the flares are drawn.

### node `MOD_SETTINGS[distantobject]/SETTING[showNames]`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L70)

Names on flares: Pointing at a flare shows the name of its planet or vessel. Not in the map view, and only with the flares on.

### node `MOD_SETTINGS[distantobject]/SETTING[ignoreDebrisFlare]`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L83)

No flares for debris: Debris gets no flare of its own.

### node `MOD_SETTINGS[distantobject]/SETTING[debrisBrightness]`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L93)

Debris flare brightness: How bright the flares of debris shine, as a share of other vessels' flares.

### node `MOD_SETTINGS[distantobject]/SETTING[flareSaturation]`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L106)

Flare colour: How much of its planet's colour a flare shows: 0 is white, 1 its full colour.

### node `MOD_SETTINGS[distantobject]/SETTING[textSize]`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L119)

Name size: How large the name shown on pointing at a flare is, before KSP's UI scale.

### node `MOD_SETTINGS[distantobject]/SETTING[fontName]`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L131)

Name font: The font of the name shown on pointing at a flare, among the fonts KSP has loaded.

### node `MOD_SETTINGS[distantobject]/SETTING[renderVessels]`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L139)

Draw distant vessels: Vessels beyond physics range but within reach are drawn as their full models. By default the targeted one only; Ultra and Max, or Distant Object's own window, draw all of them, at a cost that grows with their number.

### node `MOD_SETTINGS[distantobject]/SETTING[renderMode]`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L151)

Distant vessels drawn: Target only draws just the vessel you target; All draws every vessel in range; All, kept also takes a vessel up for drawing the moment it leaves physics range.

### node `MOD_SETTINGS[distantobject]/SETTING[maxDistance]`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L163)

Distant vessel range: How far out distant vessels are drawn, in metres -- up to Distant Object's own limit of 750 km.

### node `MOD_SETTINGS[distantobject]/SETTING[ignoreDebris]`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L176)

Leave out debris: Where all distant vessels are drawn, debris is left out -- usually most of what is in orbit. A targeted piece is still drawn, and debris keeps its flare.

### node `MOD_SETTINGS[distantobject]/SETTING[changeSkybox]`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L186)

Darken the sky near bright bodies: The stars fade while a bright planet or the sun is in view, as a camera's exposure would.

### node `MOD_SETTINGS[distantobject]/SETTING[maxBrightness]`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L196)

Sky brightness: How bright the stars in the sky are at most.

### node `MOD_SETTINGS[distantobject]/SETTING[minimumSignificantBodySize]`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L212)

As CommonUtils uses them: angular sizes are a body's apparent radius in
degrees; the angle is the one between the sun and the camera, seen from the
planet. Ranges as its own window's.

### node `MOD_SETTINGS[distantobject]/SETTING[referenceBodySize]`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L225)

Sky darkening: size for full effect: How large a planet must look, in degrees, to darken the sky fully. A smaller one darkens it less.

### node `MOD_SETTINGS[distantobject]/SETTING[minimumTargetRelativeAngle]`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L238)

Sky darkening: lit side angle: The angle between the sun and you, seen from a planet, up to which it darkens the sky, in degrees. Seen fully lit it darkens it most; from further round its night side, not at all.

### node `MOD_SETTINGS[distantobject]/SETTING[debugMode]`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L254)

For the reset, not shown: its debug and toolbar switches, which its Load reads
beside the groups.

### node `MOD_SETTINGS[distantobject]/SETTING[useToolbar]`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L261)

(with the comment of the run above)

### node `MOD_SETTINGS[distantobject]/SETTING[useAppLauncher]`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L267)

(with the comment of the run above)

### node `MOD_SETTINGS[distantobject]/SETTING[onlyInSpaceCenter]`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L273)

(with the comment of the run above)

### node `MOD_SETTINGS[distantobject]/PROFILE[ultra]`

[line 284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L284)

What each graphics profile sets over the defaults: quality settings only. High
is the defaults; a block for it names only what High raises beyond them. No tier
switches the distant vessels off: by default Distant Object draws the targeted
one only (VesselDraw, renderMode 0).

### node `MOD_SETTINGS[distantobject]/PROFILE[max]`

[line 289](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Mods/DistantObject.cfg#L289)

(with the comment of the run above)

