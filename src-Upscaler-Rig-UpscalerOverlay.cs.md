# src/Upscaler/Rig/UpscalerOverlay.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerOverlay.cs)

## class `ReDefinition.Upscaler.UpscalerOverlay`

[line 7](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerOverlay.cs#L7)

On the rig's overlay camera: the handlers other mods registered for overlays
fill its buffer as it culls (UpscalerRig.FillOverlay).

### field `ReDefinition.Upscaler.UpscalerOverlay.Rig`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerOverlay.cs#L10)

The rig this camera belongs to, set as the rig makes the camera.

### method `ReDefinition.Upscaler.UpscalerOverlay.OnPreCull`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Rig/UpscalerOverlay.cs#L13)

Has the rig fill the overlay buffer before this camera draws.

