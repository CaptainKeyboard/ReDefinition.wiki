# src/Shared

- [src/Shared/CameraCuts.cs](src-Shared-CameraCuts.cs) -- Jump cuts of KSP's flight camera, found by comparing the camera's state with the previous look.
- [src/Shared/HistoryResets.cs](src-Shared-HistoryResets.cs) -- Which frames reset the temporal history, and for whom (SharedFrame).
- [src/Shared/HookList.cs](src-Shared-HookList.cs) -- Handlers other mods register with ReDefinition.Api.
- [src/Shared/IconSprites.cs](src-Shared-IconSprites.cs) -- Sprites of whole textures from GameData, by their GameDatabase path, made once and kept: the textures stay loaded for the whole game.
- [src/Shared/SharedFrame.cs](src-Shared-SharedFrame.cs) -- The frame's state every mod may read and add to (ReDefinition.Api), set once per frame before its first scene camera culls: whether the upscaler and frame generation run, the render and display size, the jitter, the history reset and the floating origin's shifts, as properties and as shader globals.
- [src/Shared/TexturePixels.cs](src-Shared-TexturePixels.cs) -- Pixels of textures that need not be readable, read back through a render texture.
