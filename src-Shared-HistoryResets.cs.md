# src/Shared/HistoryResets.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HistoryResets.cs)

### class `ReDefinition.Shared.HistoryResets`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HistoryResets.cs#L11)

Which frames reset the temporal history, and for whom (SharedFrame).

A reason decided when the frame begins -- a camera cut found before its first
scene camera, or a mod's request made before -- resets the upscaler and frame
generation and reaches every mod in the same frame. One found while the frame
renders resets the upscaler and frame generation at the frame's end, and
reaches the mods, whose effects in this frame already rendered, in the next:
there without a second reset of the upscaler.

### field `ReDefinition.Shared.HistoryResets.requested`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HistoryResets.cs#L14)

A mod's request not yet taken, and the reason found at a frame's end that the next Begin hands to the mods.

### field `ReDefinition.Shared.HistoryResets.carried`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HistoryResets.cs#L15)

(with the comment of the run above)

### method `ReDefinition.Shared.HistoryResets.Request(string)`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HistoryResets.cs#L18)

A mod's cut; the first reason until the reset is decided.

### method `ReDefinition.Shared.HistoryResets.Begin(string,string,string)`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HistoryResets.cs#L24)

When the frame begins, with the camera cut found then, or null.

### method `ReDefinition.Shared.HistoryResets.Late(string)`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HistoryResets.cs#L35)

At the frame's end, with the camera cut found then, or null: the reason the
upscaler resets for in addition to Begin's, which the next frame's Begin
hands to the mods.

### method `ReDefinition.Shared.HistoryResets.Take`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Shared/HistoryResets.cs#L44)

Hands over the pending request, or null, and clears it.

