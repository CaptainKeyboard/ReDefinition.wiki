# src/DxgiProxy/Diagnostics/ScreenRecorder.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.h)

### variable `ID3D11DeviceContext`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.h#L7)

Declared only: the recorder takes them as pointers.

### variable `ID3D11Texture2D`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.h#L8)

(with the comment of the run above)

### function `redefinition::StartScreenRecording(int frames ,const std wstring & folder)`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.h#L19)

Records what the monitor showed, frame by frame, generated frames included. Frame generation's
frames are presented by its own swapchain and never pass the game. Only the desktop's own copy
of the screen holds them (DXGI desktop duplication). The recording is a cut-out around the
middle of the game window, as PNG files in a folder of their own under folder.

Runs in a thread of its own; false where a recording already runs. Where Windows refuses the
desktop's copy, the game's own frames are recorded instead (RecordBackBuffer).

### function `redefinition::RecordBackBuffer(ID3D11DeviceContext * context ,ID3D11Texture2D * backBuffer)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.h#L26)

At each Present, with the game's device context and backbuffer: takes the frame when a
recording of the game's frames runs, and reads the taken ones back, one a Present, once all
are taken. Windows can refuse the desktop's copy, as in an exclusive fullscreen mode at
another size than the desktop's. The frames frame generation makes are then not among the
recorded ones.

### function `redefinition::NoteGamePresent(uint32_t gameFrame)`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.h#L35)

At each Present with frame generation attached, while a recording runs. It notes the time and
which of the game's frames is presented, by Unity's frame count, as the packet and every dump
give it. The file frames.txt gives each frame's present time and how many frames the desktop
composed since the one before. It names for each recorded frame the game's frame presented
last before it. A frame frame generation made between two of the game's frames is shown after
the newer one's Present, so it carries the newer one's number too. The file presents.txt
lists every Present.

### function `redefinition::ScreenRecordingState`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Diagnostics/ScreenRecorder.h#L39)

The last recording's outcome for the log and the diagnostics window: "running",
"done: &lt;folder&gt;", or why it failed.

