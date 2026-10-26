# tests/DxgiProxy/HarnessPass.hlsl

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/HarnessPass.hlsl)

### variable `input`

[line 4](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/HarnessPass.hlsl#L4)

The harness's compute pass for Direct3D 12 for mods, compiled to DXIL by the build
(CMakeLists.txt) where the Windows SDK's dxc is found; ProxyHarness.cpp compiles the
same source to DXBC itself.

### variable `output`

[line 5](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/HarnessPass.hlsl#L5)

(with the comment of the run above)

### cbuffer `Constants`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/HarnessPass.hlsl#L7)

The value the harness adds to every texel.

### field `Constants::add`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/HarnessPass.hlsl#L7)

The value the harness adds to every texel.

### function `main(uint3 id SV_DispatchThreadID)`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/DxgiProxy/HarnessPass.hlsl#L10)

Each texel of the input doubled, plus add, into the output: a result the harness can check exactly.

