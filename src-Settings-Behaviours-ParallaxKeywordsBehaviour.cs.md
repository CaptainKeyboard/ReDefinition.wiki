# src/Settings/Behaviours/ParallaxKeywordsBehaviour.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxKeywordsBehaviour.cs)

### class `ReDefinition.Settings.Behaviours.ParallaxKeywordsBehaviour`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxKeywordsBehaviour.cs#L20)

Parallax's texture blending and ambient occlusion are shader keywords of
the six terrain materials each body makes once as the game loads
(ParallaxTerrainBody.LoadInitial) and every quad shares. Its window's
change sets them through the quads loaded now (ToolbarMenu
.UpdateTerrainKeywords, over PQSMod\_Parallax.terrainQuadData), and a quad
set up later only switches them on (TerrainShaderQuadData.Initialize): a
material no loaded quad used kept a keyword switched off. Here every body's
six materials take it as well, besides the registration's `after`. The
planets seen from afar take it as Parallax sets them up, at the next start
(ConfigLoader.DetermineScaledKeywordsFromTerrain). Without the members the
setting goes as the registration has it, through the loaded quads.

### field `ReDefinition.Settings.Behaviours.ParallaxKeywordsBehaviour.MaterialFields`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxKeywordsBehaviour.cs#L23)

The fields of a body's ParallaxMaterials that hold its six terrain materials.

### method `ReDefinition.Settings.Behaviours.ParallaxKeywordsBehaviour.Finish(RegisteredMod,BundledSetting,SettingRegistration)`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxKeywordsBehaviour.cs#L29)

Texture blending and ambient occlusion: after a write, the keyword set in every body's materials too.

### method `ReDefinition.Settings.Behaviours.ParallaxKeywordsBehaviour.SetEverywhere(string,bool)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Settings/Behaviours/ParallaxKeywordsBehaviour.cs#L45)

The keyword switched on or off in all six terrain materials of every Parallax body.

