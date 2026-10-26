# src/Scenery/KscGround.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs)

### class `ReDefinition.Scenery.KscGround`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L25)

The space centre's lawns drawn as Parallax's terrain beside them. KSP's ground shader (KSP/Scenery/
Diffuse Ground KSC, as Deferred replaces it) gives its lawn a grass texture of its own, tinted by
\_GrassColor: lighter and greyer than the terrain round the space centre, by day and from afar (the
player, 2026-10-25), and the raytracing had to lift and shade it to match. Its materials take this
project's ground shader instead (ReDefinitionKscGround.shader): the tarmac as before, the lawn from
Parallax's own terrain material of the home body -- its meadow texture, normals, influence and
occlusion maps, its tiling and shine --, coloured by the vertex colours of the terrain's quads under
the space centre (the colour map below), as the terrain is. Parallax's own shader for this
(Custom/ParallaxKSCTerrain) is unfinished and left out of its build: it reads the tarmac's mask from
the third texture coordinates, where the space centre's meshes carry it on the second, and lays the
tarmac on by position rather than its own coordinates.

Only with Parallax, while OwnSettings.KscLawnTerrain is on; the materials go back as they were when it
goes off, or the scene ends. The space centre's lawns only: the island's airfield and the other
launch sites keep KSP's.

### constant `ReDefinition.Scenery.KscGround.ColourTexel`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L29)

Texels of the colour map, in metres, and how far it reaches past the space centre's ground.

### constant `ReDefinition.Scenery.KscGround.ColourMargin`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L30)

(with the comment of the run above)

### constant `ReDefinition.Scenery.KscGround.QuadReach`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L34)

How far past the map a terrain quad's middle may lie and its vertices still reach into it: the
terrain's finest quads round the space centre are some hundreds of metres across (the nearest middle
509 m from the middle of the map, 2026-10-25).

### constant `ReDefinition.Scenery.KscGround.StockShader`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L35)

(with the comment of the run above)

### constant `ReDefinition.Scenery.KscGround.StockSpecularShader`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L36)

(with the comment of the run above)

### constant `ReDefinition.Scenery.KscGround.LookSeconds`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L39)

How often the space centre's renderers are looked through for new ground: KSP switches its parts
on by distance and swaps a facility's models when it is upgraded.

### field `ReDefinition.Scenery.KscGround.ColoursId`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L43)

The globals the ground shader reads the colour map, its plane and its placement from; Parallax's textures
and values the lawn takes.

### field `ReDefinition.Scenery.KscGround.WorldToRootId`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.GridId`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.ParallaxTextures`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.ParallaxFloats`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.shader`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L52)

The ground shader; Parallax's terrain material the lawn is taken from; the space centre's root, whose plane
the colour map lies in; the map and its placement (origin x and z, reciprocal extents); whether the
replacements are in.

### field `ReDefinition.Scenery.KscGround.parallax`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.root`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.colours`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.grid`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L56)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.applied`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.replacements`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L59)

Per space centre material, the one drawn in its place; per renderer, its materials as they were.

### field `ReDefinition.Scenery.KscGround.originals`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L60)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.shared`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L61)

(with the comment of the run above)

### property `ReDefinition.Scenery.KscGround.LawnColour`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L66)

The lawn's mean colour as drawn, for the rays' bounces off it (Raytracing.RtStockTerrain): the
terrain's mean vertex colour under the space centre through Parallax's colour formula with its
textures' means.

### method `ReDefinition.Scenery.KscGround.Draws(Material)`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L69)

Whether the material is one this draws the space centre's ground with.

### constant `ReDefinition.Scenery.KscGround.ShaderLookup`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L75)

The name of this project's ground shader in the bundle.

### method `ReDefinition.Scenery.KscGround.Start`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L79)

Waits up to a minute for Parallax's textures and the terrain under the space centre, then every LookSeconds
applies or restores the materials by the setting; any failure restores them and stops.

### method `ReDefinition.Scenery.KscGround.LateUpdate`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L124)

The colour map's plane follows the space centre as the floating origin moves it.

### method `ReDefinition.Scenery.KscGround.OnDestroy`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L130)

The materials back as they were, the replacements and the colour map destroyed.

### method `ReDefinition.Scenery.KscGround.Enabled`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L140)

Whether the player keeps the lawns as the terrain (OwnSettings.KscLawnTerrain); on where no settings exist.

### field `ReDefinition.Scenery.KscGround.notReady`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L147)

What Ready waits for, for the log.

### method `ReDefinition.Scenery.KscGround.Ready`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L150)

Parallax's terrain material with its textures loaded, the space centre, and the colour map made.

### method `ReDefinition.Scenery.KscGround.ParallaxTerrain`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L168)

Parallax's terrain material of the main body with every texture the lawn takes.

### field `ReDefinition.Scenery.KscGround.lawnVertexColour`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L184)

The terrain's mean vertex colour over the colour map, for the log and LawnColour.

### method `ReDefinition.Scenery.KscGround.MakeColours`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L191)

The vertex colours of the terrain's quads under and round the space centre, in the plane of its root
(the colours Parallax's terrain is drawn with, the planet's colour map): each texel the colour between
the corners of the quads' triangles over it, as the terrain is drawn (their vertices lie some 40 m
apart), the mean where several cover it; the empty ones filled from their neighbours, then smoothed
once. False while the quads there are not built.

### method `ReDefinition.Scenery.KscGround.Fill(Vector3[],int[],int,int)`

[line 316](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L316)

Every empty texel the mean of its filled neighbours, pass by pass, until none is empty.

### method `ReDefinition.Scenery.KscGround.Smooth(Vector3[],int,int)`

[line 352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L352)

A 3 by 3 mean.

### method `ReDefinition.Scenery.KscGround.Census`

[line 374](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L374)

The space centre's renderers' ground shaders and how many materials each, for the log.

### method `ReDefinition.Scenery.KscGround.IsGround(MeshRenderer,List<Material>)`

[line 397](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L397)

Whether one of the renderer's materials is KSP's ground of the space centre.

### method `ReDefinition.Scenery.KscGround.Stock(Material)`

[line 407](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L407)

KSP's ground shader and its specular variant, whose tarmac has a normal map.

### method `ReDefinition.Scenery.KscGround.Apply`

[line 415](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L415)

Every ground material of the space centre's renderers in its replacement's place; the replacements'
values from Parallax's material again, which its settings window may change.

### method `ReDefinition.Scenery.KscGround.Replacement(Material)`

[line 447](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L447)

The replacement for a stock ground material, made once: its tarmac, mask and colours, the specular
variant's tarmac normal map, and Parallax's lawn.

### method `ReDefinition.Scenery.KscGround.CopyParallax(Material)`

[line 473](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L473)

Parallax's textures and values of the lawn into a replacement, from its material as it is now.

### method `ReDefinition.Scenery.KscGround.Restore`

[line 481](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L481)

The renderers' materials as they were.

