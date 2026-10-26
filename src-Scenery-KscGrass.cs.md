# src/Scenery/KscGrass.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs)

## class `ReDefinition.Scenery.KscGrass`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L27)

Parallax's grass on the space centre's lawns. Parallax grows its grass on the terrain,
which lies 2.7 to 3.2 m under the space centre's grass surfaces (measured 2026-10-05,
the KscGrassGap probe), so its clumps stay under them. Here Parallax's own clumps of
this frame are lifted onto the lawns where they lie under one
(ReDefinitionKscGrass.compute) and drawn with Parallax's own meshes and materials,
so its shader, wind and lighting. The clumps are its ScatterRenderers' outputLOD0-2,
with their density, noise, scale, turn and the terrain's colour. The lawns are the
triangles of the space centre's ground meshes drawn with the KSC ground shaders.
A triangle counts where its blend mask (the red of \_BlendMaskTexture, on the second
texture coordinates: tarmac) leaves grass and no collider of the space centre stands
over it. A clump stands only where all of its model's reach lies on them. Without
Parallax, or with one whose fields differ, nothing is drawn. OwnSettings.KscGrass
switches it.

### field `ReDefinition.Scenery.KscGrass.GrassScatters`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L31)

Parallax's scatters on Kerbin that grow on lawns.

### constant `ReDefinition.Scenery.KscGrass.Texel`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L33)

The lawns' map: metres per texel.

### constant `ReDefinition.Scenery.KscGrass.MostTarmac`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L35)

Where the blend mask is at least this much tarmac, a metre of lawn is not grass.

### constant `ReDefinition.Scenery.KscGrass.Footprint`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L37)

The share of a clump's model reach that must stand on the lawn.

### constant `ReDefinition.Scenery.KscGrass.Overhead`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L39)

A collider this far over the lawn (a pipe, a wall) keeps clumps off.

### constant `ReDefinition.Scenery.KscGrass.RayHeight`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L41)

The height over the lawn the rays down onto it start from.

### constant `ReDefinition.Scenery.KscGrass.MostRoom`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L43)

Room beyond this many metres is not told apart.

### field `ReDefinition.Scenery.KscGrass.Kind.Name`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L50)

The scatter's name and Parallax renderer, its mesh and material per level of detail, the reach that must
stand on lawn, and the buffers its lifted clumps go into.

### field `ReDefinition.Scenery.KscGrass.Kind.Renderer`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.Kind.Meshes`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.Kind.Materials`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.Kind.Reach`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.Kind.Lifted`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.Kind.Kept`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L62)

Parallax's clumps of this frame no ground of the space centre covers, for the
rays (RaysBuffer). At the launch pad on an RTX A4500 (measured 2026-10-19), leaving out the ones under
the ground takes the sun's, the diffuse and the reflected rays from 6.66 ms to 6.1. The
frame goes from 34.85 ms to 34.3, and the picture stays the same (every tile within 0.1 of a thousandth).
With all of Parallax's own left out (-redefinitionProbeNoParallaxScatterRays), the rays take 5.0 ms,
their shadows on the terrain around the space centre gone with them.

### field `ReDefinition.Scenery.KscGrass.Kind.KeptFrame`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.Kind.Arguments`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.Kind.Properties`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.Lawn.A, B, C`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L72)

The corners, the blend mask's coordinates at them, and the mask's pixels and size (Mask null: all grass).

### field `ReDefinition.Scenery.KscGrass.Lawn.UvA, UvB, UvC`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.Lawn.Mask`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L74)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.Lawn.MaskSize`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L75)

(with the comment of the run above)

### method `ReDefinition.Scenery.KscGrass.Lawn.Tarmac(Vector2)`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L78)

How much tarmac the blend mask holds at a texture coordinate, wrapped into the mask.

### field `ReDefinition.Scenery.KscGrass.kinds`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L87)

The grass kinds found.

