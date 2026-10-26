# src/Api/D3D12.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs)

### class `ReDefinition.Api.D3D12`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L13)

&lt;summary&gt;
The Direct3D 12 device and queue of ReDefinition's &lt;c&gt;dxgi.dll&lt;/c&gt;, for compute passes on
Unity's textures. Unity keeps rendering in Direct3D 11: a dispatch copies its textures into
textures both devices share, runs the pass on the Direct3D 12 queue, and copies the write
textures back. Reference: docs/modders/shared-foundation.md, "Direct3D 12".
&lt;/summary&gt;

### property `ReDefinition.Api.D3D12.Available`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L18)

&lt;summary&gt;
Whether ReDefinition's &lt;c&gt;dxgi.dll&lt;/c&gt; presents through Direct3D 12, so that passes run.
&lt;/summary&gt;

### property `ReDefinition.Api.D3D12.Problem`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L26)

&lt;summary&gt;
Why Direct3D 12 is not &lt;see cref="Available"/&gt;, or null when it is.
&lt;/summary&gt;

### property `ReDefinition.Api.D3D12.LastRefusal`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L36)

&lt;summary&gt;
Why the last &lt;see cref="CreateComputePass"/&gt;, &lt;see cref="CreateComputePassFromSource"/&gt;,
&lt;see cref="CreateComputePassFromFile"/&gt;, &lt;see cref="Dispatch"/&gt; or &lt;see cref="DispatchInto"/&gt;
returned 0 or false; null after one that went through.
&lt;/summary&gt;

### property `ReDefinition.Api.D3D12.LastCompilerMessages`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L43)

&lt;summary&gt;
What the compiler said at the last &lt;see cref="CreateComputePassFromSource"/&gt; or
&lt;see cref="CreateComputePassFromFile"/&gt;: its errors, or its warnings after a success; null
when it said nothing.
&lt;/summary&gt;

### property `ReDefinition.Api.D3D12.FeatureLevel`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L49)

&lt;summary&gt;
The device's highest &lt;c&gt;D3D\_FEATURE\_LEVEL&lt;/c&gt;, such as &lt;c&gt;0xC100&lt;/c&gt; for 12.1; 0 while not
&lt;see cref="Available"/&gt;.
&lt;/summary&gt;

### property `ReDefinition.Api.D3D12.ShaderModel`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L58)

&lt;summary&gt;
The device's highest &lt;c&gt;D3D\_SHADER\_MODEL&lt;/c&gt;, such as &lt;c&gt;0x66&lt;/c&gt; for 6.6; 0 while not
&lt;see cref="Available"/&gt;.
&lt;/summary&gt;

### property `ReDefinition.Api.D3D12.RaytracingTier`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L66)

&lt;summary&gt;
The device's &lt;c&gt;D3D12\_RAYTRACING\_TIER&lt;/c&gt;: 0 none, 10 for 1.0, 11 for 1.1.
&lt;/summary&gt;

### property `ReDefinition.Api.D3D12.MeshShaderTier`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L74)

&lt;summary&gt;
The device's &lt;c&gt;D3D12\_MESH\_SHADER\_TIER&lt;/c&gt;: 0 none, 10 for 1.0.
&lt;/summary&gt;

### property `ReDefinition.Api.D3D12.VariableShadingRateTier`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L82)

&lt;summary&gt;
The device's &lt;c&gt;D3D12\_VARIABLE\_SHADING\_RATE\_TIER&lt;/c&gt;: 0 none, 1 or 2.
&lt;/summary&gt;

### method `ReDefinition.Api.D3D12.CreateComputePass(string,byte[])`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L97)

