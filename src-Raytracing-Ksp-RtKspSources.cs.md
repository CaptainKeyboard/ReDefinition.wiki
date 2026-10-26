# src/Raytracing/Ksp/RtKspSources.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs)

### class `ReDefinition.Raytracing.RtFilter`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L10)

Opaque, drawn, on a layer the scene camera draws, and not hung on a camera.

### field `ReDefinition.Raytracing.RtFilter.CullingMask`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L13)

The scene camera's culling mask, set each frame (RtKsp).

### field `ReDefinition.Raytracing.RtFilter.onCameras`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L25)

What hangs on a camera is no part of the scene: mods hang helper meshes
there for Unity to run a pass -- EVE a quad with EVE/InvisibleShadowCaster
under FlightCamera (ScreenSpaceShadowsManager), Deferred one with
Deferred/DummyForwardShader under the camera it works on
(ForwardRenderingCompatibility), both with bounds far beyond the quad so
that nothing culls them (Atmosphere.dll, Deferred.dll, decompiled). The
flight camera itself hangs under the vessel it follows, among the renderers
the vessel's parts are read from: taken in, such a quad would stand at the
eye and cast a shadow. Found anew every frame (RtKsp): cameras come and go,
and the flight camera moves from vessel to vessel.

### field `ReDefinition.Raytracing.RtFilter.found`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtFilter.cameras`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L27)

(with the comment of the run above)

### method `ReDefinition.Raytracing.RtFilter.FindOnCameras(Transform)`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L30)

The renderers under every camera and under the flight camera, found anew; from RtKsp every frame.

### method `ReDefinition.Raytracing.RtFilter.Take(Transform)`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L41)

Every renderer under the transform, active or not.

### constant `ReDefinition.Raytracing.RtFilter.DiscardAll`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L49)

Parallax's material for a quad whose finer copy draws in its place: it
discards everything (DiscardAll.shader), at the alpha-test queue.

### field `ReDefinition.Raytracing.RtFilter.discards`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L53)

Per shader, whether it is DiscardAll: a shader's name is a new string each
time it is read.

### field `ReDefinition.Raytracing.RtFilter.sharedMaterials`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L55)

A renderer's materials, read into this list rather than a new array each time.

### method `ReDefinition.Raytracing.RtFilter.Opaque(Material)`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L58)

Below the transparent queues and not Parallax's DiscardAll; null is not.

### method `ReDefinition.Raytracing.RtFilter.Drawn(Renderer)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L73)

Enabled, active, on a layer of the culling mask, and not hung on a camera.

### method `ReDefinition.Raytracing.RtFilter.Add(Renderer,Mesh,List<RtItem>,uint)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L80)

The renderer's mesh at its own transform, where it is drawn.

### method `ReDefinition.Raytracing.RtFilter.Add(Renderer,Mesh,Matrix4x4,List<RtItem>,uint)`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L87)

A submesh without a material of its own draws with the first, as Unity does.

### class `ReDefinition.Raytracing.RtVesselSource`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L107)

The loaded vessels' parts in flight, the ship in the editors. Skinned meshes
(landing gear, kerbals) are baked into meshes of their own when their bones moved,
which the scene hands over again.

### class `ReDefinition.Raytracing.RtVesselSource.PartRenderers`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L110)

A part's renderers as last found, and in which frame, looked for again every RefreshFrames.

### field `ReDefinition.Raytracing.RtVesselSource.PartRenderers.Filters`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L113)

The part's mesh filters, found in its active children.

### field `ReDefinition.Raytracing.RtVesselSource.PartRenderers.Renderers`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L115)

Each filter's renderer, found with it.

### field `ReDefinition.Raytracing.RtVesselSource.PartRenderers.Skinned`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L116)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtVesselSource.PartRenderers.Frame`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L117)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtVesselSource.BakesPerFrame`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L121)

Skinned meshes baked a frame; the rest keep their last bake.

### constant `ReDefinition.Raytracing.RtVesselSource.RefreshFrames`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L124)

A part's renderers looked for again after this many frames, at most this many
parts a frame, so that a ship's parts, all seen first in one frame, spread out.

