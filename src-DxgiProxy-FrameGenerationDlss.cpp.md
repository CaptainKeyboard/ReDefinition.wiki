# src/DxgiProxy/FrameGenerationDlss.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGenerationDlss.cpp)

### variable `redefinition::g_apiErrorsLogged`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGenerationDlss.cpp#L31)

How many of the stored errors were logged already.

### function `redefinition::OnStreamlineApiError(const sl APIError & error)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGenerationDlss.cpp#L34)

Streamline's callback for errors of its Present: stored only, never logged from there.

### function `redefinition::LogStreamlineApiErrors`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGenerationDlss.cpp#L41)

The errors stored since the last frame, logged as one line with the last HRESULT.

### function `redefinition::CopyMatrix(sl float4x4 & target ,const float source)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGenerationDlss.cpp#L52)

A row-major matrix of the packet into Streamline's float4x4, row by row.

### function `redefinition::Identity`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGenerationDlss.cpp#L59)

The 4x4 identity, for the constants that have no transform of their own.

### function `redefinition::StatusText(uint32_t status)`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGenerationDlss.cpp#L69)

DLSS-G's status bits in words for the log, "ok" for none; bits the header does not name in hex.

### variable `redefinition::kStatusRetryMs`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGenerationDlss.cpp#L100)

How long a failing status keeps DLSS-G off before it is tried again, and
for how many generating Presents after it comes on a failing status is
not yet held against it: Reflex needs frames to be detected, and a
status read straight after a Present may still be the one before.

### variable `redefinition::kStatusGracePresents`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGenerationDlss.cpp#L101)

(with the comment of the run above)

### function `redefinition::FrameGeneration::UseStreamline(const void * caller)`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGenerationDlss.cpp#L104)

(undocumented)

### function `redefinition::FrameGeneration::PrepareStreamlineLocked(uint32_t frameIndex ,const std function uint32_t & maxFrames ,const char * holdOff)`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGenerationDlss.cpp#L132)

(undocumented)

### function `redefinition::FrameGeneration::StreamlineOffLocked(const char * reason)`

[line 395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGenerationDlss.cpp#L395)

(undocumented)

### function `redefinition::FrameGeneration::NoteDynamicSupportLocked(bool supported ,uint32_t framesMax)`

[line 440](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGenerationDlss.cpp#L440)

(undocumented)

### function `redefinition::FrameGeneration::ReadStreamlineStateLocked`

[line 468](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/FrameGenerationDlss.cpp#L468)

(undocumented)