### field `ReDefinition.Scenery.KscGrass.root`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L89)

The space centre's root.

### field `ReDefinition.Scenery.KscGrass.lift`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L91)

The lift and its kernel.

### field `ReDefinition.Scenery.KscGrass.liftKernel`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L92)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.lawnMap`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L94)

The lawns' map and its placement (texel 0's x and z, the texel size, the lowest lawn).

### field `ReDefinition.Scenery.KscGrass.grid`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L95)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.counts`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L97)

Each source buffer's clump count, which the lift reads.

### field `ReDefinition.Scenery.KscGrass.arguments`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L99)

The indirect arguments set.

### field `ReDefinition.Scenery.KscGrass.ready`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L101)

Whether the map is made.

### field `ReDefinition.Scenery.KscGrass.capacities`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L103)

Each source buffer's capacity, by slot (kind \* 3 + lod).

### field `ReDefinition.Scenery.KscGrass.mapSize`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L105)

The lawns' map's size for the lift, set without SetInts' params array each frame.

### field `ReDefinition.Scenery.KscGrass.retired`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L109)

Buffers replaced in Draw, with the frame: let go two frames later. The rays may
have taken them in the same frame, before Draw (CollectGpu, RaysBuffer), and copy
from them as the camera renders.

### field `ReDefinition.Scenery.KscGrass.mapCommands`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L113)

The map's work in flight (MapLawns): a scene change destroys this mid-map and stops
the coroutine without running its finally block, which would leave the arrays
(some 40 MB) and the raycast job behind.

### field `ReDefinition.Scenery.KscGrass.mapHits`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L114)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.mapCast`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L115)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.mapCasting`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L116)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.mapTask`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L117)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.parallaxInstalled`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L121)

Whether Parallax is installed, looked up once: the settings window asks it as it
draws the row.

### property `ReDefinition.Scenery.KscGrass.ParallaxInstalled`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L123)

Asked by the settings window, the scene probe and KscGround.

### field `ReDefinition.Scenery.KscGrass.drawnFrames`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L132)

The frames drawn, for the checks every 600 frames and the log at frame 300.

### field `ReDefinition.Scenery.KscGrass.SourceId`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L135)

The lift's inputs (ReDefinitionKscGrass.compute) and Parallax's instance buffer in its material.

### field `ReDefinition.Scenery.KscGrass.CountsId`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L136)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.CountIndexId`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L137)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.CapacityId`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L138)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.LiftedId`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L139)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.KeptId`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L140)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.WorldToRootId`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L141)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.RootToWorldId`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L142)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.LawnsId`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L143)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.GridId`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L144)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.SizeId`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L145)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.ReachId`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L146)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.InstanceDataId`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L147)

(with the comment of the run above)

### method `ReDefinition.Scenery.KscGrass.Start`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L151)

Waits up to a minute for Parallax's grass renderers, loads the lift, maps the lawns and starts drawing; maps
them again ten seconds later, when the space centre stands whole.

### method `ReDefinition.Scenery.KscGrass.OnDestroy`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L216)

Stops drawing, ends a map in flight and lets go of every buffer and the map.

### field `ReDefinition.Scenery.KscGrass.current`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L235)

The instance drawing now, for the rays' static calls; null while none is ready.

### method `ReDefinition.Scenery.KscGrass.CollectGpu(List<Raytracing.RtGpuItem>)`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L239)

The lifted clumps of this frame for the raytracing, as Parallax's own scatter
(RtKspMods.ParallaxScatter): each scatter's buffers with its mesh and material.

### method `ReDefinition.Scenery.KscGrass.RaysBuffer(object,int,ComputeBuffer)`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L266)

The buffer the rays take for a renderer's level of detail of Parallax's scatter
(RtKspMods.ParallaxScatter): where its clumps are lifted this frame, the ones no
ground of the space centre covers (Kept); else Parallax's own. Under the space
centre's ground Parallax's clumps stand on the terrain metres below it, where no ray
reaches them. Kept has the measured gain.

