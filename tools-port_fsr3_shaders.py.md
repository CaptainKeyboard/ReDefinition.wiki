# tools/port_fsr3_shaders.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/port_fsr3_shaders.py)

### module `tools/port_fsr3_shaders.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/port_fsr3_shaders.py#L1)

Ports ndepoel/FSR3Unity so its compute shaders compile with Unity 2019.4.18f1
-- the version KSP 1.12.5 was built with.

Two things stand in the way, both only available from Unity 2020.1:

  1. "#pragma multi\_compile" in compute shaders. FSR3Unity uses it for eight
     keywords. Six of those are set once by the runtime at initialisation and
     never again -- for a fixed integration into KSP the combination is therefore
     known up front and can be baked in as a define. HDR\_COLOR\_INPUT follows the
     camera and APPLY\_SHARPENING switches at runtime, so each pass is generated
     with and without HDR, and the accumulate pass with and without sharpening.

  2. CommandBuffer.SetComputeConstantBufferParam. Without that API an explicitly
     registered cbuffer cannot be filled. Global uniforms set through
     SetComputeIntParams/SetComputeFloatParams do not work either: those calls
     write raw into the constant buffer and follow the HLSL layout rules, which
     align elements to float4, so an int2 occupies 16 bytes instead of 8 and every
     field lands on the next one.

     So every cbuffer becomes a StructuredBuffer. SetComputeBufferParam
     already exists in 2019.4, the struct goes across as a whole, and FSR3Unity's
     C# structs are laid out 16 byte friendly anyway, so both sides see the same
     layout. The getter functions and all FidelityFX passes stay unchanged apart
     from the accesses to the constants, which are redirected to the struct
     member.

It also adds FSR 3.1.4's four tuning constants, which FSR3Unity's FSR 3.1.3 does
not have.

The FSR files in unity/Assets/ReDefinition/Shaders are replaced; Unity's .meta
files and ReDefinition's own shaders there stay.

The shaders in the repository are ported from FSR3Unity commit 71879e7
(FSR 3.1.3 upscaler).

Usage:  python tools/port\_fsr3\_shaders.py &lt;FSR3Unity checkout&gt;

### function `read`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/port_fsr3_shaders.py#L100)

The file's text, UTF-8.

### function `write`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/port_fsr3_shaders.py#L106)

Write the text as UTF-8 with LF line ends, creating the folder where it is missing.

### function `backport_constants`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/port_fsr3_shaders.py#L115)

Adds FSR 3.1.4's constants to the callbacks header and uses them.

### function `backport_accumulation`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/port_fsr3_shaders.py#L154)

Uses two of the constants in place of FSR3Unity's literals.

### function `bake_compute`

[line 175](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/port_fsr3_shaders.py#L175)

Replaces the multi\_compile pragmas with the fixed keyword combination.

### function `convert_cbuffers`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/port_fsr3_shaders.py#L217)

Turns every cbuffer block into a StructuredBuffer.

    The accesses to the fields are then redirected to the struct member within
    the same file. Not via #define: the field names appear
    elsewhere in the FidelityFX code as local variables -- for instance
    "const FfxFloat32x4 fDeviceToViewDepth = ..." in
    ffx\_fsr3upscaler\_common.h -- and a macro would wreck those declarations.
    Restricted to the callbacks file the substitution is safe, because there the
    names refer exclusively to the constants.

### function `rewrite_lines`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/port_fsr3_shaders.py#L290)

Redirects field accesses to the struct member, except where a local
    variable or parameter of the same name shadows the field.

    FidelityFX declares locals named like fields: "const FfxFloat32x4
    fDeviceToViewDepth = ..." in ffx\_fsr3upscaler\_common.h, "const FfxFloat32
    fVelocityFactor = ..." in ffx\_fsr3upscaler\_prepare\_reactivity.h. Such a name
    means the local up to the end of its block, a parameter up to the end of its
    function, and stays as it is there. Lines declaring a field name stay as they
    are too, and so do the line numbers in skip.

    Returns the lines and the number of shadowed uses left alone.

### function `remove_ported`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/port_fsr3_shaders.py#L358)

Removes the files an earlier port wrote -- the headers and HLSL under
    shaders/, the common include and the FSR 3 compute shaders. Unity's .meta files
    and every other file stay.

### function `main`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/port_fsr3_shaders.py#L375)

Replace the ported shaders under unity/Assets/ReDefinition/Shaders with fresh ones from FSR3Unity's package:
    the headers and HLSL rewritten, the compute shaders baked per HDR and sharpening variant.

