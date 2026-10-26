# src/Shared/TexturePixels.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/TexturePixels.cs)

### class `ReDefinition.Shared.TexturePixels`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/TexturePixels.cs#L11)

Pixels of textures that need not be readable, read back through a render
texture.

### method `ReDefinition.Shared.TexturePixels.OfSprite(Sprite,int,int)`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/TexturePixels.cs#L22)

A sprite's pixels, row by row from the bottom, or null where it cannot be
read. The texture is copied through a render texture, since a theme's
textures need not be readable. Where the graphics API counts a render
texture's rows from the top (Direct3D, SystemInfo.graphicsUVStartsAtTop),
the sprite's area lies mirrored in the copy, its rows still read from the
bottom: read from ZTheme's bottomBar\_plain.png (the sprite is the whole
texture; its top row, which ends 5 pixels short of the right edge, came
last only unturned) and FlightButtonNextMorning.png (the sun's rows from
0.04 to 1.00 of the sprite, as the file has them).

### method `ReDefinition.Shared.TexturePixels.OfSpriteAsync(Sprite,Action<Color32[],int,int>)`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/TexturePixels.cs#L58)

The same as OfSprite, without waiting for the GPU: only the sprite's area is
copied, and read back a few frames later (AsyncGPUReadback), for a coroutine to
step through; done gets the pixels or null. OfSprite copies the whole texture
and waits for the GPU to finish all it was given before: for the vertical speed
gauge's picture at a flight's start, 621 ms of the main thread in one frame
(the perf monitor).

### method `ReDefinition.Shared.TexturePixels.Of(Texture)`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/TexturePixels.cs#L91)

A whole texture's pixels, row by row from the bottom; null for none.

### method `ReDefinition.Shared.TexturePixels.Read(Texture,int,Vector2Int)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/TexturePixels.cs#L102)

A texture's pixels at most `largest` on a side, row by row from the bottom, as its
texture coordinates run; null for none.

### method `ReDefinition.Shared.TexturePixels.ReadableCopy(Texture)`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/TexturePixels.cs#L130)

A readable copy of the texture, through a render texture.

