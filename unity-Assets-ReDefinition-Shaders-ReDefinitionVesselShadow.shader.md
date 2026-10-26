# unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader)

## shader `Hidden/ReDefinition/VesselShadow`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L22)

The active vessel's shadow for frame generation (VesselShadowLayer in the plugin).
Built into redefinition.shaders by BundleBuilder.

Frame generation moves every pixel with its motion vector, which is the motion of the
surface. The vessel's shadow on that surface moves with the vessel instead. On a runway
under a vessel the camera follows it stands still on the screen while the ground under
it runs, and the generated frames drag it along with the ground. The HUD-less image
frame generation interpolates is given the scene with that shadow taken out, where
that is the smaller error. So the difference to the frame, the shadow, is treated
like the interface and not moved.

Pass 0 draws the vessel's renderers from the sun into the light map: how far the
surface lies along the light, and how far it moved since the frame before.
Pass 1 runs at render size after the scene camera's lighting. It finds per pixel how
much of the sun the vessel takes (Unity's own shadow mask, where the light map says the
vessel is in the way), and where that bit of shadow lay in the frame before. From these
it gets the weight with which the shadow leaves the HUD-less image.
Passes 2 and 3 gather, at display size, the colour in full shadow and on lit ground
near it; their mip chains give the local mean of each.
Pass 4 writes the HUD-less image: the colour brightened by the local ratio of lit to
shadowed colour, in proportion to the weight.

## struct `v2f`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L53)

What the vertex function hands the fragment function.

### pass `Pass 0`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L32)

0: the light map. xyz the surface's position in the frame before minus its
position now, w its distance along the light from the map's near plane.

### pass `Pass 1`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L83)

1: the weight, at render size. r the weight, g the share of the sun the vessel
takes, b lit ground near the vessel's shadow.

### pass `Pass 2`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L249)

2: the colour in full shadow, weighted, into a texture with mips.

### pass `Pass 3`

[line 275](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L275)

3: the colour of lit ground near the shadow, weighted.

### pass `Pass 4`

[line 300](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L300)

4: the HUD-less image.

### variable `_VesselShadowLightRaster`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L46)

The light's view-projection as Unity makes it for drawing into a render
texture (GL.GetGPUProjectionMatrix(projection, true)).

### variable `_VesselShadowLight`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L49)

xyz the direction towards the light, w the map's near plane distance from
the origin along it (the distance a point on the near plane has).

### variable `_VesselShadowPreviousModel`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L50)

(with the comment of the run above)

### field `v2f::pos`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L55)

the position in the light map

### field `v2f::moved`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L56)

the position in the frame before minus the one now

### field `v2f::distance`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L57)

from the map's near plane along the light

### function `vert(float4 vertex POSITION)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L61)

The vertex into the light map, with its move since the frame before and its distance along the light.

### function `frag(v2f i)`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L74)

How far the surface moved since the frame before, and its distance along the light.

### variable `_VesselShadowDepth`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L98)

The scene camera's captured depth, its motion vectors, Unity's screen-space shadow mask for the sun,
and pass 0's light map.

### variable `_VesselShadowMotion`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L99)

(with the comment of the run above)

### variable `_VesselShadowMask`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L100)

(with the comment of the run above)

### variable `_VesselShadowLightMap`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L101)

(with the comment of the run above)

### variable `_VesselShadowRasterInverse`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L106)

The inverse of the scene camera's jittered view-projection, y up
(GL.GetGPUProjectionMatrix(projection, false)): a texture coordinate and
the depth there back to the world. Unity samples a render texture upright
with plain texture coordinates.

### variable `_VesselShadowViewProjection`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L107)

(with the comment of the run above)

### variable `_VesselShadowPreviousViewProjection`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L108)

(with the comment of the run above)

### variable `_VesselShadowLightViewProjection`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L110)

The light's view-projection, y up, for reading the light map.

### variable `_VesselShadowLight(#2)`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L111)

(with the comment of the run above)

### variable `_VesselShadowTexel`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L113)

1 / width, 1 / height, width, height of the render size.

### variable `_VesselShadowParams`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L117)

x the light's shadow strength, y 1 / light map size, z the depth bias in
metres, w how far from the shadow lit ground counts as near it, in light map
texels.

### variable `_VesselShadowReach`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L120)

x how far from a point the vessel may stand in the light and still take part
in its shadow -- as wide as the soft edge Unity draws -- in light map texels.

### variable `_VesselShadowReceiverShift`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L123)

Where the surface lay in the frame before against this frame's coordinates,
after the origin shift: the Krakensbane step in fast flight.

### function `WorldAt(float2 uv)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L126)

The world position of the surface at a texture coordinate, from the captured depth.

### function `LightUv(float3 world)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L135)

Where a point falls in the light map.

### function `frag(v2f_img i)`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L143)

Per pixel: the share of the sun the vessel takes, and the weight that chooses between leaving the
shadow in place and leaving it to the motion vectors; or the mark for lit ground near the shadow.

### variable `_MainTex`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L261)

The scene's colour at display size and pass 1's weight.

### variable `_VesselShadowWeight`

[line 262](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L262)

(with the comment of the run above)

### function `frag(v2f_img i#2)`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L265)

The colour where the vessel takes nine tenths of the sun or more, ramped in, with that ramp in alpha.

### variable `_MainTex(#2)`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L287)

The scene's colour at display size and pass 1's weight.

### variable `_VesselShadowWeight(#2)`

[line 288](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L288)

(with the comment of the run above)

### function `frag(v2f_img i#3)`

[line 291](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L291)

The colour where pass 1 marked lit ground near the shadow, with that mark in alpha.

### variable `_MainTex(#3)`

[line 313](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L313)

The scene's colour, pass 1's weight, and passes 2's and 3's mip chains.

### variable `_VesselShadowWeight(#3)`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L314)

(with the comment of the run above)

### variable `_VesselShadowShadowed`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L315)

(with the comment of the run above)

### variable `_VesselShadowLit`

[line 316](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L316)

(with the comment of the run above)

### variable `_VesselShadowMips`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L318)

x the finest mip the local means are read at, y the coarsest.

### function `Ratio(float2 uv)`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L322)

The local ratio of shadowed to lit colour, per channel, at the finest mip
where both are there; 1 where there is nothing to compare.

### function `frag(v2f_img i#4)`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionVesselShadow.shader#L339)

The colour brightened by the local ratio, in proportion to the weight; unchanged where it is 0.

