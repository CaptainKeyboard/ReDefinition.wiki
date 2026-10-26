# src/DxgiProxy/FrameGeneration/FrameGenerationDump.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationDump.cpp)

### function `redefinition::WriteFile(const std wstring & path ,const void * bytes ,size_t size)`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationDump.cpp#L22)

The bytes into a new file at path; nothing where it cannot be opened.

### function `redefinition::BytesPerTexel(DXGI_FORMAT format)`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationDump.cpp#L32)

Bytes per texel of the formats the rig dumps: 8 for RGBA half floats, 4 for the rest.

### function `redefinition::EnsureStaging(ID3D11Device * device ,ID3D11Texture2D * source ,Microsoft WRL ComPtr ID3D11Texture2D & staging)`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationDump.cpp#L46)

A staging texture for a copy of source; reused where it already has its size
and format.

### function `redefinition::AppendMatrix(std string & text ,const char * name ,const float * m)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationDump.cpp#L63)

One matrix as a line of frames.txt: its name, then its sixteen values in order.

### function `redefinition::FrameGeneration::StartInputDump(int frames ,const std wstring & folder)`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationDump.cpp#L76)

(documented at its other declaration)

### function `redefinition::FrameGeneration::DumpInputsLocked(bool copied)`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGeneration/FrameGenerationDump.cpp#L92)

At Present, after the inputs were copied for this frame.

