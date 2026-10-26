# unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader)

## shader `Hidden/ReDefinition/MotionAudit`

[line 3](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L3)

The active vessel's motion vectors checked and written pixel by pixel
(VesselMotionVectors in the plugin). Built into redefinition.shaders by BundleBuilder.

## struct `v2f`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L46)

What the vertex function hands the fragment function.

## struct `v2f(#2)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L116)

What the vertex function hands the fragment function, as in pass 0.

## struct `v2f(#3)`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L172)

What the vertex function hands the fragment function.

### pass `Pass 0`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L15)

Drawn per renderer of the vessel at the scene camera's BeforeImageEffects,
after the capture. Where the renderer is the surface the scene camera saw
(its depth against the captured depth), the motion vector Unity writes for it
is compared with the captured one. That vector is this frame's position through
this frame's view-projection against the previous frame's through the previous
one, as Hidden/Internal-MotionVectors does. Per part, into a buffer: pixels,
pixels off by more than \_AuditBadPixels, the sum and the largest error in
sixteenths of a pixel.

### pass `Pass 1`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L93)

1: the same motion vector written into the captured ones, where the
renderer is the surface the scene camera saw. Drawn before the other mods'
motion vector hooks, so a mod that writes its own for a part keeps them.

### pass `Pass 2`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L153)

2: the renderer's depth into the captured depth, where it is nearer than what
is there. Unity's depth sources in the deferred path -- ResolvedDepth, Depth,
\_CameraDepthTexture -- hold what the deferred pass drew and nothing of what the
forward pass draws after it (MotionVectorCheck, measured). Reversed depth on
Direct3D 11: nearer is larger, kept by BlendOp Max.

### variable `_AuditRasterViewProjection`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L31)

Rasterised as the scene camera drew it: its jittered projection, for
a render texture.

### variable `_AuditViewProjection`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L33)

Without jitter, y up: this frame's and the previous frame's.

### variable `_AuditPreviousViewProjection`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L34)

(with the comment of the run above)

### variable `_AuditPreviousModel`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L36)

The renderer's local-to-world matrix in the previous frame.

### variable `_AuditPart`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L37)

(with the comment of the run above)

### variable `_AuditBadPixels`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L38)

(with the comment of the run above)

### variable `_AuditTexel`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L40)

1 / width, 1 / height, width, height of the render size.

### variable `_AuditMotion`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L41)

(with the comment of the run above)

### variable `_AuditDepth`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L42)

(with the comment of the run above)

### variable `_AuditStats`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L43)

(with the comment of the run above)

### field `v2f::pos`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L48)

the position rasterised as the scene camera drew it

### field `v2f::now`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L49)

this frame's position without jitter

### field `v2f::before`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L50)

the previous position through the previous model and view-projection

### function `vert(float4 vertex POSITION)`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L54)

The vertex rasterised as the scene camera drew it, and its position this frame and the frame before.

### function `frag(v2f i)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L67)

Where the renderer is the visible surface, the captured motion vector's error against the expected
one, counted into the part's four slots of \_AuditStats; writes no colour.

### variable `_AuditRasterViewProjection(#2)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L108)

The same matrices, texel size and captured depth as pass 0.

### variable `_AuditViewProjection(#2)`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L109)

(with the comment of the run above)

### variable `_AuditPreviousViewProjection(#2)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L110)

(with the comment of the run above)

### variable `_AuditPreviousModel(#2)`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L111)

(with the comment of the run above)

### variable `_AuditTexel(#2)`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L112)

(with the comment of the run above)

### variable `_AuditDepth(#2)`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L113)

(with the comment of the run above)

### field `v2f::pos(#2)`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L118)

the position rasterised as the scene camera drew it

### field `v2f::now(#2)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L119)

this frame's position without jitter

### field `v2f::before(#2)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L120)

the previous position through the previous model and view-projection

### function `vert(float4 vertex POSITION#2)`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L124)

As pass 0's: the rasterised position, and this frame's and the previous frame's without jitter.

### function `frag(v2f i#2)`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L136)

The motion vector Unity would write, where the renderer is the visible surface.

### variable `_AuditRasterViewProjection(#3)`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L169)

As in pass 0: the scene camera's jittered view-projection for a render texture.

### field `v2f::pos(#3)`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L174)

the clip position, its z the depth written

### function `vert(float4 vertex POSITION#3)`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L178)

The vertex rasterised as the scene camera drew it.

### function `frag(v2f i#3)`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Shaders/ReDefinitionMotionAudit.shader#L186)

The renderer's depth, for the Max blend to keep where it is nearer.