### method `ReDefinition.Scenery.KscGrass.Enabled`

[line 284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L284)

Whether the player keeps the grass on (OwnSettings.KscGrass); on where no settings exist.

### method `ReDefinition.Scenery.KscGrass.FindParallax`

[line 293](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L293)

Parallax's active scatter renderers (ParallaxScatterFields): each one's planetName,
scatter name ("&lt;body&gt;-&lt;name&gt;"), meshes and materials; its outputs are read as it
draws. False where Parallax is not installed or its scatters are not as checked.

### method `ReDefinition.Scenery.KscGrass.MapLawns`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L339)

The lawns' map in the plane of the space centre's root, a texel a metre. It holds the lawn's
height and the room around it, in metres, to tarmac, the lawn's edge or a collider
over it. Most of the work runs off the main thread, as at once it held a frame for 0.7 s
(measured 2026-10-05, the descent from the main menu). The triangles are read here,
rasterised and the rays laid out on a thread, the rays cast as Unity's job, the
room measured on a thread, and the texture made here. It sets ready.

### method `ReDefinition.Scenery.KscGrass.EndMapping`

[line 454](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L454)

The map's work in flight finished and its arrays let go: at its end, or as this
goes mid-map. A thread still on the arrays is waited for first, and the raycast
job completed.

### field `ReDefinition.Scenery.KscGrass.LawnMap.X0, Z0, Y0`

[line 482](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L482)

Texel 0's corner and the lowest lawn, in metres of the root's space; the size in texels; each lawn texel's
height; whether a texel is lawn (a covered one is not).

### field `ReDefinition.Scenery.KscGrass.LawnMap.Width, Depth`

[line 483](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L483)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.LawnMap.height`

[line 484](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L484)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.LawnMap.LawnAt`

[line 485](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L485)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.LawnMap.GroundAt`

[line 487](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L487)

The texels the space centre's ground covers, lawn or not.

### field `ReDefinition.Scenery.KscGrass.LawnMap.BankAt`

[line 490](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L490)

The texels of its banks and skirts, which face no way up (CollectLawns), and the
lawn texels a collider stands over: for the map's picture (WriteMap).

### field `ReDefinition.Scenery.KscGrass.LawnMap.CoveredAt`

[line 491](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L491)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.LawnMap.RoomAt`

[line 492](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L492)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.LawnMap.Lawn`

[line 494](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L494)

The lawn texels, in the order of their rays.

### field `ReDefinition.Scenery.KscGrass.LawnMap.Covered`

[line 495](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L495)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.LawnMap.Texels`

[line 496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L496)

(with the comment of the run above)

### method `ReDefinition.Scenery.KscGrass.LawnMap.Rasterise(List<Lawn>,List<Lawn>)`

[line 500](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L500)

Lays the lawn triangles onto the map: its extent from them, each texel's highest lawn where the blend
mask leaves grass, the ground under all of them, and the banks for the picture.

### method `ReDefinition.Scenery.KscGrass.LawnMap.Cover(Lawn,Action<int,float,float>)`

[line 539](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L539)

Each texel of the map whose centre a triangle covers, with its barycentric u and w there.

### method `ReDefinition.Scenery.KscGrass.LawnMap.LayRays(NativeArray<RaycastCommand>,Matrix4x4,Vector3,int)`

[line 560](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L560)

A ray down onto each lawn texel from RayHeight over it.

### method `ReDefinition.Scenery.KscGrass.LawnMap.Measure(NativeArray<RaycastHit>)`

[line 572](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L572)

Texels a collider stands over are no lawn; the room around the rest; the
texture's data.

### method `ReDefinition.Scenery.KscGrass.LawnMap.Half(float)`

[line 601](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L601)

