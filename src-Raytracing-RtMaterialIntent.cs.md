# src/Raytracing/RtMaterialIntent.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs)

### struct `ReDefinition.Raytracing.RtMaterialIntent`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L31)

How a material's shine is meant, by its shader's family and its own values, for the
surfaces the raytracing writes back into Unity's G-buffer (RtCommon.hlsli,
SurfaceIntent). Deferred gives every KSP shader a shine by one formula, diffuse-only
ones and the space centre's ground included; what each shader draws without Deferred
was read from KSP's compiled shaders and Deferred's replacements (2026-10-05):

\* Diffuse-only shaders (KSP/Diffuse, Bumped, the scenery's Diffuse and Bumped, the
ground without specular, cut-outs, lightmapped and flag shaders, Unity's Lambert):
no shine on the scenery; a vessel's parts keep Deferred's.
\* KSP's legacy specular shaders: Blinn-Phong, \_SpecColor times the gloss in the main
texture's alpha times (N.H)^(128 \_Shininess). Its roughness from the exponent n as
Unity relates them (UnityStandardBRDF.cginc: n = 2 / m^2 - 2), its specular colour as
bright as the highlight: 8 c / (n + 2) times the gloss, which Deferred's smoothness
gives back divided by \_Shininess^0.215 sqrt(|c|) (LegacyToStandard.cginc). Unity's
own legacy specular shaders write c gloss / pi as their specular colour instead.
The space centre's buildings with Unity's untouched defaults (\_Shininess 0.078,
\_SpecColor 0.5) as matt (the player, 2026-10-05: buildings matt rather than shiny),
and its concrete by its materials' names (Concrete).
\* The space centre's ground (Diffuse Ground KSC and its Specular variant): Unity's
specular setup with \_SpecularColor as its specular colour, black on every stock
material; there its lawn shines as Parallax's terrain beside it, its tarmac not at all (Ground).
\* Parallax's terrain: its own Blinn-Phong, \_SpecularIntensity at \_SpecularPower, the
gloss in its colour's alpha, which its G-buffer's smoothness gives back over 0.644.
\* Unity's physically based shaders and every other one: the G-buffer's own.

### field `ReDefinition.Raytracing.RtMaterialIntent.Mode`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L36)

How the shine is meant (RtNative's Surface constants); the specular colour and smoothness the hits take where it is not
Keep; for the legacy families what the G-buffer's smoothness is divided by for the gloss, and the gloss where
no G-buffer gives it (the ground: whether it is drawn as Parallax's terrain already).

### field `ReDefinition.Raytracing.RtMaterialIntent.Specular`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtMaterialIntent.Smoothness`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtMaterialIntent.GlossDivisor`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtMaterialIntent.GlossMean`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L40)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtMaterialIntent.LegacyShininessPower`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L43)

The power of \_Shininess in the divisor that gives the gloss back from Deferred's smoothness (see above).

### constant `ReDefinition.Raytracing.RtMaterialIntent.DefaultShininess`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L45)

Unity's defaults, left on most of the space centre's specular materials.

### constant `ReDefinition.Raytracing.RtMaterialIntent.DefaultSpecular`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L46)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtMaterialIntent.ParallaxGlossDivisor`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L48)

Parallax's G-buffer smoothness per unit of gloss (measured from its deferred pass).

### constant `ReDefinition.Raytracing.RtMaterialIntent.MeanGloss`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L50)

The gloss a hit without a G-buffer takes for the legacy families.

### constant `ReDefinition.Raytracing.RtMaterialIntent.LawnGloss`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L54)

The gloss of Parallax's terrain beside the space centre's lawn, which the lawn takes (Ground):
the terrain's F0 there 0.020 to 0.022 at its intensity 0.12, from six views in the evening
(2026-10-25, tools/surface\_sheet.py).

### field `ReDefinition.Raytracing.RtMaterialIntent.Unknown`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L57)

The shaders already logged as taken as drawn, so that each is logged once.

### field `ReDefinition.Raytracing.RtMaterialIntent.meant`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L64)

Materials whose values were changed for Deferred's G-buffer (EditorHallShine),
with the shine their own values mean: read again from the changed ones, a
highlight's colour and shininess set for Deferred's conversion give another. The
rays take a material's again whenever its texture arrives (RtScene.Deliver), after
the hall was changed.

### method `ReDefinition.Raytracing.RtMaterialIntent.Hold(Material,RtMaterialIntent)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L67)

Holds the shine a material's own values mean before they are changed for Deferred (EditorHallShine).

### method `ReDefinition.Raytracing.RtMaterialIntent.Release(Material)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L73)

Drops the shine held for a material, as its own values are put back.

### method `ReDefinition.Raytracing.RtMaterialIntent.Of(Material,bool)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L80)

The material's shine as meant; `scenery` for the space centre and other scenery, whose diffuse and default
specular shaders stay matt where a vessel's part keeps the G-buffer's.

### method `ReDefinition.Raytracing.RtMaterialIntent.Ground(bool)`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L158)

The space centre's ground (RT\_SURFACE\_GROUND): its lawn, told apart per pixel by
its drawn colour, shines as Parallax's terrain beside it does, at the terrain's
gloss there (LawnGloss); its tarmac and concrete not at all. Matt as a whole
(Dry), the lawn was darker than the terrain at a glancing view: at the launch
pad a dark strip where they meet (measured 2026-10-19: 66 against 100 with the
rays). With the G-buffer's shine (0.22 at a smoothness of 0.013, rough and
strong) it was lighter than the terrain towards a low sun instead (the player,
2026-10-25). Without Parallax the G-buffer's, as before. `asTerrain`: drawn as
Parallax's terrain already (Scenery/KscGround), which the raytracing then does not
lift or shade to the terrain's look (RtCommon.hlsli, MeadowShade, LawnOcclusion):
in GlossMean, which the ground's shine does not use.

### field `ReDefinition.Raytracing.RtMaterialIntent.homeTerrainRead`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L174)

Parallax's terrain of the home body as its config gives it (ParallaxTerrain, Body, ShaderProperties:
\_SpecularIntensity at \_SpecularPower), the shine the terrain beside the space centre's lawn gets;
false without Parallax.

### field `ReDefinition.Raytracing.RtMaterialIntent.homeTerrainFound`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L175)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtMaterialIntent.homeTerrain`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L176)

(with the comment of the run above)

### property `ReDefinition.Raytracing.RtMaterialIntent.LawnAsTerrain`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L180)

The space centre's lawn shines as the terrain, and the raytracing lifts it to the terrain's albedo
(RtCommon.hlsli, MeadowShade): Parallax's terrain found.

### method `ReDefinition.Raytracing.RtMaterialIntent.HomeTerrain(RtMaterialIntent)`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L190)

The home body's Parallax terrain shine, read from the config once GameDatabase is there; false without it.

### method `ReDefinition.Raytracing.RtMaterialIntent.Dry`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L216)

No shine at all (RT\_SURFACE\_DRY).

### method `ReDefinition.Raytracing.RtMaterialIntent.Legacy(Color,float,float,uint)`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L223)

A Blinn-Phong highlight of colour `specular` at exponent `exponent` as a shine: the roughness Unity relates to
the exponent, the colour as bright as the highlight, the gloss read from the G-buffer by `divisor`.

### field `ReDefinition.Raytracing.RtMaterialIntent.ConcreteNames`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L242)

The space centre's concrete, which KSP gives a highlight (the launch pad's
kap\_pad\_launchPad\_mat, \_SpecColor 0.28, \_Shininess 0.45; its ramps, floors and
foundations; the shader inventory, 2026-10-05): matt (the player: the pad must not
shine). Its metal -- tanks, the water tower, pipes, steel beams -- keeps its shine.

### method `ReDefinition.Raytracing.RtMaterialIntent.Concrete(string)`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L245)

Whether a material's name is one of the space centre's concrete ones (ConcreteNames), steel excepted.

### method `ReDefinition.Raytracing.RtMaterialIntent.Max(Color)`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L254)

The colour's brightest channel.

