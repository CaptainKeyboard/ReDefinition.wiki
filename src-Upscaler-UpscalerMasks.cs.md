# src/Upscaler/UpscalerMasks.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs)

### class `ReDefinition.Upscaler.UpscalerMasks`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L44)

The two masks FSR takes beside colour, depth and motion vectors
(docs/development/upscaler.md, "The masks for FSR 3").

Transparency and composition: what the motion vectors do not follow though
nothing is blended -- EVE's raymarched clouds, rebuilt over several frames, and
Scatterer's ocean, refracting and reflecting. AMD: "a softer alternative
compared to the reactive mask, as it only affects locks and color clamping".
The clouds' opacity comes from EVE's own history, whose alpha is the
transmittance (EVE/CompositeRaymarchedClouds draws background \* alpha +
colour, disassembled from EVE's bundle), scaled by the fade EVE sets on that
composite (DeferredRaymarchedRendererToScreen.SetFade); the ocean's coverage
from Scatterer's ocean G-buffer depth, gated by Scatterer's own switch for the
camera.

Reactive: what is blended over the scene -- particles and their trails,
engine effects, re-entry. AMD: "applications should write alpha to the
reactive mask ... we recommend clamping the maximum reactive value to around
0.9". Either drawn from the transparent renderers in view with the mask
shader -- their texture's alpha, what they add where they blend additively,
layers over one another composited like alpha -- and occluded by a copy of
the scene's depth in the shader, since a mask target paired with the camera's
own depth buffer draws nothing. Or FSR's own generator, a luminance heuristic
comparing an opaque-only copy with the image right after the transparent
queue; EVE's cloud composite (queue 2998) and Scatterer's sky draw in that
queue, so it sees them too. Measured in Unity 2019.4:
CommandBuffer.DrawRenderer draws a particle system and, as submesh 1, its
trails, and the depth test keeps what is behind the scene out.

Recorded at the scene camera's AfterForwardAlpha, anew every frame. Not
later: the camera's OnPostRender, where EVE and Scatterer put back the
globals the transparency mask reads, runs before BeforeImageEffects
(measured), and until then the projection is jittered like the colour.
Unity gives the camera its own target back after the buffer -- a buffer after
it at the same event draws into the camera's colour, depth-tested (measured).
Both masks are off by default.

### enum `ReDefinition.Upscaler.UpscalerMasks.ReactiveSource`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L47)

Where the reactive mask comes from, as the settings choose it.

### enum member `ReDefinition.Upscaler.UpscalerMasks.ReactiveSource.Off`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L50)

No reactive mask at all.

### enum member `ReDefinition.Upscaler.UpscalerMasks.ReactiveSource.Renderers`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L52)

Drawn here from the transparent renderers in view.

### enum member `ReDefinition.Upscaler.UpscalerMasks.ReactiveSource.Automatic`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L54)

FSR's own generator, fed the opaque-only and post-alpha copies.

### constant `ReDefinition.Upscaler.UpscalerMasks.ReactiveMaximum`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L58)

The highest value the reactive mask is clamped to, AMD's recommended 0.9.

### constant `ReDefinition.Upscaler.UpscalerMasks.TransparentQueueFrom`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L60)

The first render queue counted as transparent: Unity's Transparent queue starts above 2500.

### constant `ReDefinition.Upscaler.UpscalerMasks.ScanInterval`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L62)

Seconds between two looks for effects' renderers (Scan).

### constant `ReDefinition.Upscaler.UpscalerMasks.FullScanInterval`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L64)

Seconds between two looks through every renderer of the scene.

### field `ReDefinition.Upscaler.UpscalerMasks.NotReactive`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L76)

Transparent queues that are not something blended over the scene: what
composites the clouds, the sky and the atmosphere -- the transparency
mask's, or the whole sky --, what draws nothing, and decals, which lie
still on the ground with their geometry's motion vectors. Read from the
transparent materials a flight draws.

And Waterfall's effects: their shaders move the vertices and take their
opacity from fresnel and falloff terms (Waterfall's ShaderLab sources),
which a copy of texture and tint cannot follow -- it would mark the whole
mesh. FSR's own shading change detection is left to them.

### class `ReDefinition.Upscaler.UpscalerMasks.Ids`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L83)

The shader property ids the masks read from source materials and set on the mask shader.

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.MainTex`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L86)

The source materials' texture, tints and blend, then the mask shader's own inputs.

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.TintColor`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L87)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.Color`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L88)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.DstBlend`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L89)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.Tint`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L90)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.VertexColour`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L91)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.Additive`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L92)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.Max`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L93)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.SceneDepth`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L94)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.MaskTexel`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L95)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.Clouds`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L96)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.CloudFade`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L97)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.Ocean`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L98)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.CloudTexture`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L100)

