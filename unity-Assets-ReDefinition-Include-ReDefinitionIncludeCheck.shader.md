# unity/Assets/ReDefinition/Include/ReDefinitionIncludeCheck.shader

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinitionIncludeCheck.shader)

### shader `Hidden/ReDefinition/IncludeCheck`

[line 3](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinitionIncludeCheck.shader#L3)

Compiles every function of ReDefinition.cginc (Editor/IncludeCheck.cs). Not in the bundle:
BundleBuilder takes the shaders directly in Assets/ReDefinition/Shaders.

### pass `Pass 0`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinitionIncludeCheck.shader#L8)

The one pass: a vertex and a fragment function that between them call every function of the include.

### struct `v2f`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinitionIncludeCheck.shader#L16)

What the vertex function hands the fragment function.

### field `v2f::pos`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinitionIncludeCheck.shader#L18)

the jittered clip position the GPU rasterizes

### field `v2f::current`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinitionIncludeCheck.shader#L19)

the clip position without the jitter

### field `v2f::previous`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinitionIncludeCheck.shader#L20)

the clip position through \_CheckPreviousVP

### variable `_CheckPreviousVP`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinitionIncludeCheck.shader#L24)

A previous view-projection, only so the motion vector has a second position; never set.

### function `vert(appdata_base v)`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinitionIncludeCheck.shader#L27)

Projects the vertex and calls the jitter removal on it.

### function `frag(v2f i)`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinitionIncludeCheck.shader#L37)

Calls every other function of the include and returns their results, so none is compiled away.

