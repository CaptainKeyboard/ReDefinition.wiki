# src/Api/Frame.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs)

## class `ReDefinition.Api.Frame`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L14)

&lt;summary&gt;
The frame's state, decided once per frame before its first scene camera culls. It is the same as the
shader globals &lt;c&gt;\_ReDefinition\_Frame&lt;/c&gt;, &lt;c&gt;\_ReDefinition\_RenderSize&lt;/c&gt;,
&lt;c&gt;\_ReDefinition\_DisplaySize&lt;/c&gt;, &lt;c&gt;\_ReDefinition\_Jitter&lt;/c&gt; and
&lt;c&gt;\_ReDefinition\_OriginShift&lt;/c&gt; (ReDefinition.cginc). Read it from rendering code: camera
callbacks, command buffers, &lt;c&gt;OnRenderImage&lt;/c&gt;. Read in &lt;c&gt;Update&lt;/c&gt;, it is the previous frame's.
&lt;/summary&gt;

### property `ReDefinition.Api.Frame.UpscalerActive`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L19)

&lt;summary&gt;
Whether ReDefinition's upscaler reconstructs this frame, in any mode.
&lt;/summary&gt;

### property `ReDefinition.Api.Frame.FrameGenerationActive`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L27)

&lt;summary&gt;
Whether frame generation receives this frame's inputs.
&lt;/summary&gt;

### property `ReDefinition.Api.Frame.Technique`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L36)

&lt;summary&gt;
&lt;c&gt;"FSR 3"&lt;/c&gt;, &lt;c&gt;"DLSS"&lt;/c&gt;, &lt;c&gt;"AMD FSR (DLL)"&lt;/c&gt; or &lt;c&gt;"XeSS (DLL)"&lt;/c&gt; while the upscaler
is active; null otherwise.
&lt;/summary&gt;

### property `ReDefinition.Api.Frame.RenderSize`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L44)

&lt;summary&gt;
The size the 3D cameras render at; the screen's without the upscaler.
&lt;/summary&gt;

### property `ReDefinition.Api.Frame.DisplaySize`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L52)

&lt;summary&gt;
The size of the image shown; the screen's.
&lt;/summary&gt;

### property `ReDefinition.Api.Frame.Jitter`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L61)

&lt;summary&gt;
The jitter the 3D cameras render with this frame, in pixels at render size, as the upscaler is
told; zero without it.
&lt;/summary&gt;

### property `ReDefinition.Api.Frame.JitterNdc`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L70)

&lt;summary&gt;
The same jitter in normalized device coordinates, as ReDefinition adds it to each camera's
projection; the projection without it is &lt;c&gt;Camera.nonJitteredProjectionMatrix&lt;/c&gt;.
&lt;/summary&gt;

### property `ReDefinition.Api.Frame.HistoryReset`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L79)

&lt;summary&gt;
Whether temporal history is to be dropped this frame: a cut of KSP's flight camera, or a mod's
&lt;see cref="RequestHistoryReset"/&gt;.
&lt;/summary&gt;

### property `ReDefinition.Api.Frame.HistoryResetReason`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L87)

&lt;summary&gt;
Why &lt;see cref="HistoryReset"/&gt; is true; null when it is not.
&lt;/summary&gt;

### property `ReDefinition.Api.Frame.OriginShift`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L96)

&lt;summary&gt;
The floating origin's shifts since the frame before, summed: KSP moved the active vessel, the
camera and nearby objects by minus this.
&lt;/summary&gt;

### property `ReDefinition.Api.Frame.BodyShift`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L104)

&lt;summary&gt;
The same for bodies and landed or packed vessels, which KSP moves by the Krakensbane step too.
&lt;/summary&gt;

### property `ReDefinition.Api.Frame.OriginShifted`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L112)

&lt;summary&gt;
Whether the floating origin shifted since the frame before.
&lt;/summary&gt;

### method `ReDefinition.Api.Frame.RequestHistoryReset(string)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L123)

&lt;summary&gt;
Reports a cut the mod made, such as a camera switch or a jump. Before the frame's first scene
camera culls, it reaches every mod in that frame. Later it reaches the upscaler and frame
generation in that frame and the mods in the next.
&lt;/summary&gt;
&lt;param name="reason"&gt;For the log and &lt;see cref="HistoryResetReason"/&gt;.&lt;/param&gt;

### method `ReDefinition.Api.Frame.RegisterHistoryReset(Action<string>)`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L133)

&lt;summary&gt;
Calls &lt;paramref name="handler"/&gt; with the reason whenever &lt;see cref="HistoryReset"/&gt; turns true
for a frame.
&lt;/summary&gt;
&lt;param name="handler"&gt;Called as the frame begins; removed if it throws.&lt;/param&gt;

### method `ReDefinition.Api.Frame.UnregisterHistoryReset(Action<string>)`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs#L142)

&lt;summary&gt;
Removes a handler registered with &lt;see cref="RegisterHistoryReset"/&gt;.
&lt;/summary&gt;
&lt;param name="handler"&gt;The handler registered.&lt;/param&gt;