EVE's name for its clouds' history.

### enum `ReDefinition.Upscaler.UpscalerMasks.Kind`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L104)

What a material is to the reactive mask (KindOf).

### enum member `ReDefinition.Upscaler.UpscalerMasks.Kind.None`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L108)

Opaque, or a transparent queue that is not blended over the scene.

### enum member `ReDefinition.Upscaler.UpscalerMasks.Kind.Reactive`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L110)

Blended over the scene: drawn into the reactive mask.

### enum member `ReDefinition.Upscaler.UpscalerMasks.Kind.Additive`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L112)

Blends additively, so the mask takes what it adds rather than its alpha.

### struct `ReDefinition.Upscaler.UpscalerMasks.MaterialKind`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L116)

A material's kind with the queue, shader and blend it was worked out from, to notice when they change.

### field `ReDefinition.Upscaler.UpscalerMasks.MaterialKind.Kind`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L119)

The kind, then what it was worked out from: render queue, shader instance id, \_DstBlend (-1 if none).

### field `ReDefinition.Upscaler.UpscalerMasks.MaterialKind.Queue`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L120)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.MaterialKind.ShaderId`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.MaterialKind.DstBlend`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L122)

(with the comment of the run above)

### struct `ReDefinition.Upscaler.UpscalerMasks.Candidate`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L126)

A renderer with a reactive material, found by a scan, and how to draw it into the mask.

### field `ReDefinition.Upscaler.UpscalerMasks.Candidate.Renderer`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L129)

The renderer, its particle system if it has one, whether its colour is in the vertices, its submesh count.

### field `ReDefinition.Upscaler.UpscalerMasks.Candidate.Particles`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L130)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Candidate.VertexColours`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L131)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Candidate.Submeshes`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L132)

(with the comment of the run above)

### class `ReDefinition.Upscaler.UpscalerMasks.MaskCopy`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L136)

A mask-shader material standing in for one source material (CopyFor).

### field `ReDefinition.Upscaler.UpscalerMasks.MaskCopy.Material`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L139)

The copy, and the frame it was last filled from its source in (-1: never).

### field `ReDefinition.Upscaler.UpscalerMasks.MaskCopy.PreparedFrame`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L140)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.candidates`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L144)

The renderers checked for the reactive mask in every frame: the scene's from the last full scan, then the effects'.

### field `ReDefinition.Upscaler.UpscalerMasks.sceneCandidates`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L146)

The candidates of the last look through every renderer (Scan), effects aside.

### field `ReDefinition.Upscaler.UpscalerMasks.checkedMaterials`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L148)

The materials whose kind was checked in this scan.

### field `ReDefinition.Upscaler.UpscalerMasks.nextFullScan`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L149)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.materials`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L150)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.kinds`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L151)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.copies`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L152)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.seenMaterials`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L153)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.goneMaterials`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L154)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.goneCopies`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L155)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.nextScan`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L156)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.fullscreen`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L157)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.modsChecked`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L158)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.clouds`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L159)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.ocean`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L160)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.outdatedSeen`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L161)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.transparency`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L162)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.reactive`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L163)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.opaqueOnly`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L164)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.postAlpha`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L165)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.maskBuffer`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L166)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.maskCamera`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L167)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.opaqueBuffer`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L168)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.opaqueCamera`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L169)

(with the comment of the run above)

### property `ReDefinition.Upscaler.UpscalerMasks.TransparencyTexture`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L172)

The transparency-and-composition mask, null while it is not asked for.

### property `ReDefinition.Upscaler.UpscalerMasks.ReactiveTexture`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L174)

The reactive mask drawn from the renderers, null while that source is not chosen.

### field `ReDefinition.Upscaler.UpscalerMasks.transparencyHandle`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L178)

The masks' native textures for the proxy's upscaler, taken once per texture:
GetNativeTexturePtr flushes the render thread.

### field `ReDefinition.Upscaler.UpscalerMasks.reactiveHandle`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L179)

(with the comment of the run above)

### property `ReDefinition.Upscaler.UpscalerMasks.TransparencyHandle`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L181)

The transparency mask's native texture, zero while the mask is not there.

### property `ReDefinition.Upscaler.UpscalerMasks.ReactiveHandle`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L183)

The reactive mask's native texture, zero while the mask is not there.

### property `ReDefinition.Upscaler.UpscalerMasks.OpaqueOnly`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L185)

