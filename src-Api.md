# src/Api

- [src/Api/ApiInfo.cs](src-Api-ApiInfo.cs) -- &lt;summary&gt; The interface ReDefinition offers other mods: the frame's state and history resets (&lt;see cref="Frame"/&gt;), places in the frame (&lt;see cref="Hooks"/&gt;), the chosen graphics profile (&lt;see cref="Profiles"/&gt;) and Direct3D 12 (&lt;see cref="D3D12"/&gt;).
- [src/Api/D3D12.cs](src-Api-D3D12.cs) -- &lt;summary&gt; The Direct3D 12 device and queue of ReDefinition's &lt;c&gt;dxgi.dll&lt;/c&gt;, for compute passes on Unity's textures.
- [src/Api/Frame.cs](src-Api-Frame.cs) -- &lt;summary&gt; The frame's state, decided once per frame before its first scene camera culls; the same as the shader globals &lt;c&gt;\_ReDefinition\_Frame&lt;/c&gt;, &lt;c&gt;\_ReDefinition\_RenderSize&lt;/c&gt;, &lt;c&gt;\_ReDefinition\_DisplaySize&lt;/c&gt;, &lt;c&gt;\_ReDefinition\_Jitter&lt;/c&gt; and &lt;c&gt;\_ReDefinition\_OriginShift&lt;/c&gt; (ReDefinition.cginc).
- [src/Api/Hooks.cs](src-Api-Hooks.cs) -- &lt;summary&gt; Places in the frame where a mod adds commands, while ReDefinition's upscaler or frame generation runs.
- [src/Api/Keys.cs](src-Api-Keys.cs) -- &lt;summary&gt; The key bindings ReDefinition holds, so that a mod does not have to keep one of its own.
- [src/Api/Profiles.cs](src-Api-Profiles.cs) -- &lt;summary&gt; The graphics profile the player chose in ReDefinition's window.