### constant `ReDefinition.Raytracing.RtVesselSource.RefreshesPerFrame`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L125)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtVesselSource.parts`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L128)

Each part's renderers by part.

### class `ReDefinition.Raytracing.RtVesselSource.Bake`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L130)

A skinned renderer's bake.

### field `ReDefinition.Raytracing.RtVesselSource.Bake.Mesh`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L133)

The baked mesh, and the pose it was baked at (Pose).

### field `ReDefinition.Raytracing.RtVesselSource.Bake.Pose`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L134)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtVesselSource.Bake.Bones`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L136)

The renderer's bones, read with its part's renderers: each read is a new array.

### field `ReDefinition.Raytracing.RtVesselSource.Bake.BonesFrame`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L137)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtVesselSource.baked`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L142)

The bakes by skinned renderer; lists for the frame's parts and those gone; the scene; the frame count; the
bakes' turn (a quarter of the skinned meshes checked each frame); how near the eye a vessel is taken.

### field `ReDefinition.Raytracing.RtVesselSource.goneSkinned`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L143)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtVesselSource.scratch`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L144)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtVesselSource.gone`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L145)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtVesselSource.scene`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L146)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtVesselSource.frame`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L147)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtVesselSource.bakeCursor`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L148)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtVesselSource.range`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L149)

(with the comment of the run above)

### constructor `ReDefinition.Raytracing.RtVesselSource.RtVesselSource(RtScene)`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L152)

For the scene the parts are handed to, which takes their meshes.

### property `ReDefinition.Raytracing.RtVesselSource.Parts`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L158)

How many parts were looked at this frame, for the log.

### method `ReDefinition.Raytracing.RtVesselSource.Collect(List<RtItem>)`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L162)

Every frame: the ship's parts in the editors, the loaded vessels' within range of the eye in flight, their
meshes, and their skinned meshes baked where their pose changed.

### method `ReDefinition.Raytracing.RtVesselSource.Take(List<Part>)`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L263)

One by one: Mono's AddRange copies through a new array, every frame here.

### method `ReDefinition.Raytracing.RtVesselSource.Pose(SkinnedMeshRenderer,Transform[])`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L270)

A sum over the bones' places and turns relative to the renderer: it changes
when any bone moves.

### method `ReDefinition.Raytracing.RtVesselSource.Clear`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L287)

Lets the baked meshes go and forgets the parts, as the raytracing stops.

### class `ReDefinition.Raytracing.RtTerrainSource`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L303)

The terrain's quads near the camera: every visible leaf of the main body's quad
tree, from its root quads (PQS.quads, PQ.subNodes; decompiled). A quad's mesh is
built on the CPU and stays readable; it is built again when the quad is reused
for another place or a neighbour's subdivision swaps its triangles, which its
place and edge state tell. Parallax's finer copy near the camera is a renderer
under the quad, taken with it; the quad itself then draws with a transparent
material and is left out.

### class `ReDefinition.Raytracing.RtTerrainSource.QuadState`

[line 306](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L306)

What a quad was when last handed over, to tell when its mesh changed.

### field `ReDefinition.Raytracing.RtTerrainSource.QuadState.Place`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L309)

Where the quad stands on the planet and its edges' state when its filters were found.

### field `ReDefinition.Raytracing.RtTerrainSource.QuadState.Edge`

[line 310](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L310)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtTerrainSource.QuadState.Children`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L314)

Parallax adds its finer copy as a child once the camera comes near and takes
it away again (TerrainShaderQuadData.CreateFakeQuad, OutOfRange): the filters
are looked for again when the children change.

### field `ReDefinition.Raytracing.RtTerrainSource.QuadState.Filters`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L315)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtTerrainSource.QuadState.Renderers`

[line 317](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L317)

Each filter's renderer, found with it.

### field `ReDefinition.Raytracing.RtTerrainSource.QuadState.Vertices`

[line 321](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L321)

Per filter, the mesh's shape when last handed over: Parallax refills its
finer copy in place as the camera moves (JobifiedSubdivision), with no
event to tell.

### field `ReDefinition.Raytracing.RtTerrainSource.QuadState.Extent`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L322)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtTerrainSource.QuadState.Checked`

