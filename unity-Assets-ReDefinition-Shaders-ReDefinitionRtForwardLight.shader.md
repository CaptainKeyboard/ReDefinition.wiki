# unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader)

## shader `Hidden/ReDefinition/RtForwardLight`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L14)

The raytraced light added to the frame (src/Raytracing/RtCamera.cs,
docs/development/flow-raytracing.md, "Where the raytraced light enters Unity's lighting").
It is drawn after the opaque geometry's light, before the transparent and the atmosphere,
for the raytraced camera, where Deferred's reflections pass is not there to take it.
The proxy's pass gives the light to add, less KSP's flat ambient light, which Unity's
shading added already: it may be negative. A render target without floats clamps
what a shader writes before blending, so the added and the taken are two passes, one
adding and one subtracting. Unity's deferred lighting without HDR keeps exp2(-light)
(Internal-DeferredShading.shader): there the third pass multiplies by exp2(-added)
where light is added, and the fourth by exp2(taken), as 1 + (exp2(taken) - 1), where
it is taken. Forward rendering, without a G-buffer, takes the surface's colour from
the frame itself. The fifth pass reads a copy of it and writes c + min(c, w) k plus the
reflections, k and w from the proxy's ratio (Raytracing.hlsl, ForwardLight).

## struct `v2f`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L33)

What the vertex function hands the fragment functions.

### pass `Pass 0`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L159)

0: the light added, onto a target that holds the light as it is.

### pass `Pass 1`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L168)

1: the light taken, subtracted from the target.

### pass `Pass 2`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L178)

2: deferred without HDR, the light added: the buffer times exp2(-added).

### pass `Pass 3`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L187)

3: deferred without HDR, the light taken: the buffer times exp2(taken).

### pass `Pass 4`

[line 196](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L196)

4: forward rendering, the frame written anew from its copy with the light and reflections.

### variable `_CameraDepthTexture`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L22)

The camera's depth. Then the proxy's light to add (may be negative; the reflections for the relighting pass) and
the forward ratio (rgb k, w the ceiling on c), both in the raytraced frame. Last, the copy of the frame to relight.

### variable `_ReDefinitionRtForward`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L23)

(with the comment of the run above)

### variable `_ReDefinitionRtForwardRatio`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L24)

(with the comment of the run above)

### variable `_ReDefinitionRtFrame`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L25)

(with the comment of the run above)

### variable `_ReDefinitionRtOcean`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L29)

KSP's own sea, where the raytracing traced it as water (RtCamera.TraceOcean): its
reflections whole and undenoised, w the reflected rays' hit distance, 0 where not
water. The next variable holds the main body's centre in Unity's world and its sea level, w 0 for none.

### variable `_ReDefinitionWaterSphere`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L30)

(with the comment of the run above)

### field `v2f::pos`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L35)

the quad corner's clip position

### field `v2f::screen`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L36)

the screen position, divided by w where it is read

### function `vert(float4 vertex POSITION)`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L40)

The quad's vertices are the screen's corners in clip space already; their screen position follows.

### function `Traced(v2f i ,out float2 previous ,out float3 world)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L50)

Where the pixel was in the proxy's frame, false where it holds nothing for it; and
its point in Unity's world.

### function `Added(v2f i)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L77)

The proxy's light to add at the pixel, negative where light is taken; 0 where nothing was traced.

### function `fragRelight(v2f i)`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L88)

Forward rendering's frame from its copy: KSP's sea with its traced reflection, everything else with the
light worked out from the ratio and the reflections added; the copy unchanged where nothing was traced.

### function `fragAdd(v2f i)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L129)

The light to add where it is positive, for the adding pass.

### function `fragTake(v2f i)`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L135)

The light to take, as a positive value, for the subtracting pass.

### function `fragEncodedAdd(v2f i)`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L141)

The factor exp2(-added) the third pass multiplies the logarithmic buffer by.

### function `fragEncodedTake(v2f i)`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionRtForwardLight.shader#L147)

The factor exp2(taken) - 1 the fourth pass's blend turns into exp2(taken).

