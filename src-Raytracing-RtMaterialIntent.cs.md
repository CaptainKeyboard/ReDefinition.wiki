# src/Raytracing/RtMaterialIntent.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs)

## struct `ReDefinition.Raytracing.RtMaterialIntent`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L15)

How a material's shine is meant, by its shader's family and its own values, for the
surfaces the raytracing writes back into Unity's G-buffer (RtCommon.hlsli,
SurfaceIntent). Deferred gives every KSP shader a shine by one formula, diffuse-only
ones and the space centre's ground included. What each shader draws without Deferred
was read from KSP's compiled shaders and Deferred's replacements (2026-10-05). Of tells
the families apart, and the constants below carry the numbers of the legacy and Parallax ones.
Unity's physically based shaders and every other one keep the G-buffer's own.

### field `ReDefinition.Raytracing.RtMaterialIntent.Mode`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L18)

How the shine is meant (RtNative's Surface constants).

### field `ReDefinition.Raytracing.RtMaterialIntent.Specular`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L20)

The specular colour and smoothness the hits take where Mode is not Keep.

### field `ReDefinition.Raytracing.RtMaterialIntent.Smoothness`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtMaterialIntent.GlossDivisor`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L23)

For the legacy families, what the G-buffer's smoothness is divided by for the gloss.

### field `ReDefinition.Raytracing.RtMaterialIntent.GlossMean`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L27)

The gloss where no G-buffer gives it. For the ground it says whether the ground is drawn as Parallax's
terrain already (Scenery/KscGround). The raytracing then does not lift or shade it to the terrain's look
(RtCommon.hlsli, MeadowShade, LawnOcclusion). The ground's shine does not use the gloss.

### constant `ReDefinition.Raytracing.RtMaterialIntent.LegacyShininessPower`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L35)

The power of \_Shininess in the divisor that gives the gloss back from Deferred's smoothness. KSP's legacy
specular shaders are Blinn-Phong: \_SpecColor times the gloss in the main texture's alpha times
(N.H)^(128 \_Shininess). The roughness comes from the exponent n as Unity relates them
(UnityStandardBRDF.cginc: n = 2 / m^2 - 2). The specular colour is as bright as the highlight:
8 c / (n + 2) times the gloss, which Deferred's smoothness gives back divided by \_Shininess^0.215 sqrt(|c|)
(LegacyToStandard.cginc). Unity's own legacy specular shaders write c gloss / pi as their specular colour instead.

### constant `ReDefinition.Raytracing.RtMaterialIntent.DefaultShininess`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L39)

Unity's defaults, left on most of the space centre's specular materials. The space centre's buildings with
Unity's untouched defaults (\_Shininess 0.078, \_SpecColor 0.5) are matt (the player, 2026-10-05: buildings
matt rather than shiny), and its concrete by its materials' names (ConcreteNames).

### constant `ReDefinition.Raytracing.RtMaterialIntent.DefaultSpecular`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L40)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtMaterialIntent.ParallaxGlossDivisor`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L44)

Parallax's G-buffer smoothness per unit of gloss (measured from its deferred pass). Parallax's terrain has
its own Blinn-Phong, \_SpecularIntensity at \_SpecularPower, the gloss in its colour's alpha, which its
G-buffer's smoothness gives back over this value.

### constant `ReDefinition.Raytracing.RtMaterialIntent.MeanGloss`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L46)

The gloss a hit without a G-buffer takes for the legacy families.

### constant `ReDefinition.Raytracing.RtMaterialIntent.LawnGloss`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L52)

The gloss of Parallax's terrain beside the space centre's lawn, which the lawn takes (Ground).
The terrain's F0 there is 0.020 to 0.022 at its intensity 0.12, from six views in the evening
(2026-10-25, tools/surface\_sheet.py). Matt as a whole (Dry), the lawn is darker than the terrain at a
glancing view: at the launch pad a dark strip where they meet (measured 2026-10-19: 66 against 100 with
the rays).

### field `ReDefinition.Raytracing.RtMaterialIntent.Unknown`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L55)

The shaders already logged as taken as drawn, so that each is logged once.

### field `ReDefinition.Raytracing.RtMaterialIntent.meant`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L62)

