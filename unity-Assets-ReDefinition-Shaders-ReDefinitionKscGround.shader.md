# unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader)

### shader `ReDefinition/Scenery/Diffuse Ground KSC`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L34)

The space centre's ground drawn with its lawn as Parallax's terrain beside it (src/Scenery/KscGround.cs).
Built into redefinition.shaders by BundleBuilder.

KSP's ground shader (KSP/Scenery/Diffuse Ground KSC) mixes its tarmac and its own grass by a blend mask;
Deferred replaces it and its specular variant with its own (DiffuseKSCGround.shader and
DiffuseKSCGroundSpecular.shader, GPL-3.0), whose tarmac this one keeps: the tarmac texture on the first
texture coordinates times \_TarmacColor (at most 0.89, as Deferred holds it), the mask's red on the
second, a smoothness of 0.25 (the specular variant's 0.55, with its tarmac normal map) times the root of
the tarmac's alpha, and Unity's dielectric shine as its standard shader gives it in gamma space (a
specular colour of 0.2209, the diffuse colour times 0.7791). Its lawn is drawn as Parallax Continued's
terrain draws Kerbin's meadow at that height, from the same textures and values (KscGround copies them
from Parallax's own terrain material), so that it reads as the terrain beside it, as Parallax's terrain
shader draws it (Parallax.shader and its includes, read 2026-10-25):

\* Its textures are laid on in world space, at the position plus Parallax's \_TerrainShaderOffset,
which holds it to the ground over the floating origin's shifts, on two of the three axis-aligned
planes: the one facing the surface's normal most, and the next. Each plane's weight, from the
normal's component along it, rises from 0 at 1/sqrt(3) to 1 at 1 and is taken to the power 1/2;
the two samples are mixed by their weights.
\* At two scales chosen by the distance to the camera: with L = log2(0.04 d + 0.4), the texture
repeats every 2^(floor L - 1) / \_Tiling and 2^(floor L) / \_Tiling metres, mixed by the fraction of
L, so that the next level takes over without a jump. Sampled with the gradients of the plain
world position at each scale.
\* Kerbin's meadow band (the mid one: its terrain at the space centre's 65 to 75 m lies past the low
band's end at 60 m), the influence and occlusion maps' green channel. Its colour: the vertex colour
-- the planet's colour map, as the terrain's quads carry it -- times the texture's luminance plus a
half, towards the texture's own colour by the influence. The occlusion into the G-buffer's. The
normal map added in the plane's two axes to the surface's normal, per plane, the planes mixed as
the colours.
\* Its shine as Parallax converts its legacy highlight: a specular colour of its intensity over pi,
a smoothness of its power to the 0.215 times the texture's alpha times the root of its intensity;
the diffuse colour times one less the specular colour.
The vertex colour comes from the terrain's quads under the space centre (KscGround's colour map).

### pass `Pass 0`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L265)

Deferred: the G-buffer as Unity's standard specular setup packs it; the stencil Deferred's
space centre ground writes (local scenery).

### pass `Pass 1`

[line 306](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L306)

Forward, for the cameras that draw without a G-buffer: the sun and the ambient light on the
same colours, Lambert's.

### variable `_TarmacTexture`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L60)

The material's properties above: KSP's tarmac, mask and tarmac normal as Deferred takes them, and
Parallax's meadow textures and values, which KscGround copies from its terrain material.

### variable `_TarmacTexture_ST`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L61)

(with the comment of the run above)

### variable `_BlendMaskTexture`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L62)

(with the comment of the run above)

### variable `_BlendMaskTexture_ST`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L63)

(with the comment of the run above)

### variable `_TarmacColor`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L64)

(with the comment of the run above)

### variable `_TarmacNormal`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L65)

(with the comment of the run above)

### variable `_TarmacNormalOn`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L66)

(with the comment of the run above)

### variable `_TarmacSmoothness`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L67)

(with the comment of the run above)

### variable `_MainTexMid`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L68)

(with the comment of the run above)

### variable `_BumpMapMid`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L69)

(with the comment of the run above)

### variable `_InfluenceMap`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L70)

(with the comment of the run above)

### variable `_OcclusionMap`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L71)

(with the comment of the run above)

### variable `_Tiling`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L72)

(with the comment of the run above)

### variable `_BumpScale`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L73)

(with the comment of the run above)

### variable `_SpecularPower`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L74)

(with the comment of the run above)

### variable `_SpecularIntensity`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L75)

(with the comment of the run above)

### variable `_TerrainShaderOffset`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L78)

Parallax's, set every frame (its RuntimeOperations): where its terrain's textures are anchored.

### variable `_ReDefinitionKscColours`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L80)

KscGround's: the terrain's vertex colours under the space centre, in the plane of its root.