The image before the transparent queue, for FSR's own generator; null while no copy is recorded.

### property `ReDefinition.Upscaler.UpscalerMasks.PostAlpha`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L187)

The image right after the transparent queue, for FSR's own generator; null while no copy is recorded.

### property `ReDefinition.Upscaler.UpscalerMasks.Candidates`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L189)

How many transparent renderers the last scan found, for the diagnostics.

### property `ReDefinition.Upscaler.UpscalerMasks.Drawn`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L191)

How many renderer draws went into the reactive mask this frame, for the diagnostics.

### property `ReDefinition.Upscaler.UpscalerMasks.Problem`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L193)

Why the masks cannot be drawn (the mask shader missing or outdated), or null.

### method `ReDefinition.Upscaler.UpscalerMasks.Record(Camera,bool,bool,bool,RenderTargetIdentifier,RenderTexture,RenderTextureFormat,Vector2Int)`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L198)

Records what is asked for on the scene camera: the masks, and the two
copies FSR's own generator compares. sceneDepth receives the depth the
reactive mask is occluded by, from depthSource.

### method `ReDefinition.Upscaler.UpscalerMasks.Dispose`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L237)

Takes the command buffers off their cameras and releases the textures, materials and caches.

### method `ReDefinition.Upscaler.UpscalerMasks.RecordTransparency`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L257)

The transparency mask in one fullscreen pass (pass 0) from EVE's cloud history and Scatterer's ocean.

### method `ReDefinition.Upscaler.UpscalerMasks.RecordReactive(Camera,RenderTargetIdentifier,RenderTexture)`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L273)

The reactive mask from the renderers: the scene's depth copied for occlusion, every visible candidate's
reactive submeshes drawn with its mask copy (pass 1), then clamped to ReactiveMaximum (pass 2).

### method `ReDefinition.Upscaler.UpscalerMasks.SyncOpaqueCopy(Camera,bool,RenderTextureFormat,Vector2Int)`

[line 311](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L311)

For FSR's own generator: the image before the transparent queue, as
FSR3Unity takes it -- a Blit of the camera target at BeforeForwardAlpha.

### method `ReDefinition.Upscaler.UpscalerMasks.EnsureMaterial`

[line 335](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L335)

Makes the fullscreen mask material from the shader bundle; false, with Problem set and warned once, if it
cannot.

### method `ReDefinition.Upscaler.UpscalerMasks.CheckMods`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L364)

Looks once whether EVE's clouds and Scatterer's ocean are there for the transparency mask to read.

### method `ReDefinition.Upscaler.UpscalerMasks.Scan`

[line 380](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L380)

The renderers with a transparent material: the effects' -- particles, trails,
lines, which come and go -- once a second; every other renderer, all of the
scene's asked for in one call, once in ten seconds, their materials checked
again then. Visibility is checked in every frame; what a material is, once while
it is in use.

### method `ReDefinition.Upscaler.UpscalerMasks.Consider(Renderer,List<Candidate>)`

[line 407](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L407)

A renderer with a transparent material into `into`.

### method `ReDefinition.Upscaler.UpscalerMasks.ForgetUnused`

[line 451](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L451)

What no renderer used since the last look through all of them leaves the caches.

### method `ReDefinition.Upscaler.UpscalerMasks.KindOf(Material,bool)`

[line 472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L472)

What a material is, remembered while it is in use. At each scan the
remembered answer is checked against the material's queue, shader and
blend, which effects change at run time, and worked out again where
they differ.

### method `ReDefinition.Upscaler.UpscalerMasks.Excluded(string)`

[line 504](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L504)

Whether a shader's name contains one of the NotReactive parts.

### method `ReDefinition.Upscaler.UpscalerMasks.CopyFor(Material,Kind,bool,int)`

[line 514](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L514)

The mask shader with what it needs of the source material, as the source
is this frame -- plumes and re-entry animate their materials --, once per
frame however many renderers share it.

### method `ReDefinition.Upscaler.UpscalerMasks.AttachMaskBuffer(Camera)`

[line 545](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L545)

Puts the masks' command buffer on the camera at AfterForwardAlpha, moving it off another camera first.

### method `ReDefinition.Upscaler.UpscalerMasks.DetachMaskBuffer`

[line 555](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L555)

Takes the masks' command buffer off its camera and releases it.

### method `ReDefinition.Upscaler.UpscalerMasks.DetachOpaqueCopy`

[line 565](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/UpscalerMasks.cs#L565)

Takes the opaque-only copy's command buffer off its camera and releases it.

