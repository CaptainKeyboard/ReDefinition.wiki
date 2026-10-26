# src/Raytracing/RtTerrainColour.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtTerrainColour.cs)

## class `ReDefinition.Raytracing.RtTerrainColour`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtTerrainColour.cs#L19)

The ground's colour as Parallax's terrain shaders give it, for the rays. With its
influence map (INFLUENCE\_MAPPING, always in KSCTerrain.shader) a band's colour is
lerp(vertexColour \* (luminance(texture) + 0.5), texture, influence)
(ParallaxUtils.cginc, BIPLANAR\_TEXTURE\_SET). That is the planet's colour map, carried in
the vertex colours, shaded by the texture's brightness, with the texture's own colour
only where the influence map says. Kerbin's influence averages 0.09 to 0.13, and
its grass texture is a bright yellow green (gamma 0.53, 0.67, 0.04): the texture
alone made the rays' ground far brighter and greener than the drawn one.

Averaged over the texture, with the texture and the influence taken as
independent: albedo = vertexColour \* (L + 0.5) \* (1 - I) + T \* I. T, L and I are
the averages of the band's texture, its luminance and its influence channel, all
in Unity's colour space. KSCTerrain.shader takes \_GrassColor for the vertex colour.

### field `ReDefinition.Raytracing.RtTerrainColour.LowTexId`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtTerrainColour.cs#L22)

The bands' textures, the influence map and the space centre's vertex colour of Parallax's terrain shaders.

### field `ReDefinition.Raytracing.RtTerrainColour.MidTexId`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtTerrainColour.cs#L23)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtTerrainColour.HighTexId`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtTerrainColour.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtTerrainColour.InfluenceId`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtTerrainColour.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtTerrainColour.GrassColorId`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtTerrainColour.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtTerrainColour.averages`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtTerrainColour.cs#L29)

Each texture's average, kept for the textures' lifetime (Average).

### method `ReDefinition.Raytracing.RtTerrainColour.Applies(Material)`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtTerrainColour.cs#L32)

Whether the material is Parallax's terrain with its influence map.

### method `ReDefinition.Raytracing.RtTerrainColour.Of(Material,Color,float)`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtTerrainColour.cs#L40)

The colour in Unity's colour space and the vertex colour's factor (0 where the
vertex colour is the material's \_GrassColor, already in the colour).

### method `ReDefinition.Raytracing.RtTerrainColour.Meadow(Material,Color)`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtTerrainColour.cs#L74)

The space centre's lawn as drawn as Parallax's meadow (Scenery/KscGround, ReDefinitionKscGround.shader).
It takes the meadow band's texture and the influence map's green channel of Parallax's terrain material,
and the terrain's vertex colour under the space centre. It returns the diffuse colour after the shine's
share.

### method `ReDefinition.Raytracing.RtTerrainColour.Band(Material)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtTerrainColour.cs#L91)

The band the material draws: its keyword (PARALLAX\_SINGLE\_LOW to PARALLAX\_FULL,
TerrainShaderQuadData.cs), the lowest one used; KSCTerrain's has the low one only.
0 low, 1 mid, 2 high; the influence map's red, green and blue.

### method `ReDefinition.Raytracing.RtTerrainColour.Average(Texture)`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtTerrainColour.cs#L101)

A texture's average in Unity's colour space, once: rendered down to 16 by 16
into a linear target, which keeps the values the shaders work with, and read.