&lt;summary&gt;
A compute pass from shader bytecode -- DXIL signed by &lt;c&gt;dxc&lt;/c&gt;, or DXBC -- against the
root signature every pass shares: &lt;c&gt;Texture2D&lt;/c&gt; t0-t7, &lt;c&gt;RWTexture2D&lt;/c&gt; u0-u7, a
&lt;c&gt;cbuffer&lt;/c&gt; b0 of up to 256 bytes, samplers s0 (point, clamp) and s1 (linear, clamp).
The pipeline is built on the render thread; &lt;see cref="ComputePassState"/&gt; says whether it
was.
&lt;/summary&gt;
&lt;param name="name"&gt;A name for the log and the status.&lt;/param&gt;
&lt;param name="bytecode"&gt;The compiled compute shader.&lt;/param&gt;
&lt;returns&gt;A handle above 0, or 0 when the pass cannot be sent (&lt;see cref="LastRefusal"/&gt;).&lt;/returns&gt;

### method `ReDefinition.Api.D3D12.CreateComputePassFromSource(string,string,string)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L114)

&lt;summary&gt;
A compute pass from HLSL source, compiled with Windows' &lt;c&gt;d3dcompiler\_47.dll&lt;/c&gt; to DXBC
(&lt;c&gt;cs\_5\_0&lt;/c&gt;) against the root signature of &lt;see cref="CreateComputePass"/&gt;.
&lt;/summary&gt;
&lt;param name="name"&gt;A name for the log and the status.&lt;/param&gt;
&lt;param name="hlsl"&gt;The shader's source.&lt;/param&gt;
&lt;param name="entryPoint"&gt;The kernel's function; &lt;c&gt;main&lt;/c&gt; when null.&lt;/param&gt;
&lt;returns&gt;A handle above 0, or 0 when it does not compile (&lt;see cref="LastCompilerMessages"/&gt;) or
cannot be sent (&lt;see cref="LastRefusal"/&gt;).&lt;/returns&gt;

### method `ReDefinition.Api.D3D12.CreateComputePassFromFile(string,string,string)`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L134)

&lt;summary&gt;
A compute pass from an HLSL file, compiled like &lt;see cref="CreateComputePassFromSource"/&gt;;
its &lt;c&gt;#include&lt;/c&gt; lines are resolved relative to the file.
&lt;/summary&gt;
&lt;param name="name"&gt;A name for the log and the status.&lt;/param&gt;
&lt;param name="path"&gt;The file, absolute or relative to the KSP folder.&lt;/param&gt;
&lt;param name="entryPoint"&gt;The kernel's function; &lt;c&gt;main&lt;/c&gt; when null.&lt;/param&gt;
&lt;returns&gt;A handle above 0, or 0 when it does not compile (&lt;see cref="LastCompilerMessages"/&gt;) or
cannot be sent (&lt;see cref="LastRefusal"/&gt;).&lt;/returns&gt;

### method `ReDefinition.Api.D3D12.FromCompiled(string,string,string,string)`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L164)

Compiles the source or the file through the proxy and makes a pass of the bytecode; on a failed compile it
leaves the reason in LastRefusal or LastCompilerMessages and returns 0.

### method `ReDefinition.Api.D3D12.ComputePassState(int,string)`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L190)

&lt;summary&gt;
Whether a pass was built on the render thread.
&lt;/summary&gt;
&lt;param name="pass"&gt;A handle from one of the &lt;c&gt;CreateComputePass&lt;/c&gt; methods.&lt;/param&gt;
&lt;param name="status"&gt;What happened, in words.&lt;/param&gt;
&lt;returns&gt;1 built, 0 not yet, -1 failed.&lt;/returns&gt;

### method `ReDefinition.Api.D3D12.Dispatch(int,RenderTexture[],RenderTexture[],byte[],int,int,int,bool)`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L217)

