# unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader)

## shader `ReDefinition/Scenery/Diffuse Ground KSC`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L18)

The space centre's ground drawn with its lawn as Parallax's terrain beside it (src/Scenery/KscGround.cs).
Built into redefinition.shaders by BundleBuilder.

KSP's ground shader (KSP/Scenery/Diffuse Ground KSC) mixes its tarmac and its own grass by a blend mask.
Deferred replaces it and its specular variant with its own (DiffuseKSCGround.shader and
DiffuseKSCGroundSpecular.shader, GPL-3.0), whose tarmac this one keeps. The tarmac is the tarmac texture
on the first texture coordinates times \_TarmacColor (at most 0.89, as Deferred holds it), with the mask's
red on the second. Its smoothness is 0.25 (the specular variant's 0.55, with its tarmac normal map) times
the root of the tarmac's alpha. Its shine is Unity's dielectric shine as its standard shader gives it in
gamma space (a specular colour of 0.2209, the diffuse colour times 0.7791).

The lawn is drawn as Parallax Continued's terrain draws Kerbin's meadow at that height, from the same
textures and values (KscGround copies them from Parallax's own terrain material), so that it reads as the
terrain beside it. The steps follow Parallax's terrain shader (Parallax.shader and its includes, read
2026-10-25). They are described at the planes (Planes), the two scales (LevelsAt, OnLevels), the colour
and occlusion (GroundAt) and the normal (NormalOnLevels). The shine and the textures' anchor are
described in GroundAt and at \_TerrainShaderOffset.

## struct `appdata`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L72)

The ground mesh's vertex.

## struct `v2f`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L83)

What vertGround hands the fragment functions.

## struct `Levels`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L145)

The two scales a texture is laid on at, chosen by the distance.

## struct `Ground`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L186)

The surface a pixel of the ground has, as the G-buffer and the forward pass take it.

## struct `v2fForward`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L318)

v2f with the sun's shadow coordinates, which the forward pass needs.

### pass `Pass 0`

[line 264](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L264)

Deferred: the G-buffer as Unity's standard specular setup packs it; the stencil Deferred's
space centre ground writes (local scenery).

### pass `Pass 1`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L305)

Forward, for the cameras that draw without a G-buffer: the sun and the ambient light on the
same colours, Lambert's.

### variable `_TarmacTexture`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L44)

The material's properties above: KSP's tarmac, mask and tarmac normal as Deferred takes them, and
Parallax's meadow textures and values, which KscGround copies from its terrain material.

### variable `_TarmacTexture_ST`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L45)

(with the comment of the run above)

### variable `_BlendMaskTexture`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L46)

(with the comment of the run above)

### variable `_BlendMaskTexture_ST`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L47)

(with the comment of the run above)

### variable `_TarmacColor`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L48)

(with the comment of the run above)

### variable `_TarmacNormal`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L49)

(with the comment of the run above)

### variable `_TarmacNormalOn`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L50)

(with the comment of the run above)

### variable `_TarmacSmoothness`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L51)

(with the comment of the run above)

### variable `_MainTexMid`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L52)

(with the comment of the run above)

### variable `_BumpMapMid`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L53)

(with the comment of the run above)

### variable `_InfluenceMap`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L54)

(with the comment of the run above)

### variable `_OcclusionMap`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L55)

(with the comment of the run above)

### variable `_Tiling`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L56)

(with the comment of the run above)

### variable `_BumpScale`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L57)

(with the comment of the run above)

### variable `_SpecularPower`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L58)

(with the comment of the run above)

### variable `_SpecularIntensity`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L59)

(with the comment of the run above)

### variable `_TerrainShaderOffset`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L64)

Parallax's, set every frame (its RuntimeOperations): where its terrain's textures are anchored.
The textures are laid on in world space, at the position plus this offset, which holds them to the
ground over the floating origin's shifts.

### variable `_ReDefinitionKscColours`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L66)

KscGround's: the terrain's vertex colours under the space centre, in the plane of its root.

### variable `_ReDefinitionKscWorldToRoot`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L67)

(with the comment of the run above)

### variable `_ReDefinitionKscColourGrid`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L69)

x, z of the colour map's corner in the root's plane, one over its width and depth in metres.

### field `appdata::vertex`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L75)

The position, normal and tangent; the tarmac's and the blend mask's texture coordinates.

### field `appdata::normal`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L76)

(with the comment of the run above)

### field `appdata::tangent`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L77)

(with the comment of the run above)

### field `appdata::uv0`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L78)

(with the comment of the run above)

### field `appdata::uv1`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L79)

(with the comment of the run above)

### field `v2f::pos`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L85)

the vertex's clip position

### field `v2f::uv`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L86)

xy the tarmac's, zw the mask's

### field `v2f::worldPos`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L87)

(with the comment of the run above)

### field `v2f::worldNormal`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L88)

(with the comment of the run above)

### field `v2f::colourUv`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L89)

(with the comment of the run above)

### field `v2f::worldTangent`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L90)

(with the comment of the run above)

### function `vertGround(appdata v)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L95)

The tarmac's and the mask's texture coordinates, the world position, normal and tangent, and where the
vertex lies on KscGround's colour map.

### function `Planes(float3 n ,out int major ,out int median ,out float wMajor ,out float wMedian)`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L112)

The two planes a surface facing n is textured on: the one it faces most, and the next, of the three
axis-aligned planes. Each plane's weight, from the normal's component along it, rises from 0 at
1/sqrt(3) to 1 at 1 and is taken to the power 1/2. The two samples are mixed by their weights.

### function `OnPlane(float3 p ,int k)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L127)

A point's coordinates on the plane across axis k, and the plane's own two axes.

### function `PlaneAxisU(int k)`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L133)

The plane's first axis in the world, along OnPlane's x.

### function `PlaneAxisV(int k)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L139)

The plane's second axis in the world, along OnPlane's y.

### field `Levels::t`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L147)

the texture's scales at the finer and the coarser level, and the mix

### function `LevelsAt(float distance)`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L153)

The two scales at a distance from the camera, and the fraction that mixes them. With L = log2(0.04 d + 0.4),
the texture repeats every 2^(floor L - 1) / \_Tiling and 2^(floor L) / \_Tiling metres, mixed by the
fraction of L, so that the next level takes over without a jump.

### function `OnLevels(sampler2D tex ,float3 p ,float3 dx ,float3 dy ,int k ,Levels l)`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L166)

A texture on one plane at both levels, mixed. It is sampled with the gradients of the plain world
position at each scale.

### function `NormalOnLevels(float3 p ,float3 dx ,float3 dy ,int k ,Levels l ,float3 n)`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L176)

The surface's normal bent by the meadow's normal map on one plane, at both levels mixed. The map is
added in the plane's two axes to the surface's normal, per plane, and the planes are mixed as the colours.

### field `Ground::diffuse`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L189)

The diffuse and specular colour, the smoothness, the occlusion and the world normal.

### field `Ground::specular`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L190)

(with the comment of the run above)

### field `Ground::smoothness`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L191)

(with the comment of the run above)

### field `Ground::occlusion`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L192)

(with the comment of the run above)

### field `Ground::normal`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L193)

(with the comment of the run above)

### function `TarmacNormal(v2f i ,float3 n)`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L199)

The tarmac's normal: its normal map in the mesh's tangent space where the material has one (KSP's
specular variant of the ground shader, as Deferred reads it), else the surface's. A mesh without
tangents keeps the surface's.

### function `GroundAt(v2f i)`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L215)

The tarmac and the lawn at a pixel, mixed by the blend mask's red: 1 the tarmac, 0 the lawn. The lawn
takes Kerbin's meadow band, the mid one: its terrain at the space centre's 65 to 75 m lies past the low
band's end at 60 m. It uses the influence and occlusion maps' green channel. Its colour is the vertex
colour (the planet's colour map, as the terrain's quads carry it) times the texture's luminance plus a
half, towards the texture's own colour by the influence. The occlusion goes into the G-buffer's.

### function `fragDeferred(v2f i ,out half4 gbuffer0 SV_Target0 ,out half4 gbuffer1 SV_Target1 ,out half4 gbuffer2 SV_Target2 ,out half4 gbuffer3 SV_Target3)`

[line 282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L282)

The ground into the G-buffer's four targets; the fourth without emission.

### field `v2fForward::pos`

[line 321](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L321)

As in v2f, for GroundAt.

### field `v2fForward::uv`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L322)

(with the comment of the run above)

### field `v2fForward::worldPos`

[line 323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L323)

(with the comment of the run above)

### field `v2fForward::worldNormal`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L324)

(with the comment of the run above)

### field `v2fForward::colourUv`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L325)

(with the comment of the run above)

### field `v2fForward::worldTangent`

[line 326](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L326)

(with the comment of the run above)

### function `vertForward(appdata v)`

[line 331](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L331)

vertGround's output copied over, with the sun's shadow coordinates.

### function `fragForward(v2fForward i)`

[line 346](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L346)

The ground's colours lit by the sun with its shadow and by the ambient light, without a shine.