[line 323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L323)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtTerrainSource.QuadState.Seen`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L324)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtTerrainSource.RefillFrames`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L328)

A refilled mesh handed over again at most this often, in frames.

### constant `ReDefinition.Raytracing.RtTerrainSource.ForgetFrames`

[line 331](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L331)

A quad not seen for this many frames is forgotten: by then the scene has let
its meshes go too (RtScene.UnseenFrames), and they are handed over anew.

### field `ReDefinition.Raytracing.RtTerrainSource.frame`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L332)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtTerrainSource.quads`

[line 335](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L335)

Each quad's state by quad; the quads to let go; the walk's stack; the scene; how near the eye a quad is taken.

### field `ReDefinition.Raytracing.RtTerrainSource.forgotten`

[line 336](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L336)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtTerrainSource.stack`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L337)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtTerrainSource.scene`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L338)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtTerrainSource.Range`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L339)

(with the comment of the run above)

### constructor `ReDefinition.Raytracing.RtTerrainSource.RtTerrainSource(RtScene)`

[line 342](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L342)

For the scene the quads are handed to, which takes their meshes.

### property `ReDefinition.Raytracing.RtTerrainSource.Quads`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L348)

How many quads went into the scene this frame, for the log.

### method `ReDefinition.Raytracing.RtTerrainSource.Collect(List<RtItem>)`

[line 352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L352)

Every frame: the visible leaves of the scene body's quad tree within Range of the eye, and the meshes under
them; a mesh handed over again where its quad was reused or Parallax refilled it.

### method `ReDefinition.Raytracing.RtTerrainSource.Clear`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L441)

Forgets the quads as the raytracing stops; the scene lets their meshes go itself.

### class `ReDefinition.Raytracing.RtParallaxScatter`

[line 451](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L451)

Parallax's scatter -- rocks, trees, grass -- as the GPU placed it this frame
(RtKspMods.ParallaxScatter), and its grass lifted onto the space centre's lawns
(Scenery.KscGrass): culled by Parallax to the view and a short radius
around the camera, so what lies behind the camera further out casts no shadow.

### property `ReDefinition.Raytracing.RtParallaxScatter.Buffers`

[line 454](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L454)

How many scatter buffers went into the scene this frame, for the log.

### field `ReDefinition.Raytracing.RtParallaxScatter.ParallaxLeftOut`

[line 458](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L458)

-redefinitionProbeNoParallaxScatterRays: Parallax's own scatter left out of the
rays, the space centre's lifted grass kept, to compare (the scene probe).

### field `ReDefinition.Raytracing.RtParallaxScatter.KscGrassLeftOut`

[line 462](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L462)

-redefinitionProbeNoKscGrassRays: the space centre's lifted grass left out of the rays too.

### method `ReDefinition.Raytracing.RtParallaxScatter.CollectGpu(List<RtGpuItem>)`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L466)

Every frame in flight and at the space centre: the scatter buffers handed over, counted for the log.

### class `ReDefinition.Raytracing.RtScenerySource`

[line 476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L476)

The buildings of the home body's cities -- the space centre, the launch sites --
near the camera; in the editors, their own scenery.

### class `ReDefinition.Raytracing.RtScenerySource.Site`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L480)

A city's (or an editor hall's) mesh filters with their renderers, found when its
hierarchy last changed, and the sphere they lie in, relative to its root.

### field `ReDefinition.Raytracing.RtScenerySource.Site.Root`

[line 483](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L483)

The city's or the hall's root transform, and whether its filters were looked for since it changed.

### field `ReDefinition.Raytracing.RtScenerySource.Site.Found`

[line 484](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L484)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScenerySource.Site.AgainAt`

[line 486](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L486)

Looked through again then: filters without their mesh yet.

### field `ReDefinition.Raytracing.RtScenerySource.Site.Retries`

[line 487](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L487)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScenerySource.Site.Filters`

[line 488](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L488)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScenerySource.Site.Renderers`

