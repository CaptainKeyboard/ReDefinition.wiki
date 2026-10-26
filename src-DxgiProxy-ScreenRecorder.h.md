# src/DxgiProxy/ScreenRecorder.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ScreenRecorder.h)

### variable `ID3D11DeviceContext`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ScreenRecorder.h#L7)

Declared only: the recorder takes them as pointers.

### variable `ID3D11Texture2D`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ScreenRecorder.h#L8)

(with the comment of the run above)

### function `redefinition::StartScreenRecording(int frames ,const std wstring & folder)`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ScreenRecorder.h#L23)

What the monitor showed, frame by frame, generated frames included: frame
generation's frames are presented by its own swapchain and never pass the game,
so only the desktop's own copy of the screen holds them (DXGI desktop
duplication). A cut-out around the middle of the game window, into PNG files in
a folder of their own under folder, with frames.txt giving each frame's present
time and how many frames the desktop composed since the one before.

Runs in a thread of its own; false where a recording already runs. Where Windows
refuses the desktop's copy -- an exclusive fullscreen mode at another size than the
desktop's, say -- the game's own frames are recorded instead, as Present gets them
(RecordBackBuffer): the frames frame generation makes are then not among them.

### function `redefinition::RecordBackBuffer(ID3D11DeviceContext * context ,ID3D11Texture2D * backBuffer)`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ScreenRecorder.h#L28)

At each Present, with the game's device context and backbuffer: takes the frame
when a recording of the game's frames runs, and reads the taken ones back, one a
Present, once all are taken.

### function `redefinition::NoteGamePresent(uint32_t gameFrame)`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ScreenRecorder.h#L36)

At each Present with frame generation attached, while a recording runs: when, and
which of the game's frames (Unity's frame count, as the packet and every dump give
it). frames.txt then names for each recorded frame the game's frame presented last
before it -- a frame frame generation made between two of the game's frames is
shown after the newer one's Present, so it carries the newer one's number too --
and presents.txt lists every Present.

### function `redefinition::ScreenRecordingState`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/ScreenRecorder.h#L40)

The last recording's outcome for the log and the Debug tab: "running",
"done: &lt;folder&gt;", or why it failed.

