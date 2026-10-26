# src/Upscaler/Rig/RenderTextures.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RenderTextures.cs)

## class `ReDefinition.Upscaler.RenderTextures`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RenderTextures.cs#L8)

The render textures of the upscaler and the passes around it: made, checked
and released.

### method `ReDefinition.Upscaler.RenderTextures.Release(RenderTexture)`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RenderTextures.cs#L11)

Releases and destroys `texture` and clears the reference; nothing where it is null.

### method `ReDefinition.Upscaler.RenderTextures.Ensure(RenderTexture,Vector2Int,RenderTextureFormat,string,bool)`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RenderTextures.cs#L21)

`texture` at `size` and `format`, made anew where it is not; false where it
could not be made. `created` where it was made now.

### method `ReDefinition.Upscaler.RenderTextures.Made(RenderTexture)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RenderTextures.cs#L47)

Unity's Create() answers true even where Direct3D could not make the
texture: it writes "D3D11: Failed to create RenderTexture ... 0x8007000e"
into the log and carries on. Measured in the game on 2026-09-20: the rig
was set up on textures that were never made, the cameras were redirected
into them, and the player got a black screen until the upscaler was
switched off and on. The native handle is what says a texture is there.

### method `ReDefinition.Upscaler.RenderTextures.Created(RenderTexture)`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RenderTextures.cs#L55)

Made and not lost since (IsCreated).

### method `ReDefinition.Upscaler.RenderTextures.Native(RenderTexture)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/RenderTextures.cs#L61)

With a native handle: the graphics API holds the texture.

