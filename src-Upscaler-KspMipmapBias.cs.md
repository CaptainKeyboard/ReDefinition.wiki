# src/Upscaler/KspMipmapBias.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs)

### class `ReDefinition.Upscaler.KspMipmapBias`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L29)

Applies the mipmap bias only to textures that end up in the upscaled image.

At a lower render resolution Unity picks coarser mipmap levels, and the
upscaler cannot bring back detail those levels lack. A negative bias makes
Unity take finer levels than the render resolution suggests.

A texture gets the bias where it hangs off a renderer on a layer one of the
redirected cameras renders (their culling masks). The bias belongs to the
texture, so where such a texture is used elsewhere as well -- in the UI, say
-- it applies there too; a texture only the UI uses keeps its own.
Texture2DArrays are included: Parallax keeps its terrain textures in them.
Renderers that come later -- a vessel loaded, a part added in the editors --
bring their textures in through Extend.

Parallax draws its scatter without renderers (Graphics.DrawMeshInstancedIndirect),
so its materials are taken from Parallax itself. Its grass and ferns cut their
blades out by the alpha of their texture at the mip level the pixel picks
(InstancedSolid.shader, ALPHA\_CUTOFF), the raytracing by that alpha at full
resolution (RtCommon.hlsli, CandidateCounts). Without the bias, at a lower render
resolution the blades drawn and the blades the rays meet part: the rays from a
drawn blade start inside the clump the rays see, and the sun's shadow and the
diffuse light darkened the grass at the launch pad from 61.6 to 53.6 of 255
between AA only and Ultra Quality, 85.8 to 82.4 without the raytracing.

### field `ReDefinition.Upscaler.KspMipmapBias.touched`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L33)

The textures that carry the bias, the instance IDs of the textures and materials already looked at,
the layers the redirected cameras render, and the bias added to every texture in `touched`.

### field `ReDefinition.Upscaler.KspMipmapBias.seenTextures`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Upscaler.KspMipmapBias.seenMaterials`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Upscaler.KspMipmapBias.cullingMask`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Upscaler.KspMipmapBias.applied`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L37)

(with the comment of the run above)

### property `ReDefinition.Upscaler.KspMipmapBias.TextureCount`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L40)

How many textures carry the bias now.

### method `ReDefinition.Upscaler.KspMipmapBias.SetVisibleLayers(int)`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L44)

The redirected cameras' culling masks combined: a renderer on another layer keeps its textures as
they are.

### method `ReDefinition.Upscaler.KspMipmapBias.ApplyMipmapBias(float)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L50)

Collects the textures of every visible renderer in the scene anew and adds `biasOffset` to each.

### method `ReDefinition.Upscaler.KspMipmapBias.Extend(IList<Renderer>)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L63)

The bias applied to the textures of renderers that were not there at
ApplyMipmapBias; how many textures got it.

### method `ReDefinition.Upscaler.KspMipmapBias.Extend(List<Material>)`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L72)

The same for materials drawn without a renderer.

### method `ReDefinition.Upscaler.KspMipmapBias.BiasAddedSince(int)`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L81)

Gives the textures added to `touched` from index `before` on the bias applied; how many those are.

### method `ReDefinition.Upscaler.KspMipmapBias.UndoMipmapBias`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L88)

Takes the bias off every texture that got it and forgets them.

### method `ReDefinition.Upscaler.KspMipmapBias.Forget`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L110)

Empties the texture list and the sets of what was looked at, without touching any texture's bias.

### method `ReDefinition.Upscaler.KspMipmapBias.Collect`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L118)

Starts the list over from every renderer in the scene.

### method `ReDefinition.Upscaler.KspMipmapBias.Add(Renderer)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L126)

Adds the textures of an enabled, active renderer's materials where a redirected camera sees its layer.

### method `ReDefinition.Upscaler.KspMipmapBias.Add(Material)`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/KspMipmapBias.cs#L140)

Adds the material's mipmapped textures not yet in the list; a material is looked at once.