&lt;summary&gt;
One dispatch of a pass, executed at once. Call it where the textures read hold this frame's
image -- from a camera's own command buffer after they are drawn, or from &lt;c&gt;OnRenderImage&lt;/c&gt;:
a render event issued from a camera's command buffer reads this frame (measured in Unity
2019.4 with every graphics jobs mode, 2026-10-01; an earlier "a frame late" was the delay of a
texture with MSAA, which Unity resolves only at the camera's end).
The write textures hold the result when it returns, or with &lt;paramref name="nextFrame"/&gt; at
the pass's next dispatch, which lets the pass run beside the rest of the frame. At most 32
dispatches a frame.
&lt;/summary&gt;
&lt;param name="pass"&gt;A handle from one of the &lt;c&gt;CreateComputePass&lt;/c&gt; methods.&lt;/param&gt;
&lt;param name="read"&gt;Up to 8 textures for t0-t7: created RenderTextures without mipmaps or
multisampling.&lt;/param&gt;
&lt;param name="write"&gt;Up to 8 textures for u0-u7, none also in &lt;paramref name="read"/&gt; and none
twice.&lt;/param&gt;
&lt;param name="constants"&gt;Up to 256 bytes for b0, or null.&lt;/param&gt;
&lt;param name="groupsX"&gt;Thread groups in x, at least 1.&lt;/param&gt;
&lt;param name="groupsY"&gt;Thread groups in y, at least 1.&lt;/param&gt;
&lt;param name="groupsZ"&gt;Thread groups in z, at least 1.&lt;/param&gt;
&lt;param name="nextFrame"&gt;The result at the pass's next dispatch instead of at once.&lt;/param&gt;
&lt;returns&gt;False when the dispatch is not sent (&lt;see cref="LastRefusal"/&gt;); what goes wrong on the
render thread &lt;see cref="ComputePassState"/&gt; says.&lt;/returns&gt;

### method `ReDefinition.Api.D3D12.DispatchInto(CommandBuffer,int,RenderTexture[],RenderTexture[],byte[],int,int,int,bool)`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L242)

&lt;summary&gt;
A dispatch like &lt;see cref="Dispatch"/&gt;, recorded into &lt;paramref name="buffer"/&gt;. Execute the
buffer with &lt;c&gt;Graphics.ExecuteCommandBuffer&lt;/c&gt; once, in the frame it was recorded in: the
event it records points at a packet a later dispatch reuses.
&lt;/summary&gt;
&lt;param name="buffer"&gt;The buffer to record into.&lt;/param&gt;
&lt;param name="pass"&gt;A handle from one of the &lt;c&gt;CreateComputePass&lt;/c&gt; methods.&lt;/param&gt;
&lt;param name="read"&gt;As for &lt;see cref="Dispatch"/&gt;.&lt;/param&gt;
&lt;param name="write"&gt;As for &lt;see cref="Dispatch"/&gt;.&lt;/param&gt;
&lt;param name="constants"&gt;As for &lt;see cref="Dispatch"/&gt;.&lt;/param&gt;
&lt;param name="groupsX"&gt;Thread groups in x, at least 1.&lt;/param&gt;
&lt;param name="groupsY"&gt;Thread groups in y, at least 1.&lt;/param&gt;
&lt;param name="groupsZ"&gt;Thread groups in z, at least 1.&lt;/param&gt;
&lt;param name="nextFrame"&gt;As for &lt;see cref="Dispatch"/&gt;.&lt;/param&gt;
&lt;returns&gt;False when the dispatch is not recorded (&lt;see cref="LastRefusal"/&gt;).&lt;/returns&gt;

### method `ReDefinition.Api.D3D12.DestroyComputePass(int)`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L257)

&lt;summary&gt;
Destroys a pass; its handle means nothing afterwards.
&lt;/summary&gt;
&lt;param name="pass"&gt;A handle from one of the &lt;c&gt;CreateComputePass&lt;/c&gt; methods.&lt;/param&gt;

### method `ReDefinition.Api.D3D12.ReleaseTexture(RenderTexture)`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L267)

&lt;summary&gt;
Frees the shared copy of a texture, before the mod releases the texture. Copies not used for
ten seconds are freed anyway.
&lt;/summary&gt;
&lt;param name="texture"&gt;A texture a dispatch read or wrote.&lt;/param&gt;

### method `ReDefinition.Api.D3D12.Capabilities`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs#L273)

The proxy's device capabilities, queried afresh on each call: the properties above read one field each.