A float as IEEE half, for values from 0 to some hundreds: managed, for this
thread, where Unity's Mathf.FloatToHalf calls into the engine.

### method `ReDefinition.Scenery.KscGrass.Room(bool[],int,int)`

[line 615](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L615)

Each lawn texel's distance to the nearest texel that is not lawn, in metres up to
MostRoom (a two-pass chamfer distance).

### field `ReDefinition.Scenery.KscGrass.masks`

[line 649](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L649)

The lawns' masks as read back from the GPU, kept for the map made again (MapLawns
runs twice a flight): the read waits for the GPU.

### field `ReDefinition.Scenery.KscGrass.maskSizes`

[line 650](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L650)

(with the comment of the run above)

### constant `ReDefinition.Scenery.KscGrass.CollectSliceMs`

[line 651](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L651)

(with the comment of the run above)

### method `ReDefinition.Scenery.KscGrass.CollectLawns(PQSCity,Matrix4x4,List<Lawn>,List<Lawn>)`

[line 655](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L655)

Stepped by MapLawns, a frame's share at a time: in one frame it took up to 42 ms of
the main thread, the second map in flight a visible stall (the perf monitor).

### constant `ReDefinition.Scenery.KscGrass.MapArgument`

[line 733](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L733)

-redefinitionProbeLawnMap: each map made as a picture (binary PPM) in the run's capture folder, a
pixel a texel, the root's x to the right and its z up. Lawn is green (darker where its room keeps a
clump of 1 m off), a collider over it red, the ground's banks and skirts yellow, its tarmac grey,
no ground of the space centre black. The active vessel is a white square. DumpClumps adds
Parallax's clumps.

### field `ReDefinition.Scenery.KscGrass.mapsWritten`

[line 734](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L734)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGrass.probeMap`

[line 735](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L735)

(with the comment of the run above)

### method `ReDefinition.Scenery.KscGrass.DumpClumps(Camera)`

[line 741](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L741)

Parallax's clumps of this frame read back, per kind and level of detail, and drawn over the map. Every 600
frames drawn after the map was made, they go over it: its main grass (KerbinGrass) white as Parallax placed
it, before the lift, and every kind's clumps lifted onto the lawns orange. The log gets the room the main
grass's clumps ask (their reach times their scale), a tenth, the half and nine tenths of them asking less.

### method `ReDefinition.Scenery.KscGrass.WriteMap(LawnMap,List<Vector3>,string,string)`

[line 811](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L811)

The same without the clumps of other kinds.

### method `ReDefinition.Scenery.KscGrass.WriteMap(LawnMap,List<Vector3>,List<Vector3>,string,string)`

[line 818](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L818)

The lawns' map as a PPM picture in the run's capture folder, the vessel and the clumps given marked on it, for
-redefinitionProbeLawnMap.

### method `ReDefinition.Scenery.KscGrass.Retire(ComputeBuffer)`

[line 865](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L865)

A buffer let go two frames after Draw replaced it (retired).

### method `ReDefinition.Scenery.KscGrass.Scaled(Vector2,Vector4)`

[line 871](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L871)

A texture coordinate through a texture's scale (xy) and offset (zw), as \_ST holds them.

### method `ReDefinition.Scenery.KscGrass.Draw(Camera)`

[line 879](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L879)

Before Camera.main culls, after Parallax filled its outputs in its LateUpdate
(ScatterManager): its clumps over the lawns lifted and drawn for that camera, as
Parallax draws them (ScatterRenderer.Render).

## class `ReDefinition.Scenery.KscGrass.Kind`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L46)

One of Parallax's grass scatters, with what lifts and draws it.

## class `ReDefinition.Scenery.KscGrass.Lawn`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L69)

A triangle of the space centre's lawns, relative to the space centre's root.

## class `ReDefinition.Scenery.KscGrass.LawnMap`

[line 478](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGrass.cs#L478)

The lawns' map's data, worked out off the main thread.

