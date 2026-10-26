# src/Raytracing/Ksp/SeaHighlights.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs)

### class `ReDefinition.Raytracing.SeaHighlights`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L22)

The sun's own glint on the sea, where the raytraced reflections do not carry it:
Scatterer's (OceanNode.InitOceanMaterial sets it on the material once from the
node's sunReflectionStrength; ForeignAssumptions.ScattererOceanSun) at the player's
percentage (Sun reflection), and none while the ocean takes the raytraced
reflections, which carry the sun's path themselves -- with both, a flat round glint
at the horizon lay over the path (the player, 2026-10-03). KSP's own sea, without
Scatterer, the same: its shader's highlight (\_SpecColor) off while the raytracing
traces that sea's reflections, as water with the sun's disc (RtCamera.StockSeaTraced;
RtCommon.hlsli, IsStockWater), its colour put back otherwise. The materials are set
again every second; the seas themselves are looked for again every RescanSeconds
and when the main body changes, as they are made anew with a scene or a planet. The
node's own value, its configuration's, stays as it is, so 100 % is Scatterer's.

### constant `ReDefinition.Raytracing.SeaHighlights.Property`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L26)

Scatterer's glint property and how often the seas are looked for again; the shaders' properties set.

### constant `ReDefinition.Raytracing.SeaHighlights.RescanSeconds`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Raytracing.SeaHighlights.PropertyId`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Raytracing.SeaHighlights.SpecColorId`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L29)

(with the comment of the run above)

### field `ReDefinition.Raytracing.SeaHighlights.node`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L32)

Scatterer's OceanNode type, its material and strength fields, and the nodes found.

### field `ReDefinition.Raytracing.SeaHighlights.nodeMaterial, nodeStrength`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Raytracing.SeaHighlights.nodes`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Raytracing.SeaHighlights.stockSeas`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L36)

KSP's sea materials, and those whose highlight is off with their own colour.

### field `ReDefinition.Raytracing.SeaHighlights.stockSpecular`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Raytracing.SeaHighlights.rescanAt`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Raytracing.SeaHighlights.scannedBody`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Raytracing.SeaHighlights.reported`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L40)

(with the comment of the run above)

### method `ReDefinition.Raytracing.SeaHighlights.Start`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L44)

Reads Scatterer's ocean members where its code is the one checked, then every second: the seas looked for
again when due, the glint and the stock highlight set; stops for the scene after a failure.

### method `ReDefinition.Raytracing.SeaHighlights.OnDestroy`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L72)

KSP's sea gets its highlight back as the scene goes.

### method `ReDefinition.Raytracing.SeaHighlights.Rescan`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L78)

Looks for Scatterer's ocean nodes and KSP's sea materials anew.

### method `ReDefinition.Raytracing.SeaHighlights.AddStockSea(Material)`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L100)

A material of KSP's sea shader with a highlight colour, kept once.

### method `ReDefinition.Raytracing.SeaHighlights.SetScattererGlint`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L109)

Scatterer's glint on each ocean node's material: its configured strength at the player's percentage, none
while the ocean takes the raytraced reflections.

### method `ReDefinition.Raytracing.SeaHighlights.StockSea(bool)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/SeaHighlights.cs#L129)

KSP's sea shader's highlight off (`off`) or back as it was.

