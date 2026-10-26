# src/Upscaler/Rig/UpscalerMasks.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs)

## class `ReDefinition.Upscaler.UpscalerMasks`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L23)

The two masks FSR takes beside colour, depth and motion vectors
(docs/development/flow-frame.md, "The masks for FSR 3").

Transparency and composition: what the motion vectors do not follow though
nothing is blended, EVE's raymarched clouds (rebuilt over several frames) and
Scatterer's ocean (refracting and reflecting). AMD: "a softer alternative
compared to the reactive mask, as it only affects locks and color clamping"
(RecordTransparency).

Reactive: what is blended over the scene, particles and their trails,
engine effects, re-entry (RecordReactive, SyncOpaqueCopy).

Both masks are recorded at the scene camera's AfterForwardAlpha, anew every
frame (AttachMaskBuffer). Both masks are off by default.

### enum member `ReDefinition.Upscaler.UpscalerMasks.ReactiveSource.Off`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L29)

No reactive mask at all.

### enum member `ReDefinition.Upscaler.UpscalerMasks.ReactiveSource.Renderers`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L31)

Drawn here from the transparent renderers in view.

### enum member `ReDefinition.Upscaler.UpscalerMasks.ReactiveSource.Automatic`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L33)

FSR's own generator, fed the opaque-only and post-alpha copies.

### constant `ReDefinition.Upscaler.UpscalerMasks.ReactiveMaximum`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L37)

The highest value the reactive mask is clamped to, AMD's recommended 0.9.

### constant `ReDefinition.Upscaler.UpscalerMasks.TransparentQueueFrom`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L39)

The first render queue counted as transparent: Unity's Transparent queue starts above 2500.

### constant `ReDefinition.Upscaler.UpscalerMasks.ScanInterval`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L41)

Seconds between two looks for effects' renderers (Scan).

### constant `ReDefinition.Upscaler.UpscalerMasks.FullScanInterval`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L43)

Seconds between two looks through every renderer of the scene.

### field `ReDefinition.Upscaler.UpscalerMasks.NotReactive`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L55)

Transparent queues that are not something blended over the scene. They are what
composites the clouds, the sky and the atmosphere (the transparency
mask's, or the whole sky), what draws nothing, and decals, which lie
still on the ground with their geometry's motion vectors. Read from the
transparent materials a flight draws.

And Waterfall's effects: their shaders move the vertices and take their
opacity from fresnel and falloff terms (Waterfall's ShaderLab sources),
which a copy of texture and tint cannot follow -- it would mark the whole
mesh. FSR's own shading change detection is left to them.

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.MainTex`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L65)

The source materials' texture, tints and blend, then the mask shader's own inputs.

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.TintColor`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.Color`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.DstBlend`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.Tint`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.VertexColour`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.Additive`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.Max`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.SceneDepth`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.MaskTexel`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L74)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.Clouds`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L75)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.CloudFade`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L76)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.Ocean`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L77)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Ids.CloudTexture`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L79)

EVE's name for its clouds' history.

### enum member `ReDefinition.Upscaler.UpscalerMasks.Kind.None`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L87)

Opaque, or a transparent queue that is not blended over the scene.

### enum member `ReDefinition.Upscaler.UpscalerMasks.Kind.Reactive`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L89)

Blended over the scene: drawn into the reactive mask.

### enum member `ReDefinition.Upscaler.UpscalerMasks.Kind.Additive`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L91)

Blends additively, so the mask takes what it adds rather than its alpha.

### field `ReDefinition.Upscaler.UpscalerMasks.MaterialKind.Kind`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L98)

The kind, then what it was worked out from: render queue, shader instance id, \_DstBlend (-1 if none).

### field `ReDefinition.Upscaler.UpscalerMasks.MaterialKind.Queue`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L99)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.MaterialKind.ShaderId`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L100)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.MaterialKind.DstBlend`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L101)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Candidate.Renderer`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L110)

The renderer, its particle system if it has one, whether its colour is in the vertices, its submesh count.

### field `ReDefinition.Upscaler.UpscalerMasks.Candidate.Particles`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L111)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Candidate.VertexColours`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L112)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.Candidate.Submeshes`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L113)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.MaskCopy.Material`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L120)

The copy, and the frame it was last filled from its source in (-1: never).

### field `ReDefinition.Upscaler.UpscalerMasks.MaskCopy.PreparedFrame`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.candidates`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L125)

The renderers checked for the reactive mask in every frame: the scene's from the last full scan, then the effects'.

