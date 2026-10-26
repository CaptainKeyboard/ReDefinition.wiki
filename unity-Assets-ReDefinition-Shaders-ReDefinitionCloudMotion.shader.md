# unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader)

## shader `Hidden/ReDefinition/CloudMotion`

[line 4](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L4)

EVE's raymarched clouds and the distant planets in the motion vectors the
upscalers and frame generation read (CloudMotionVectors and ScaledSpaceMotion
in the plugin). Built into redefinition.shaders by BundleBuilder.

### pass `Pass 0`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L14)

0: at the scene camera's AfterForwardAlpha, while EVE's globals are still
bound, into a copy of our own. It writes the clouds' motion vectors without the
jitter EVE rendered them with (rg), their transmittance (b), and whether
they have motion vectors at all (a). Addressed by pixel, like the masks:
the sources are the camera's own size. With Scatterer's reconstruction;
pass 4 takes its place with any other.

### pass `Pass 1`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L58)

1: at BeforeImageEffects, over the copy of Unity's motion vectors, as
Scatterer's TemporalAntialiasing blends them: the clouds' where they
cover the pixel, Unity's where they do not. Over the sky the blend is by the
transmittance, over geometry already where a tenth of it is left.

### pass `Pass 2`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L103)

2: at BeforeImageEffects, before the clouds. Where the scene camera drew
nothing: the motion of the nearest distant body the scaled camera's ray
meets, on its surface or in the atmosphere around it. The scene camera's
own everywhere else (ScaledSpaceMotion in the plugin). Where the scene
camera drew something far away, the motion of a point fixed to the main
body, from the depth and the camera's move against that body. Where it
drew nothing and no body is met, the camera's turn alone. Unity's own
there is noise, worked out in single precision from world positions a
hundred kilometres and more from the origin.

### pass `Pass 3`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L235)

3: at the scene camera's BeforeImageEffectsOpaque, before anything reads
Unity's motion vectors, back into them (UnityMotionRepair in the plugin).
Where the copy still holds the value the plugin cleared the buffer to at
the end of the frame before, Unity has not written the pixel. Then the
camera's own move takes its place: against the main body where
something is drawn, the camera's turn alone where nothing is. Unity's
own everywhere else.

### pass `Pass 4`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L287)

4: in place of pass 0 where EVE's reconstruction leaves no motion vectors
(CloudMotionVectors in the plugin), the same four values, the motion
worked out. Each pixel's ray meets the cloud layer's shell around the main
body where it enters it, from below at its base, from above at its top,
or, from inside, half way to where it leaves it. That point, fixed to
the body, goes into the frame before's clip space through the camera's move
against the body. Without jitter, as the camera's own projection is
taken without it.

### variable `scattererReconstructedCloud`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L31)

Bound by EVE's command buffer at AfterForwardOpaque: premultiplied
cloud colour with the transmittance in alpha, and the clouds' motion
vectors. The vectors are as Unity's, the change in viewport position since the last
frame, and below -1 where there are none (Scatterer's
Scatterer-EVE/ReconstructRaymarchedClouds writes them, its
TemporalAntialiasing reads them so).

### variable `scattererReconstructedCloudMotionVectors`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L32)

(with the comment of the run above)

### variable `_ReDefinitionCloudFade`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L34)

The fade EVE sets on its cloud composite (cloudFade).

### variable `_ReDefinitionCloudJitterDelta`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L38)

Half the change of the jitter, in normalized device coordinates,
between the frame EVE rendered last and this one: what EVE's motion
vectors carry of it when it renders with the jitter (EveCloudMotion).

### variable `_ReDefinitionCloudTexel`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L39)

(with the comment of the run above)

### function `frag(v2f_img i)`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L42)

The clouds' motion vectors without the jitter change, their faded transmittance, and whether valid.

### variable `_ReDefinitionUnityMotion`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L70)

The copy of Unity's motion vectors, pass 0's or 4's output, the scene depth, and the texel size.

### variable `_ReDefinitionCloudMotion`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L71)

(with the comment of the run above)

### variable `_ReDefinitionCloudSceneDepth`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L72)

(with the comment of the run above)

### variable `_ReDefinitionCloudTexel(#2)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L73)

(with the comment of the run above)

### function `frag(v2f_img i#2)`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L76)

The clouds' motion where they cover the pixel, blended into Unity's by their transmittance.

