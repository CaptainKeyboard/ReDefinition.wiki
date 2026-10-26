# src/Raytracing/RtMaterial.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs)

## struct `ReDefinition.Raytracing.RtMaterial`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L22)

What a ray that hits a surface takes of its material: albedo, specular colour,
smoothness and emission, from the material's properties.

KSP's part shaders are legacy Blinn-Phong ones (\_Shininess, \_SpecColor). The
specular colour is taken over pi as Deferred takes it for its G-buffer (LegacyToStandard.cginc,
Deferred 1.3.5, GPL 3.0). The smoothness is taken as KSP's own shaders give the highlight:
Blinn-Phong's exponent 128 times the shininess, Beckmann's m = sqrt(2 / (n + 2)).
That is how the raytracing takes the G-buffer's smoothness (RtCommon.hlsli, LegacySmoothness), not
Deferred's look, which turns many parts into mirrors.

Unity's standard shaders give the diffuse light less than their albedo, what the
specular colour takes of it (UnityStandardUtils.cginc, Unity's built-in shaders
2019.4). The specular setup gives its albedo times 1 - the specular colour's largest
channel. The metallic setup gives its albedo times 1 - reflectivity, whose dielectric specular
colour is the colour space's (unity\_ColorSpaceDielectricSpec). The rays take the
same, so that the light they bring matches what those shaders add.

### field `ReDefinition.Raytracing.RtMaterial.Albedo`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L26)

The diffuse colour after what the specular takes of it, the specular colour, the smoothness the rays
reflect with, and the light the surface gives off.

### field `ReDefinition.Raytracing.RtMaterial.Specular`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtMaterial.Smoothness`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtMaterial.Emission`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtMaterial.Cutoff`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L31)

The alpha below which the material's texture cuts the surface out, 0 for none.

### method `ReDefinition.Raytracing.RtMaterial.Of(Material)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L34)

The material as a ray takes it; white, a dielectric's specular, smoothness 0.2 where it says nothing.

### field `ReDefinition.Raytracing.RtMaterial.MainTexId`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L96)

The main texture of Unity's and KSP's shaders.

### field `ReDefinition.Raytracing.RtMaterial.LowTexId`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L102)

Parallax's terrain shaders (Parallax.shader, KSCTerrain.shader, Parallax
Continued) have no \_Color or \_MainTex but a texture per altitude band. The
material's keyword says which are used (PARALLAX\_SINGLE\_LOW to
PARALLAX\_FULL, TerrainShaderQuadData.cs). The KSC's has the low one only. The
lowest band used stands for the ground.

### field `ReDefinition.Raytracing.RtMaterial.MidTexId`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L103)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtMaterial.HighTexId`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L104)

(with the comment of the run above)

### enum member `ReDefinition.Raytracing.RtMaterial.TextureKind.None`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L108)

(with the comment of the run above)

### enum member `ReDefinition.Raytracing.RtMaterial.TextureKind.Main`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L108)

(with the comment of the run above)

### enum member `ReDefinition.Raytracing.RtMaterial.TextureKind.LowOnly`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L108)

(with the comment of the run above)

### enum member `ReDefinition.Raytracing.RtMaterial.TextureKind.Bands`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L108)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtMaterial.textureKinds`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L111)

Per shader, where its main texture is: HasProperty is a native call each.

### method `ReDefinition.Raytracing.RtMaterial.MainTexture(Material,bool)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L116)

The texture the rays take for a material's colour. A world-mapped one -- the
terrain shaders tile theirs over world positions (biplanar), not the mesh's UVs
-- is taken as its average colour (worldMapped).

### method `ReDefinition.Raytracing.RtMaterial.Metallic(RtMaterial,float)`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L147)

Unity's metallic setup: the specular from the dielectric's towards the albedo, the albedo times what the
specular leaves (1 - reflectivity).

## enum `ReDefinition.Raytracing.RtMaterial.TextureKind`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtMaterial.cs#L108)

Where a shader keeps its main texture, as MainTexture tells them apart: none, \_MainTex, \_MainTexLow
alone, or all three bands.