Materials whose values are set for Deferred's G-buffer (EditorHallShine),
with the shine their own values mean. It is not read again from the set ones, as a
highlight's colour and shininess set for Deferred's conversion give another. The
rays take a material's again whenever its texture arrives (RtScene.Deliver), after
the hall's values are set.

### method `ReDefinition.Raytracing.RtMaterialIntent.Hold(Material,RtMaterialIntent)`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L65)

Holds the shine a material's own values mean before they are changed for Deferred (EditorHallShine).

### method `ReDefinition.Raytracing.RtMaterialIntent.Release(Material)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L71)

Drops the shine held for a material, as its own values are put back.

### method `ReDefinition.Raytracing.RtMaterialIntent.Of(Material,bool)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L82)

The material's shine as meant; `scenery` for the space centre and other scenery, whose diffuse and default
specular shaders stay matt where a vessel's part keeps the G-buffer's. Diffuse-only shaders (KSP/Diffuse,
Bumped, the scenery's Diffuse and Bumped, the ground without specular, cut-outs, lightmapped and flag
shaders, Unity's Lambert) have no shine on the scenery; a vessel's parts keep Deferred's. The space
centre's ground (Diffuse Ground KSC and its Specular variant) has Unity's specular setup with
\_SpecularColor as its specular colour, black on every stock material (Ground).

### method `ReDefinition.Raytracing.RtMaterialIntent.Ground(bool)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L156)

The space centre's ground (RT\_SURFACE\_GROUND): its lawn, told apart per pixel by
its drawn colour, shines as Parallax's terrain beside it does, at the terrain's
gloss there (LawnGloss); its tarmac and concrete not at all. With the G-buffer's
shine (0.22 at a smoothness of 0.013, rough and strong) the lawn is lighter than
the terrain towards a low sun (the player, 2026-10-25). Without Parallax the
G-buffer's shine stays, as before. The argument `asTerrain` says the ground is drawn as
Parallax's terrain already (Scenery/KscGround). It goes in GlossMean.

### field `ReDefinition.Raytracing.RtMaterialIntent.homeTerrainRead`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L172)

Parallax's terrain of the home body as its config gives it (ParallaxTerrain, Body, ShaderProperties:
\_SpecularIntensity at \_SpecularPower), the shine the terrain beside the space centre's lawn gets;
false without Parallax.

### field `ReDefinition.Raytracing.RtMaterialIntent.homeTerrainFound`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L173)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtMaterialIntent.homeTerrain`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L174)

(with the comment of the run above)

### property `ReDefinition.Raytracing.RtMaterialIntent.LawnAsTerrain`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L178)

The space centre's lawn shines as the terrain, and the raytracing lifts it to the terrain's albedo
(RtCommon.hlsli, MeadowShade): Parallax's terrain found.

### method `ReDefinition.Raytracing.RtMaterialIntent.HomeTerrain(RtMaterialIntent)`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L188)

The home body's Parallax terrain shine, read from the config once GameDatabase is there; false without it.

### method `ReDefinition.Raytracing.RtMaterialIntent.Dry`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L214)

No shine at all (RT\_SURFACE\_DRY).

### method `ReDefinition.Raytracing.RtMaterialIntent.Legacy(Color,float,float,uint)`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L221)

A Blinn-Phong highlight of colour `specular` at exponent `exponent` as a shine: the roughness Unity relates to
the exponent, the colour as bright as the highlight, the gloss read from the G-buffer by `divisor`.

### field `ReDefinition.Raytracing.RtMaterialIntent.ConcreteNames`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L240)

The space centre's concrete, which KSP gives a highlight (the launch pad's
kap\_pad\_launchPad\_mat, \_SpecColor 0.28, \_Shininess 0.45; its ramps, floors and
foundations; the shader inventory, 2026-10-05). It is matt (the player: the pad must not
shine). Its metal (tanks, the water tower, pipes, steel beams) keeps its shine.

### method `ReDefinition.Raytracing.RtMaterialIntent.Concrete(string)`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L243)

Whether a material's name is one of the space centre's concrete ones (ConcreteNames), steel excepted.

### method `ReDefinition.Raytracing.RtMaterialIntent.Max(Color)`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterialIntent.cs#L252)

The colour's brightest channel.