### variable `_ReDefinitionKscWorldToRoot`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L81)

(with the comment of the run above)

### variable `_ReDefinitionKscColourGrid`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L83)

x, z of the colour map's corner in the root's plane, one over its width and depth in metres.

### struct `appdata`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L86)

The ground mesh's vertex.

### field `appdata::vertex`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L89)

The position, normal and tangent; the tarmac's and the blend mask's texture coordinates.

### field `appdata::normal`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L90)

(with the comment of the run above)

### field `appdata::tangent`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L91)

(with the comment of the run above)

### field `appdata::uv0`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L92)

(with the comment of the run above)

### field `appdata::uv1`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L93)

(with the comment of the run above)

### struct `v2f`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L97)

What vertGround hands the fragment functions.

### field `v2f::pos`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L99)

the vertex's clip position

### field `v2f::uv`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L100)

xy the tarmac's, zw the mask's

### field `v2f::worldPos`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L101)

(with the comment of the run above)

### field `v2f::worldNormal`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L102)

(with the comment of the run above)

### field `v2f::colourUv`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L103)

(with the comment of the run above)

### field `v2f::worldTangent`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L104)

(with the comment of the run above)

### function `vertGround(appdata v)`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L109)

The tarmac's and the mask's texture coordinates, the world position, normal and tangent, and where the
vertex lies on KscGround's colour map.

### function `Planes(float3 n ,out int major ,out int median ,out float wMajor ,out float wMedian)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L124)

The two planes a surface facing n is textured on: the one it faces most, and the next.

### function `OnPlane(float3 p ,int k)`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L139)

A point's coordinates on the plane across axis k, and the plane's own two axes.

### function `PlaneAxisU(int k)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L145)

The plane's first axis in the world, along OnPlane's x.

### function `PlaneAxisV(int k)`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L151)

The plane's second axis in the world, along OnPlane's y.

### struct `Levels`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L157)

The two scales a texture is laid on at, chosen by the distance.

### field `Levels::t`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L159)

the texture's scales at the finer and the coarser level, and the mix

### function `LevelsAt(float distance)`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L163)

The two scales at a distance from the camera, and the fraction that mixes them.

### function `OnLevels(sampler2D tex ,float3 p ,float3 dx ,float3 dy ,int k ,Levels l)`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L175)

A texture on one plane at both levels, mixed.

### function `NormalOnLevels(float3 p ,float3 dx ,float3 dy ,int k ,Levels l ,float3 n)`

[line 184](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L184)

The surface's normal bent by the meadow's normal map on one plane, at both levels mixed.

### struct `Ground`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L194)

The surface a pixel of the ground has, as the G-buffer and the forward pass take it.

### field `Ground::diffuse`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L197)

The diffuse and specular colour, the smoothness, the occlusion and the world normal.

### field `Ground::specular`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L198)

(with the comment of the run above)

### field `Ground::smoothness`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L199)

(with the comment of the run above)

### field `Ground::occlusion`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L200)

(with the comment of the run above)

### field `Ground::normal`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L201)

(with the comment of the run above)

### function `TarmacNormal(v2f i ,float3 n)`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L207)

The tarmac's normal: its normal map in the mesh's tangent space where the material has one (KSP's
specular variant of the ground shader, as Deferred reads it), else the surface's. A mesh without
tangents keeps the surface's.

### function `GroundAt(v2f i)`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L219)

The tarmac and the lawn at a pixel, mixed by the blend mask's red: 1 the tarmac, 0 the lawn.

### function `fragDeferred(v2f i ,out half4 gbuffer0 SV_Target0 ,out half4 gbuffer1 SV_Target1 ,out half4 gbuffer2 SV_Target2 ,out half4 gbuffer3 SV_Target3)`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L283)

The ground into the G-buffer's four targets; the fourth without emission.

### struct `v2fForward`

[line 319](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L319)

v2f with the sun's shadow coordinates, which the forward pass needs.

### field `v2fForward::pos`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L322)

As in v2f, for GroundAt.

### field `v2fForward::uv`

[line 323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L323)

(with the comment of the run above)

### field `v2fForward::worldPos`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L324)

(with the comment of the run above)

### field `v2fForward::worldNormal`

[line 325](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L325)

(with the comment of the run above)

### field `v2fForward::colourUv`

[line 326](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L326)

(with the comment of the run above)

### field `v2fForward::worldTangent`

[line 327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L327)

(with the comment of the run above)

### function `vertForward(appdata v)`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L332)

vertGround's output copied over, with the sun's shadow coordinates.

### function `fragForward(v2fForward i)`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionKscGround.shader#L347)

The ground's colours lit by the sun with its shadow and by the ambient light, without a shine.

