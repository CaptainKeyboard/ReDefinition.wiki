# src/Scenery/ParallaxScatterFields.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs)

## class `ReDefinition.Scenery.ParallaxScatterFields`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L21)

Parallax Continued's scatters as ReDefinition reads them, for the space centre's
grass (KscGrass) and the rays (Raytracing.RtKspMods.ParallaxScatter).
It reads ScatterManager.Instance.activeScatterRenderers, and each ScatterRenderer's
planetName, scatter (its scatterName, distributionParams.range and
useCraftPosition), meshLOD0-2, instancedMaterialLOD0-2 and outputLOD0-2 (Parallax
Continued 1.0.0, Scatter
System/ScatterManager.cs, ScatterRenderer.cs, Scatter.cs; public). Read through
compiled getters: a FieldInfo's GetValue costs a reflection call per field, nine
per renderer a frame. Only where they are as checked
(ForeignAssumptions.ParallaxScatters): otherwise Available is false, and both
leave Parallax's scatters out.

### constant `ReDefinition.Scenery.ParallaxScatterFields.ClumpStride`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L26)

One clump in an output buffer: Parallax's TransformData, its objectToWorld
matrix (TransformData.Size, 64 bytes), as the lift (ReDefinitionKscGrass.compute)
and the rays read it.

### constant `ReDefinition.Scenery.ParallaxScatterFields.Members`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L29)

The binding of the instance fields read.

### field `ReDefinition.Scenery.ParallaxScatterFields.looked`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L34)

Whether Look ran, and the compiled getters it built. They read ScatterManager.Instance, the active renderers,
each renderer's fields, its scatter's, and per level of detail the mesh, material and output buffer.
The flag strideWarned says whether the warning of an output buffer with another clump size was logged.

### field `ReDefinition.Scenery.ParallaxScatterFields.manager`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Scenery.ParallaxScatterFields.active`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Scenery.ParallaxScatterFields.planetName`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Scenery.ParallaxScatterFields.scatterOf`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L38)

(with the comment of the run above)

### field `ReDefinition.Scenery.ParallaxScatterFields.scatterName`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L39)

(with the comment of the run above)

### field `ReDefinition.Scenery.ParallaxScatterFields.range`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Scenery.ParallaxScatterFields.craftCentred`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Scenery.ParallaxScatterFields.meshes`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Scenery.ParallaxScatterFields.materials`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Scenery.ParallaxScatterFields.outputs`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Scenery.ParallaxScatterFields.strideWarned`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L45)

(with the comment of the run above)

### property `ReDefinition.Scenery.ParallaxScatterFields.Available`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L48)

Whether Parallax is installed and its scatters can be read.

### method `ReDefinition.Scenery.ParallaxScatterFields.Look`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L58)

Builds the getters once; any field missing, or Parallax changed (ForeignAssumptions), leaves manager null.

### method `ReDefinition.Scenery.ParallaxScatterFields.Renderers`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L108)

The active renderers this frame; null where there are none or Parallax cannot be read.

### method `ReDefinition.Scenery.ParallaxScatterFields.PlanetName(object)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L116)

The body the renderer's scatter grows on; null where Parallax cannot be read.

### method `ReDefinition.Scenery.ParallaxScatterFields.ScatterName(object)`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L122)

The renderer's scatter's name, "&lt;body&gt;-&lt;name&gt;"; null where it has none.

### method `ReDefinition.Scenery.ParallaxScatterFields.Range(object)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L129)

How far the renderer's scatter is drawn, in metres; 0 where it has none.

### method `ReDefinition.Scenery.ParallaxScatterFields.AboutVessel(object)`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L138)

Whether the renderer's scatter is drawn within its range of the active vessel rather than of the
camera (useCraftPositionForDistanceCulling; Parallax's RuntimeOperations.vectorCraftPos, the
camera's position where there is no vessel).

### method `ReDefinition.Scenery.ParallaxScatterFields.Mesh(object,int)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L145)

The renderer's mesh at level of detail `lod` (0 to 2); null where there is none.

### method `ReDefinition.Scenery.ParallaxScatterFields.Material(object,int)`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L151)

The renderer's instanced material at level of detail `lod` (0 to 2); null where there is none.

### method `ReDefinition.Scenery.ParallaxScatterFields.Output(object,int)`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/ParallaxScatterFields.cs#L159)

The append buffer Parallax's evaluation filled for the renderer's level of detail
this frame; null where there is none, it is released, or its clumps are not the
64 bytes read here (one warning).

