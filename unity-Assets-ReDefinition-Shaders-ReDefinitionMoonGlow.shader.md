# unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader)

## shader `Hidden/ReDefinition/MoonGlow`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader#L8)

A moon's disc made to stand out in the sky (src/Raytracing/Ksp/MoonGlow.cs). It adds a
brighter disc and a soft glow round it, where the scene camera sees sky, before the
transparent pass, so that clouds and the atmosphere draw over it. It lights nothing.
The shader takes each pixel's direction from the camera as it renders this frame: its
projection and orientation, whatever its field of view, its render size or the
upscaler's jitter. It sets that against the moon's direction and angular radius, so the
glow lies on the disc as the sky draws it.

## struct `v2f`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader#L51)

What the vertex function hands the fragment function.

### pass `Pass 0`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader#L16)

The one pass: a quad per moon over the screen, added (MoonGlow's command buffer, before the transparent pass).

### variable `_CameraDepthTexture`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader#L24)

The scene camera's depth: the glow is added only where it holds the far plane, the sky.

### variable `_ReDefinitionMoon`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader#L26)

xyz: towards the moon, world space; w: its angular radius, radians.

### variable `_ReDefinitionMoonColour`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader#L28)

rgb: the disc's colour as the frame's; a: how strongly it stands out.

### variable `_ReDefinitionMoonBlockers`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader#L31)

The bodies that can stand in front of the moon: centres relative to the
camera, world space, radii in w (0 for none).

### variable `_ReDefinitionMoonOcean`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader#L33)

1 where Scatterer's ocean is drawn on the main body: its depth is its own.

### variable `oceanGbufferDepth`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader#L34)

(with the comment of the run above)

### variable `_ReDefinitionMoonDistance`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader#L37)

How far the moon is from the camera, metres.

### function `Blocked(float3 direction ,float4 sphere)`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader#L40)

Whether the ray meets the sphere nearer than the moon.

### field `v2f::pos`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader#L53)

the quad corner's clip position

### field `v2f::screen`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader#L54)

the screen position, divided by w in the fragment function

### function `vert(float4 vertex POSITION)`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader#L58)

The quad's vertices are the screen's corners in clip space already; their screen position follows.

### function `frag(v2f i)`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMoonGlow.shader#L68)

The disc's and glow's light added to the pixel where it shows sky, no body stands in front of the moon
and no ocean is drawn; nothing elsewhere.

