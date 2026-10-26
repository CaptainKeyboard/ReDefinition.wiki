# src/Api/Hooks.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Hooks.cs)

## class `ReDefinition.Api.Hooks`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Hooks.cs#L14)

&lt;summary&gt;
Places in the frame where a mod adds commands, while ReDefinition's upscaler or frame generation
runs. A handler that throws is removed and logged; the others still run.
The motion vectors of &lt;see cref="RegisterMotionVectors"/&gt; are the current minus the previous viewport
position, y up, as Unity encodes them for a camera that renders into a render texture.
&lt;/summary&gt;

### method `ReDefinition.Api.Hooks.RegisterMotionVectors(Action<CommandBuffer,RenderTexture,RenderTexture,Camera>)`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Hooks.cs#L25)

&lt;summary&gt;
Motion vectors the mod draws itself, for geometry a vertex shader moves and content that writes
no depth. Called every frame as the scene camera culls, with the frame's state decided. The
commands run in that camera's capture at &lt;c&gt;BeforeImageEffects&lt;/c&gt;, after Unity's motion
vectors and EVE's clouds are written. Every upscaler and frame generation read the result.
&lt;/summary&gt;
&lt;param name="handler"&gt;Given the capture buffer. Next the motion vectors, &lt;c&gt;RGHalf&lt;/c&gt; at render
size (&lt;c&gt;ReDefinitionMotionVector&lt;/c&gt; in ReDefinition.cginc).
Next the scene's raw depth at the same size (&lt;c&gt;RFloat&lt;/c&gt;), and the scene camera.&lt;/param&gt;

### method `ReDefinition.Api.Hooks.UnregisterMotionVectors(Action<CommandBuffer,RenderTexture,RenderTexture,Camera>)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Hooks.cs#L34)

&lt;summary&gt;
Removes a handler registered with &lt;see cref="RegisterMotionVectors"/&gt;.
&lt;/summary&gt;
&lt;param name="handler"&gt;The handler registered.&lt;/param&gt;

### method `ReDefinition.Api.Hooks.RegisterAfterUpscaling(Action<CommandBuffer,RenderTexture,Camera>)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Hooks.cs#L47)

&lt;summary&gt;
An effect on the upscaled image. Called every frame the rig presents, with a buffer executed
at once from &lt;c&gt;OnRenderImage&lt;/c&gt;, after the upscaler and before TUFX's effects after it and
frame generation's copy of the scene. What is drawn is interpolated with the scene.
A &lt;see cref="D3D12.DispatchInto"/&gt; into this buffer sees the upscaled image.
&lt;/summary&gt;
&lt;param name="handler"&gt;Given the buffer; the upscaled image at display size, HDR, to draw onto;
and the scene camera.&lt;/param&gt;

### method `ReDefinition.Api.Hooks.UnregisterAfterUpscaling(Action<CommandBuffer,RenderTexture,Camera>)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Hooks.cs#L56)

&lt;summary&gt;
Removes a handler registered with &lt;see cref="RegisterAfterUpscaling"/&gt;.
&lt;/summary&gt;
&lt;param name="handler"&gt;The handler registered.&lt;/param&gt;

### method `ReDefinition.Api.Hooks.RegisterOverlay(Action<CommandBuffer,Camera>)`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Hooks.cs#L70)

&lt;summary&gt;
Lines and markers in the world, drawn after the scene. Called every frame as a camera of
ReDefinition's culls, behind every camera that draws the scene and before the UI cameras; its
buffer draws onto the backbuffer at display size at that camera's &lt;c&gt;AfterEverything&lt;/c&gt;. Not
upscaled, and UI to frame generation: not interpolated. The camera exists only while a handler
is registered.
&lt;/summary&gt;
&lt;param name="handler"&gt;Given the buffer and the scene camera, whose
&lt;c&gt;worldToCameraMatrix&lt;/c&gt; and &lt;c&gt;nonJitteredProjectionMatrix&lt;/c&gt; place the drawing.&lt;/param&gt;

### method `ReDefinition.Api.Hooks.UnregisterOverlay(Action<CommandBuffer,Camera>)`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Hooks.cs#L79)

&lt;summary&gt;
Removes a handler registered with &lt;see cref="RegisterOverlay"/&gt;.
&lt;/summary&gt;
&lt;param name="handler"&gt;The handler registered.&lt;/param&gt;

