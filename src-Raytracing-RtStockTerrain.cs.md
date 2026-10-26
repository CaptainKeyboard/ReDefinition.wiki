# src/Raytracing/RtStockTerrain.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs)

### class `ReDefinition.Raytracing.RtStockTerrain`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L36)

The ground's colour as KSP's own terrain shaders give it (Terrain/PQS/\*), for the
rays, worked out per vertex and handed over as the vertex colours, with the
material's albedo black and its vertex factor 1 (RtScene). Read from KSP 1.12.5's
compiled shaders (their glcore programs, which keep the uniforms' names):

Every PQS shader first turns the planet's colour (the vertex colour) by
s = lum + \_saturation \* (c - lum), lum = dot(c, (0.299, 0.587, 0.114))
v = \_contrast \* (s - t) + t,       t = \_tintColor.rgb \* \_tintColor.a
then:
- Texture Array 1-4 Blend (Kerbin at the highest terrain quality): up to four
layers of \_AtlasTex, their indices and strengths packed into uv3 (x: indices,
five bits each, the first from 32768 up; y: strengths, the first in units of
40000 / 200, the next two in units of 200 and 1 times 0.01, the last the rest),
col = lerp(v, v \* atlas, \_ColorLerpModifier);
- Triplanar Zoom Rotation and Main Shader - Triplanar Zoom Rotation: \_lowTex,
\_midTex and \_highTex by the vertex colour's alpha (smoothstep between \_lowStart
and \_lowEnd, \_highStart and \_highEnd), col = v \* tex;
- Main - Optimised and Main Shader: the same bands, col = lerp(v, v \* tex, \_powerNear);
and towards \_steepTex by saturate(uv2.y \* \_steepPower), finally times
\_albedoBrightness where the shader has it. The standard-specular ones (those with
\_specularColor) write their diffuse colour times 1 - max(specular), as Unity's
standard shading does. The textures are taken as their averages; the steep
texture's fade with distance (from 10 km on) is left out.

The space centre's ground (KSP/Scenery/Diffuse Ground KSC and its variants) has no
vertex colour: grass, \_NearGrassTexture times \_GrassColor, and \_TarmacTexture at
uv0, mixed by \_BlendMaskTexture's red at uv1 (both with their \_ST). Per vertex here:
the averages mixed by the mask at the vertex, so paths narrower than the mesh's
spacing blur into the grass. Drawn as Parallax's terrain (Scenery/KscGround), its
grass is the meadow's mean colour there.

### field `ReDefinition.Raytracing.RtStockTerrain.AtlasId`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L39)

The PQS shaders' atlas, band and steep textures.

### field `ReDefinition.Raytracing.RtStockTerrain.LowTexId`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtStockTerrain.MidTexId`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtStockTerrain.HighTexId`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtStockTerrain.SteepTexId`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtStockTerrain.averages`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L46)

The textures' averages per layer, and buffers for the meshes' uv2 (steepness) and uv3 (atlas layers).

### field `ReDefinition.Raytracing.RtStockTerrain.uv2`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtStockTerrain.uv3`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtStockTerrain.BlendMaskId`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L51)

The space centre ground's blend mask, the size it is read at, the masks read by texture, and the uv1 buffer.

### constant `ReDefinition.Raytracing.RtStockTerrain.MaskSize`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtStockTerrain.masks`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtStockTerrain.uv1`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L54)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtStockTerrain.Applies(Material)`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L57)

Whether the material is one of KSP's terrain shaders this knows.

### method `ReDefinition.Raytracing.RtStockTerrain.Pqs(Material)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L64)

KSP's PQS terrain shaders, with an atlas or the three bands.

### method `ReDefinition.Raytracing.RtStockTerrain.Ksc(Material)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L71)

KSP's space centre ground shaders, or one drawn as Parallax's terrain, with their blend mask.

### method `ReDefinition.Raytracing.RtStockTerrain.Colours(Mesh,Material)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L80)

The mesh's colours as the material draws its ground, or null where it is none of
these shaders.

### method `ReDefinition.Raytracing.RtStockTerrain.KscColours(Mesh,Material)`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L150)

The space centre's ground per vertex: grass and tarmac averages mixed by the blend mask at the vertex's uv1.

### method `ReDefinition.Raytracing.RtStockTerrain.Mask(Texture)`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L174)

The mask's pixels at MaskSize, once per texture.

### method `ReDefinition.Raytracing.RtStockTerrain.Sample(Color[],Vector2)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L200)

Bilinear, wrapping, as the shader's sampler (rows from the bottom, as ReadPixels).

### method `ReDefinition.Raytracing.RtStockTerrain.Pixel(Color[],int,int)`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L211)

The mask's pixel at x, y, wrapped into the mask.

### method `ReDefinition.Raytracing.RtStockTerrain.AtlasAt(Texture,Vector2)`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L219)

The atlas's colour at a vertex: its layers' averages by the strengths packed in uv3.

### method `ReDefinition.Raytracing.RtStockTerrain.Byte(float)`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L237)

A colour channel from 0 to 1 as a byte, rounded and clamped.

### method `ReDefinition.Raytracing.RtStockTerrain.Get(Material,string,float)`

[line 243](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L243)

The material's float `name`, or `otherwise` where its shader has none.

### method `ReDefinition.Raytracing.RtStockTerrain.Average(Texture)`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L249)

A texture's average in Unity's colour space (Layer), white for none.

### method `ReDefinition.Raytracing.RtStockTerrain.Layer(Texture,int)`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtStockTerrain.cs#L257)

A texture's (or an array's layer's) average in Unity's colour space, once per
texture: each layer rendered down to 16 by 16 into a linear target, which keeps
the values the shaders work with, and read.

