# src/Shared/IconSprites.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/IconSprites.cs)

### class `ReDefinition.Shared.IconSprites`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/IconSprites.cs#L8)

Sprites of whole textures from GameData, by their GameDatabase path, made
once and kept: the textures stay loaded for the whole game.

### field `ReDefinition.Shared.IconSprites.sprites`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/IconSprites.cs#L11)

The sprites made so far by path; a null entry, where no texture was found, is looked up again.

### method `ReDefinition.Shared.IconSprites.Load(string)`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/IconSprites.cs#L14)

Null where GameDatabase has no texture under `path`.

