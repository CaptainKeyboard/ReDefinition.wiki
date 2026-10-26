# src/Scenery/KscGround.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs)

## class `ReDefinition.Scenery.KscGround`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L23)

The space centre's lawns drawn as Parallax's terrain beside them. KSP's ground shader (KSP/Scenery/
Diffuse Ground KSC, as Deferred replaces it) gives its lawn a grass texture of its own, tinted by
\_GrassColor. That is lighter and greyer than the terrain round the space centre, by day and from afar (the
player, 2026-10-25), and the raytracing had to lift and shade it to match. Its materials take this
project's ground shader instead (ReDefinitionKscGround.shader): the tarmac as before, the lawn from
Parallax's own terrain material of the home body. That takes its meadow texture, normals, influence and
occlusion maps, its tiling and shine. It is coloured by the vertex colours of the terrain's quads under
the space centre (the colour map below), as the terrain is. ShaderLookup says why Parallax's own
shader for this is not used.

Only with Parallax, while OwnSettings.KscLawnTerrain is on; the materials go back as they were when it
goes off, or the scene ends. The space centre's lawns only: the island's airfield and the other
launch sites keep KSP's.

### constant `ReDefinition.Scenery.KscGround.ColourTexel`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L27)

Texels of the colour map, in metres, and how far it reaches past the space centre's ground.

### constant `ReDefinition.Scenery.KscGround.ColourMargin`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L28)

(with the comment of the run above)

### constant `ReDefinition.Scenery.KscGround.QuadReach`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L32)

How far past the map a terrain quad's middle may lie and its vertices still reach into it. The
terrain's finest quads round the space centre are some hundreds of metres across (the nearest middle
509 m from the middle of the map, 2026-10-25).

### constant `ReDefinition.Scenery.KscGround.StockShader`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L33)

(with the comment of the run above)

### constant `ReDefinition.Scenery.KscGround.StockSpecularShader`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L34)

(with the comment of the run above)

### constant `ReDefinition.Scenery.KscGround.LookSeconds`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L37)

How often the space centre's renderers are looked through for new ground: KSP switches its parts
on by distance and swaps a facility's models when it is upgraded.

### field `ReDefinition.Scenery.KscGround.ColoursId`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L41)

The globals the ground shader reads the colour map, its plane and its placement from; Parallax's textures
and values the lawn takes.

### field `ReDefinition.Scenery.KscGround.WorldToRootId`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.GridId`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.ParallaxTextures`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.ParallaxFloats`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.shader`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L50)

The ground shader; Parallax's terrain material the lawn is taken from; the space centre's root, whose plane
the colour map lies in; the map and its placement (origin x and z, reciprocal extents); whether the
replacements are in.

### field `ReDefinition.Scenery.KscGround.parallax`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.root`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.colours`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.grid`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.applied`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.replacements`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L57)

Per space centre material, the one drawn in its place; per renderer, its materials as they were.

### field `ReDefinition.Scenery.KscGround.originals`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Scenery.KscGround.shared`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L59)

(with the comment of the run above)

### property `ReDefinition.Scenery.KscGround.LawnColour`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L64)

The lawn's mean colour as drawn, for the rays' bounces off it (Raytracing.RtStockTerrain): the
terrain's mean vertex colour under the space centre through Parallax's colour formula with its
textures' means.

### method `ReDefinition.Scenery.KscGround.Draws(Material)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L67)

Whether the material is one this draws the space centre's ground with.

### constant `ReDefinition.Scenery.KscGround.ShaderLookup`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L76)

The name of this project's ground shader in the bundle. Parallax's own shader for this
(Custom/ParallaxKSCTerrain) is unfinished and left out of its build. It reads the tarmac's mask from
the third texture coordinates, where the space centre's meshes carry it on the second. It lays the
tarmac on by position rather than its own coordinates.

### method `ReDefinition.Scenery.KscGround.Start`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L80)

Waits up to a minute for Parallax's textures and the terrain under the space centre, then every LookSeconds
applies or restores the materials by the setting; any failure restores them and stops.

### method `ReDefinition.Scenery.KscGround.LateUpdate`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L125)

The colour map's plane follows the space centre as the floating origin moves it.

### method `ReDefinition.Scenery.KscGround.OnDestroy`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L131)

The materials back as they were, the replacements and the colour map destroyed.

### method `ReDefinition.Scenery.KscGround.Enabled`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L141)

Whether the player keeps the lawns as the terrain (OwnSettings.KscLawnTerrain); on where no settings exist.

### field `ReDefinition.Scenery.KscGround.notReady`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L148)

What Ready waits for, for the log.

### method `ReDefinition.Scenery.KscGround.Ready`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L151)

Parallax's terrain material with its textures loaded, the space centre, and the colour map made.

### method `ReDefinition.Scenery.KscGround.ParallaxTerrain`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L169)

Parallax's terrain material of the main body with every texture the lawn takes.

### field `ReDefinition.Scenery.KscGround.lawnVertexColour`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L185)

The terrain's mean vertex colour over the colour map, for the log and LawnColour.

### method `ReDefinition.Scenery.KscGround.MakeColours`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L192)

The vertex colours of the terrain's quads under and round the space centre, in the plane of its root
(the colours Parallax's terrain is drawn with, the planet's colour map). Each texel gets the colour between
the corners of the quads' triangles over it, as the terrain is drawn (their vertices lie some 40 m
apart), the mean where several cover it. The empty ones are filled from their neighbours, then smoothed
once. It returns false while the quads there are not built.

### method `ReDefinition.Scenery.KscGround.Fill(Vector3[],int[],int,int)`

[line 317](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L317)

Every empty texel the mean of its filled neighbours, pass by pass, until none is empty.

### method `ReDefinition.Scenery.KscGround.Smooth(Vector3[],int,int)`

[line 353](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L353)

A 3 by 3 mean.

### method `ReDefinition.Scenery.KscGround.Census`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L375)

The space centre's renderers' ground shaders and how many materials each, for the log.

### method `ReDefinition.Scenery.KscGround.IsGround(MeshRenderer,List<Material>)`

[line 398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L398)

Whether one of the renderer's materials is KSP's ground of the space centre.

### method `ReDefinition.Scenery.KscGround.Stock(Material)`

[line 408](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L408)

KSP's ground shader and its specular variant, whose tarmac has a normal map.

### method `ReDefinition.Scenery.KscGround.Apply`

[line 416](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L416)

Every ground material of the space centre's renderers in its replacement's place; the replacements'
values from Parallax's material again, which its settings window may change.

### method `ReDefinition.Scenery.KscGround.Replacement(Material)`

[line 448](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L448)

The replacement for a stock ground material, made once: its tarmac, mask and colours, the specular
variant's tarmac normal map, and Parallax's lawn.

### method `ReDefinition.Scenery.KscGround.CopyParallax(Material)`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L474)

Parallax's textures and values of the lawn into a replacement, from its material as it is now.

### method `ReDefinition.Scenery.KscGround.Restore`

[line 482](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Scenery/KscGround.cs#L482)

The renderers' materials as they were.