### macro `MAX_BODIES`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L116)

the most bodies the arrays hold: MaxBodies in ScaledSpaceMotion

### variable `_ReDefinitionUnityMotion(#2)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L119)

The copy of Unity's motion vectors, the scene depth, and the texel size of the camera's target.

### variable `_ReDefinitionCloudSceneDepth(#2)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L120)

(with the comment of the run above)

### variable `_ReDefinitionCloudTexel(#3)`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L121)

(with the comment of the run above)

### variable `MAX_BODIES`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L124)

Per body: centre and radius in scaled space; then, from MAX\_BODIES
on, the atmosphere's radius in x, 0 while the camera is inside it.

### variable `MAX_BODIES(#2)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L126)

Per body: from this frame's position to the frame before's.

### variable `_ReDefinitionBodyCount`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L127)

(with the comment of the run above)

### variable `_ReDefinitionScaledViewProjection`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L130)

The scaled camera's, through GL.GetGPUProjectionMatrix(..., false):
clip space with y up, without jitter.

### variable `_ReDefinitionScaledPreviousViewProjection`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L131)

(with the comment of the run above)

### variable `_ReDefinitionScaledInverseViewProjection`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L132)

(with the comment of the run above)

### variable `_ReDefinitionScaledCameraPosition`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L133)

(with the comment of the run above)

### variable `_ReDefinitionSceneClipToPrevClip`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L137)

The scene camera's clip space, as GL.GetGPUProjectionMatrix(..., false)
gives it without jitter, into the frame before's, through the
camera's move against the main body.

### variable `_ReDefinitionSkyClipToPrevClip`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L139)

The same for points at infinity: the camera's turn alone.

### variable `_ReDefinitionSceneRange`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L142)

Near and far plane, the distance from which the scene camera's own
motion is replaced, and 1 while this frame has the matrices above.

### function `SceneDistance(float depth)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L145)

The distance along the view axis a depth value stands for, from \_ReDefinitionSceneRange's planes.

### function `SceneMotion(float4x4 clipToPrevClip ,float2 uv ,float depth)`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L157)

The motion vector of a pixel at a depth through a clip-to-previous-clip matrix.

### function `frag(v2f_img i#3)`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L164)

The scene camera's motion where it drew something, replaced far away; elsewhere the nearest body's.

### variable `_ReDefinitionRepairMotion`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L250)

The copy of Unity's motion vectors and the depth taken at the same event, their texel size, and the
clip-to-previous matrices and range as for pass 2.

### variable `_ReDefinitionRepairDepth`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L251)

(with the comment of the run above)

### variable `_ReDefinitionRepairTexel`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L252)

(with the comment of the run above)

### variable `_ReDefinitionSceneClipToPrevClip(#2)`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L253)

(with the comment of the run above)

### variable `_ReDefinitionSkyClipToPrevClip(#2)`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L254)

(with the comment of the run above)

### variable `_ReDefinitionSceneRange(#2)`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L255)

(with the comment of the run above)

### function `frag(v2f_img i#4)`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L258)

Unity's value where it wrote one; else the camera's move, against the main body or its turn alone.

### variable `scattererReconstructedCloud(#2)`

[line 301](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L301)

EVE's reconstructed clouds, its fade, and the texel size of the camera's target, as for pass 0.

### variable `_ReDefinitionCloudFade(#2)`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L302)

(with the comment of the run above)

### variable `_ReDefinitionCloudTexel(#4)`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L303)

(with the comment of the run above)

### variable `_ReDefinitionCloudProjection`

[line 306](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L306)

The scene camera's projection through GL.GetGPUProjectionMatrix(...,
false), without jitter, and its inverse.

### variable `_ReDefinitionCloudInverseProjection`

[line 307](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L307)

(with the comment of the run above)

### variable `_ReDefinitionCloudViewToPrevClip`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L309)

From this frame's camera space into the frame before's clip space.

### variable `_ReDefinitionCloudOrigin`

[line 312](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L312)

xyz the camera against the shell's centre, in camera space; w 1 while
there is a frame before to move from.

### variable `_ReDefinitionCloudShell`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L315)

|origin|^2 - r^2 for the shell's base (x) and top (y), in double on the
CPU: negative inside the sphere.

### function `frag(v2f_img i#5)`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionCloudMotion.shader#L318)

The clouds' transmittance with the fade, and where the ray meets the shell, that point's motion and 1.

