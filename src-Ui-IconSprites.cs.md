# src/Ui/IconSprites.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/IconSprites.cs)

## class `ReDefinition.Ui.IconSprites`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/IconSprites.cs#L8)

Sprites of whole textures from GameData, by their GameDatabase path, made
once and kept: the textures stay loaded for the whole game.

### field `ReDefinition.Ui.IconSprites.sprites`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/IconSprites.cs#L11)

The sprites made so far by path; a null entry, where no texture was found, is looked up again.

### method `ReDefinition.Ui.IconSprites.Load(string)`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Ui/IconSprites.cs#L14)

Null where GameDatabase has no texture under `path`.

