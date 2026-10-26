# src/Raytracing/Ksp/EditorHallShine.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs)

## class `ReDefinition.Raytracing.EditorHallShine`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs#L18)

The VAB's and SPH's halls as their materials mean their shine (RtMaterialIntent) while
the raytracing runs. The editors draw the halls with a camera of their own, on the
scenery's layer, which the raytracing's surfaces never reach (RtCamera,
SurfaceIntent). So Deferred's G-buffer would keep its guesses there: the hall's concrete a
mirror (\_SpecColor 1, \_Shininess 1: smoothness 1). Here the materials are given values
from which Deferred's own conversion (LegacyToStandard.cginc) writes what is meant.
Matt ones get the specular variant of their shader with a black specular colour (spec 0,
smoothness 0 in the G-buffer). KSP's legacy highlight gets a specular colour as bright as
the highlight and a shininess for its roughness, both at the gloss's mean, as
Deferred cannot scale the strength by the gloss. Everything is put back when the
raytracing stops or the scene goes.

### field `ReDefinition.Raytracing.EditorHallShine.Original.Shader`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs#L24)

The shader and the highlight values the material had, and which of the two properties it has.

### field `ReDefinition.Raytracing.EditorHallShine.Original.SpecColor`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EditorHallShine.Original.Shininess`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EditorHallShine.Original.HasSpecColor, HasShininess`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EditorHallShine.changed`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs#L32)

The materials changed with their values before; the scene they were changed in (LOADING: none); the
specular variant found for each shader name, null for none; the gloss the highlight is set for.

### field `ReDefinition.Raytracing.EditorHallShine.appliedIn`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Raytracing.EditorHallShine.specularVariants`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs#L34)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.EditorHallShine.MeanGloss`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs#L35)

(with the comment of the run above)

### method `ReDefinition.Raytracing.EditorHallShine.Apply(IEnumerable<MeshFilter>)`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs#L38)

The editors' halls, once a scene; the rest stays as it is.

### method `ReDefinition.Raytracing.EditorHallShine.Restore`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs#L70)

Back as they were.

### method `ReDefinition.Raytracing.EditorHallShine.Remember(Material,RtMaterialIntent)`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs#L87)

The values as they were, and the shine they mean, which the rays keep taking
(RtMaterialIntent.Hold).

### method `ReDefinition.Raytracing.EditorHallShine.Matt(Material,RtMaterialIntent)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs#L102)

A matt material: the specular variant of its shader (found once per name) with a black specular colour and
the lowest shininess; false where its shader has no such variant, and the material stays as it is.

### method `ReDefinition.Raytracing.EditorHallShine.Highlight(Material,RtMaterialIntent)`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs#L133)

Deferred: specular = c / pi, smoothness = s^0.215 gloss sqrt(|c|); meant: a specular
colour of the intent's at the mean gloss and its smoothness at the mean gloss.

## class `ReDefinition.Raytracing.EditorHallShine.Original`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/EditorHallShine.cs#L21)

A material's values before the change, for Restore.