[line 489](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L489)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScenerySource.Site.Spheres`

[line 491](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L491)

Per renderer, its mesh's middle relative to the root and its reach.

### field `ReDefinition.Raytracing.RtScenerySource.Site.Skinned`

[line 494](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L494)

Its skinned renderers -- the space centre's waving flags --, baked into meshes
of their own (Baked).

### field `ReDefinition.Raytracing.RtScenerySource.Site.LocalCentre`

[line 495](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L495)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScenerySource.Site.Radius`

[line 496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L496)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScenerySource.sites`

[line 500](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L500)

The sites found; lists filled while a site is looked through.

### field `ReDefinition.Raytracing.RtScenerySource.found`

[line 501](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L501)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScenerySource.foundSkinned`

[line 502](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L502)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScenerySource.baked`

[line 506](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L506)

The skinned renderers' meshes as last baked, and when: their cloth moves every
frame, and the rays follow it every frame: a stale bake shadows the cloth drawn
beside it with black streaks. A bake handed over again is refit in place.

### field `ReDefinition.Raytracing.RtScenerySource.bakedAt`

[line 507](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L507)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScenerySource.goneBakes`

[line 508](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L508)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScenerySource.all`

[line 509](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L509)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScenerySource.scene`

[line 510](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L510)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScenerySource.sitesOf`

[line 511](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L511)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScenerySource.sceneAt`

[line 512](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L512)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScenerySource.laterLooks`

[line 513](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L513)

(with the comment of the run above)

### field `ReDefinition.Raytracing.RtScenerySource.lookedAt`

[line 514](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L514)

(with the comment of the run above)

### constant `ReDefinition.Raytracing.RtScenerySource.range`

[line 515](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L515)

(with the comment of the run above)

### constructor `ReDefinition.Raytracing.RtScenerySource.RtScenerySource(RtScene)`

[line 518](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L518)

Subscribes once per run to the space centre's building events (changedAt).

### field `ReDefinition.Raytracing.RtScenerySource.listening`

[line 534](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L534)

The space centre's buildings changed -- upgraded, collapsed, rebuilt -- at this
time: every site is looked through again a second later, when the new models
stand. Otherwise a site is looked through once a scene: KSP switches its parts on
and off by distance, and the inactive ones are among its filters.

### field `ReDefinition.Raytracing.RtScenerySource.changedAt`

[line 535](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L535)

(with the comment of the run above)

### property `ReDefinition.Raytracing.RtScenerySource.Renderers`

[line 538](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L538)

How many renderers went into the scene this frame, for the log.

### field `ReDefinition.Raytracing.RtScenerySource.Refreshes`

[line 540](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L540)

How often a site's filters were looked for again.

### property `ReDefinition.Raytracing.RtScenerySource.Filters`

[line 543](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L543)

The scenery's mesh filters as last found.

### method `ReDefinition.Raytracing.RtScenerySource.Collect(List<RtItem>)`

[line 555](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L555)

Every frame: the sites' renderers and baked skinned meshes within range of the eye, the sites looked for
again on a scene change and every ten seconds.

### method `ReDefinition.Raytracing.RtScenerySource.FindSites`

[line 635](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L635)

The sites of the scene: the editor's hall in the editors, every PQSCity and PQSCity2 elsewhere; gone ones
dropped, new ones added to be looked through.

### method `ReDefinition.Raytracing.RtScenerySource.ReleaseBaked`

[line 657](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L657)

The baked meshes let go: the scene's or the raytracing's end (Clear).

### method `ReDefinition.Raytracing.RtScenerySource.ForgetGoneBakes`

[line 667](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L667)

Every ten seconds, with the sites: the bakes of skinned renderers destroyed since
-- a flag taken down, a building rebuilt -- let go with their meshes.

### method `ReDefinition.Raytracing.RtScenerySource.Clear`

[line 682](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L682)

Everything let go as the raytracing stops (RtKsp.Detach): a new source is made
when it starts again.

### method `ReDefinition.Raytracing.RtScenerySource.Baked(SkinnedMeshRenderer)`

[line 690](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L690)

The skinned renderer's mesh baked once per frame, into a mesh of its own made the first time.

### method `ReDefinition.Raytracing.RtScenerySource.Refresh(Site)`

[line 709](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Raytracing/Ksp/RtKspSources.cs#L709)

A site's filters with their renderers, and the sphere round them.

