# src/DxgiProxy/Diagnostics/ScreenRecorder.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp)

## struct `redefinition::BackBufferFrame`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L49)

The game's frames, where the desktop's copy is refused (RecordBackBuffer).

### field `redefinition::BackBufferFrame::staging`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L52)

The frame's copy for reading back, its present time, and its pixels once read.

### field `redefinition::BackBufferFrame::presentTime`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L53)

(with the comment of the run above)

### field `redefinition::BackBufferFrame::pixels`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L54)

(with the comment of the run above)

### variable `redefinition::kCutWidth`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L42)

The cut-out's size at most, around the middle of the window, and the most frames one recording takes.

### variable `redefinition::kCutHeight`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L43)

(with the comment of the run above)

### variable `redefinition::kMaxFrames`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L44)

(with the comment of the run above)

### variable `redefinition::g_backLock`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L57)

The recording of the game's frames: frames still to take, the next taken one to read back, and the folder.

### variable `redefinition::g_backWanted`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L58)

(with the comment of the run above)

### variable `redefinition::g_backRead`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L59)

(with the comment of the run above)

### variable `redefinition::g_backFolder`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L60)

(with the comment of the run above)

### variable `redefinition::g_backFrames`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L63)

Never destroyed, as FrameGeneration::Get: its staging textures would otherwise
be released while the DLL unloads at the process's end, under the loader lock.

### variable `redefinition::g_backFormat`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L64)

(with the comment of the run above)

### variable `redefinition::g_backSourceWidth`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L66)

The backbuffer's size, and that of the cut-out taken of it.

### variable `redefinition::g_backWidth`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L67)

(with the comment of the run above)

### variable `redefinition::g_backProgress`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L70)

Frames taken or read back so far, for the watch over a recording whose
Presents stop (Record).

### variable `redefinition::g_presentLock`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L72)

The game's Presents while a recording runs (NoteGamePresent): time, frame.

### variable `redefinition::g_presents`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L73)

(with the comment of the run above)

### function `redefinition::GameFrameAt(const std vector std pair LONGLONG ,uint32_t & presents ,LONGLONG time)`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L76)

The game's frame presented last at or before time, or 0 where none was noted.

### function `redefinition::TakePresents`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L89)

The Presents noted so far, taken out of the shared list.

### function `redefinition::WritePresents(const std wstring & folder ,const std vector std pair LONGLONG ,uint32_t & presents ,LONGLONG frequency)`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L98)

The noted Presents into presents.txt in the folder: each one's time in milliseconds and the game's frame.

### variable `redefinition::g_stateLock`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L118)

The state the status reports, under its own lock.

### variable `redefinition::g_state`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L119)

(with the comment of the run above)

### function `redefinition::SetState(const std string & state)`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L122)

What the recorder last did, for the status (ScreenRecordingState).

### function `redefinition::Encode(float linear)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L129)

Linear 0 to 1 as an sRGB byte; NaN as 0.

### function `redefinition::ToBgra8(DXGI_FORMAT format ,const uint8_t * source ,uint8_t * target ,UINT width)`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L138)

A row of the desktop in BGRA8 from the format duplication hands it in: an HDR
desktop (scRGB half floats, linear with 1.0 at 80 nits) or a 10-bit one.

### function `redefinition::WritePng(IWICImagingFactory * wic ,const std wstring & path ,const uint8_t * pixels ,UINT width ,UINT height ,UINT pitch)`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L167)

A BGRA8 image into a PNG file at path through WIC; false where any step fails.

### function `redefinition::Record(int frames ,std wstring folder ,HWND window)`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L188)

The recording thread: the desktop duplicated on the window's monitor and the cut-out of each frame written
as a PNG, or the game's frames through RecordBackBuffer where duplication is refused; its end in the state.

### function `redefinition::StartScreenRecording(int frames ,const std wstring & folder)`

[line 482](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L482)

(documented at its other declaration)

### function `redefinition::NoteGamePresent(uint32_t gameFrame)`

[line 512](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L512)

(documented at its other declaration)

### function `redefinition::RecordBackBuffer(ID3D11DeviceContext * context ,ID3D11Texture2D * backBuffer)`

[line 525](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L525)

(documented at its other declaration)

### function `redefinition::ScreenRecordingState`

[line 673](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.cpp#L673)

(documented at its other declaration)