### field `ReDefinition.Upscaler.UpscalerMasks.sceneCandidates`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L127)

The candidates of the last look through every renderer (Scan), effects aside.

### field `ReDefinition.Upscaler.UpscalerMasks.checkedMaterials`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L129)

The materials whose kind was checked in this scan.

### field `ReDefinition.Upscaler.UpscalerMasks.nextFullScan`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L130)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.materials`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L131)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.kinds`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L132)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.copies`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L133)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.seenMaterials`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L134)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.goneMaterials`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L135)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.goneCopies`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L136)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.nextScan`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L137)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.fullscreen`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L138)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.modsChecked`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L139)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.clouds`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L140)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.ocean`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L141)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.outdatedSeen`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L142)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.transparency`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L143)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.reactive`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L144)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.opaqueOnly`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L145)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.postAlpha`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L146)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.maskBuffer`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L147)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.maskCamera`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L148)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.opaqueBuffer`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L149)

(with the comment of the run above)

### field `ReDefinition.Upscaler.UpscalerMasks.opaqueCamera`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L150)

(with the comment of the run above)

### property `ReDefinition.Upscaler.UpscalerMasks.TransparencyTexture`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L153)

The transparency-and-composition mask, null while it is not asked for.

### property `ReDefinition.Upscaler.UpscalerMasks.ReactiveTexture`

[line 155](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L155)

The reactive mask drawn from the renderers, null while that source is not chosen.

### field `ReDefinition.Upscaler.UpscalerMasks.transparencyHandle`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L159)

The masks' native textures for the proxy's upscaler, taken once per texture:
GetNativeTexturePtr flushes the render thread.

### field `ReDefinition.Upscaler.UpscalerMasks.reactiveHandle`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L160)

(with the comment of the run above)

### property `ReDefinition.Upscaler.UpscalerMasks.TransparencyHandle`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L162)

The transparency mask's native texture, zero while the mask is not there.

### property `ReDefinition.Upscaler.UpscalerMasks.ReactiveHandle`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L164)

The reactive mask's native texture, zero while the mask is not there.

### property `ReDefinition.Upscaler.UpscalerMasks.OpaqueOnly`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L166)

The image before the transparent queue, for FSR's own generator; null while no copy is recorded.

### property `ReDefinition.Upscaler.UpscalerMasks.PostAlpha`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L168)

The image right after the transparent queue, for FSR's own generator; null while no copy is recorded.

### property `ReDefinition.Upscaler.UpscalerMasks.Candidates`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L170)

How many transparent renderers the last scan found, for the diagnostics.

### property `ReDefinition.Upscaler.UpscalerMasks.Drawn`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L172)

How many renderer draws went into the reactive mask this frame, for the diagnostics.

### property `ReDefinition.Upscaler.UpscalerMasks.Problem`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L174)

Why the masks cannot be drawn (the mask shader missing or outdated), or null.

### method `ReDefinition.Upscaler.UpscalerMasks.Record(Camera,bool,bool,bool,RenderTargetIdentifier,RenderTexture,RenderTextureFormat,Vector2Int)`

[line 179](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L179)

Records what is asked for on the scene camera: the masks, and the two
copies FSR's own generator compares. sceneDepth receives the depth the
reactive mask is occluded by, from depthSource.

### method `ReDefinition.Upscaler.UpscalerMasks.Dispose`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L218)

Takes the command buffers off their cameras and releases the textures, materials and caches.

### method `ReDefinition.Upscaler.UpscalerMasks.RecordTransparency`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L244)

