# unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader)

### shader `Hidden/ReDefinition/Masks`

[line 3](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L3)

The masks ReDefinition hands FSR next to colour, depth and motion vectors
(UpscalerMasks in the plugin). Built into redefinition.shaders by BundleBuilder.

### pass `Pass 0`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L14)

0: transparency and composition, over the whole image. Addressed by
pixel like pass 1: the sources are the camera's own render targets.

### pass `Pass 1`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L64)

1: reactive, one transparent renderer at a time. Layers over one
another composite like alpha, 1 - (1 - a)(1 - b): the new value times
one minus what is there, plus what is there. Occluded by the scene's
depth in the shader: a mask target paired with the camera's own depth
buffer draws nothing.

### pass `Pass 2`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L143)

2: after every renderer, AMD's ceiling -- the smaller of the mask and
\_ReDefinitionMax.

### variable `scattererReconstructedCloud`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L29)

EVE's raymarched clouds, bound by EVE's own command buffer at
AfterForwardOpaque: premultiplied cloud colour, and in alpha the
transmittance -- EVE/CompositeRaymarchedClouds draws
background \* alpha + colour.

### variable `oceanGbufferDepth`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L32)

Scatterer's ocean G-buffer depth, cleared to the far value where no
ocean is drawn (OceanCommandBuffer).

### variable `ScattererOceanActiveOnCurrentCamera`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L34)

Scatterer's own switch for its ocean on the camera rendering now.

### variable `_ReDefinitionClouds`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L35)

(with the comment of the run above)

### variable `_ReDefinitionCloudFade`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L37)

The fade EVE sets on its cloud composite (cloudFade).

### variable `_ReDefinitionOcean`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L38)

(with the comment of the run above)

### variable `_ReDefinitionMaskTexel`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L39)

(with the comment of the run above)

### function `frag(v2f_img i)`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L42)

The clouds' faded opacity at the pixel, or 1 where Scatterer's ocean is drawn: the larger, each where on.

### variable `_MainTex`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L78)

Copied from the transparent renderer's material (UpscalerMasks): its texture and placement, its tint
(a particle shader's doubled), 1 to take its vertex colours, 1 for additive blending.

### variable `_MainTex_ST`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L79)

(with the comment of the run above)

### variable `_ReDefinitionTint`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L80)

(with the comment of the run above)

### variable `_ReDefinitionVertexColour`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L81)

(with the comment of the run above)

### variable `_ReDefinitionAdditive`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L82)

(with the comment of the run above)

### variable `_ReDefinitionSceneDepth`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L85)

The mask's own copy of the camera's depth, the size of the mask; and
one over that size.

### variable `_ReDefinitionMaskTexel(#2)`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L86)

(with the comment of the run above)

### struct `appdata`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L89)

The mesh's vertex as DrawRenderer gives it.

### field `appdata::vertex`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L92)

The renderer's position, texture coordinate and vertex colour.

### field `appdata::uv`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L93)

(with the comment of the run above)

### field `appdata::color`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L94)

(with the comment of the run above)

### struct `v2f`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L98)

What the vertex function hands the fragment function.

### field `v2f::pos`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L101)

The clip position, the texture coordinate, and the vertex colour the tint is multiplied by.

### field `v2f::uv`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L102)

(with the comment of the run above)

### field `v2f::color`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L103)

(with the comment of the run above)

### function `vert(appdata v)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L108)

Projects the vertex, places the texture as the renderer's material does, and takes its vertex colour
or white.

### function `frag(v2f i)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L119)

The renderer's reactive value where it lies in front of the scene: its alpha, or for additive
blending its brightest channel times the alpha.

### variable `_ReDefinitionMax`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L157)

The highest reactive value AMD's guidance allows (ReactiveMaximum in UpscalerMasks).

### function `frag(v2f_img i#2)`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMasks.shader#L160)

The ceiling everywhere; the Min blend keeps the smaller of it and the mask.

