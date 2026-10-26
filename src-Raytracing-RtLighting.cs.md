# src/Raytracing/RtLighting.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtLighting.cs)

## class `ReDefinition.Raytracing.RtLighting`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtLighting.cs#L12)

ReDefinition's two lighting shaders in Unity's place while raytracing is on
(docs/development/flow-raytracing.md, "Where the raytraced light enters Unity's
lighting"): the screen-space shadows, and, where Deferred has set its own,
the deferred reflections. What was set before is kept and set again when
raytracing goes, or when another shader takes the place meanwhile.

### constant `ReDefinition.Raytracing.RtLighting.DeferredReflectionsName`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtLighting.cs#L15)

The name of Deferred's reflections shader, the only one replaced.

### field `ReDefinition.Raytracing.RtLighting.installed`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtLighting.cs#L19)

Whether Keep has run since the last Restore; the shaders and the shadows' mode set before, to come back; and
ReDefinition's own, which Restore takes out only where still in place.

### field `ReDefinition.Raytracing.RtLighting.shadowsModeBefore`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtLighting.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtLighting.shadowsBefore`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtLighting.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtLighting.reflectionsBefore`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtLighting.cs#L22)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtLighting.ownShadows`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtLighting.cs#L23)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtLighting.ownReflections`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtLighting.cs#L24)

(with the comment of the run above)

### property `ReDefinition.Raytracing.RtLighting.ReflectionsReplaced`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtLighting.cs#L28)

Whether ReDefinition's deferred reflections are in Deferred's place this frame: the lighting then comes
through Deferred's ambient pass rather than the forward light.

### method `ReDefinition.Raytracing.RtLighting.Keep(Shader,Shader)`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtLighting.cs#L33)

Every frame while raytracing runs: the shaders in place, again where Deferred
or another mod has set its own since. The reflections only over Deferred's:
without it there is no ambient pass of Deferred's to take the place of.

### method `ReDefinition.Raytracing.RtLighting.Restore`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/RtLighting.cs#L83)

What was there before, back.