The transparency mask in one fullscreen pass (pass 0) from EVE's cloud history and Scatterer's ocean.
The clouds' opacity comes from EVE's own history, whose alpha is the
transmittance (EVE/CompositeRaymarchedClouds draws background \* alpha +
colour, disassembled from EVE's bundle), scaled by the fade EVE sets on that
composite (DeferredRaymarchedRendererToScreen.SetFade). The ocean's coverage
comes from Scatterer's ocean G-buffer depth, gated by Scatterer's own switch for the
camera.

### method `ReDefinition.Upscaler.UpscalerMasks.RecordReactive(Camera,RenderTargetIdentifier,RenderTexture)`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L265)

The reactive mask from the renderers: the scene's depth copied for occlusion, every visible candidate's
reactive submeshes drawn with its mask copy (pass 1), then clamped to ReactiveMaximum (pass 2).
AMD: "applications should write alpha to the reactive mask ... we recommend clamping the maximum
reactive value to around 0.9". The mask shader draws the transparent renderers in view: their texture's
alpha, what they add where they blend additively, layers over one another composited like alpha. It is
occluded by a copy of the scene's depth in the shader, since a mask target paired with the camera's own
depth buffer draws nothing.

### method `ReDefinition.Upscaler.UpscalerMasks.SyncOpaqueCopy(Camera,bool,RenderTextureFormat,Vector2Int)`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L305)

For FSR's own generator: the image before the transparent queue, as
FSR3Unity takes it, a Blit of the camera target at BeforeForwardAlpha. The generator is a luminance
heuristic comparing that opaque-only copy with the image right after the transparent queue. EVE's cloud
composite (queue 2998) and Scatterer's sky draw in that queue, so it sees them too.

### method `ReDefinition.Upscaler.UpscalerMasks.EnsureMaterial`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L329)

Makes the fullscreen mask material from the shader bundle; false, with Problem set and warned once, if it
cannot.

### method `ReDefinition.Upscaler.UpscalerMasks.CheckMods`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L358)

Looks once whether EVE's clouds and Scatterer's ocean are there for the transparency mask to read.

### method `ReDefinition.Upscaler.UpscalerMasks.Scan`

[line 374](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L374)

The renderers with a transparent material: the effects' -- particles, trails,
lines, which come and go -- once a second; every other renderer, all of the
scene's asked for in one call, once in ten seconds, their materials checked
again then. Visibility is checked in every frame; what a material is, once while
it is in use.

### method `ReDefinition.Upscaler.UpscalerMasks.Consider(Renderer,List<Candidate>)`

[line 401](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L401)

A renderer with a transparent material into `into`.

### method `ReDefinition.Upscaler.UpscalerMasks.ForgetUnused`

[line 445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L445)

What no renderer used since the last look through all of them leaves the caches.

### method `ReDefinition.Upscaler.UpscalerMasks.KindOf(Material,bool)`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L466)

What a material is, remembered while it is in use. At each scan the
remembered answer is checked against the material's queue, shader and
blend, which effects change at run time, and worked out again where
they differ.

### method `ReDefinition.Upscaler.UpscalerMasks.Excluded(string)`

[line 498](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L498)

Whether a shader's name contains one of the NotReactive parts.

### method `ReDefinition.Upscaler.UpscalerMasks.CopyFor(Material,Kind,bool,int)`

[line 508](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L508)

The mask shader with what it needs of the source material, as the source
is this frame -- plumes and re-entry animate their materials --, once per
frame however many renderers share it.

### method `ReDefinition.Upscaler.UpscalerMasks.AttachMaskBuffer(Camera)`

[line 544](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L544)

Puts the masks' command buffer on the camera at AfterForwardAlpha, moving it off another camera first.
Not later: the camera's OnPostRender, where EVE and Scatterer put back the
globals the transparency mask reads, runs before BeforeImageEffects
(measured), and until then the projection is jittered like the colour.
Unity gives the camera its own target back after the buffer. A buffer after
it at the same event draws into the camera's colour, depth-tested (measured).

### method `ReDefinition.Upscaler.UpscalerMasks.DetachMaskBuffer`

[line 554](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L554)

Takes the masks' command buffer off its camera and releases it.

### method `ReDefinition.Upscaler.UpscalerMasks.DetachOpaqueCopy`

[line 564](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L564)

Takes the opaque-only copy's command buffer off its camera and releases it.

## enum `ReDefinition.Upscaler.UpscalerMasks.ReactiveSource`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L26)

Where the reactive mask comes from, as the settings choose it.

## class `ReDefinition.Upscaler.UpscalerMasks.Ids`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L62)

The shader property ids the masks read from source materials and set on the mask shader.

## enum `ReDefinition.Upscaler.UpscalerMasks.Kind`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L83)

What a material is to the reactive mask (KindOf).

## struct `ReDefinition.Upscaler.UpscalerMasks.MaterialKind`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L95)

A material's kind with the queue, shader and blend it was worked out from, to notice when they change.

## struct `ReDefinition.Upscaler.UpscalerMasks.Candidate`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L107)

A renderer with a reactive material, found by a scan, and how to draw it into the mask. Measured in Unity
2019.4: CommandBuffer.DrawRenderer draws a particle system and, as submesh 1, its trails, and the depth
test keeps what is behind the scene out.

## class `ReDefinition.Upscaler.UpscalerMasks.MaskCopy`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerMasks.cs#L117)

A mask-shader material standing in for one source material (CopyFor).

