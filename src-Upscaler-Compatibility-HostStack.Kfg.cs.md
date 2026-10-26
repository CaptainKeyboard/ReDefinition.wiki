# src/Upscaler/Compatibility/HostStack.Kfg.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Kfg.cs)

## class `ReDefinition.Upscaler.HostStack`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Kfg.cs#L13)

Kerbal Frame Generator (HostStack).

### method `ReDefinition.Upscaler.HostStack.DisableKfg`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Kfg.cs#L16)

Switches Kerbal Frame Generator's blend off for this run and remembers in kfgFound whether it was on.

### method `ReDefinition.Upscaler.HostStack.RestoreKfg`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Upscaler/Compatibility/HostStack.Kfg.cs#L36)

Back on only if it was found on at any point (kfgFound) and still
holds the off written here. The switch is written only by KFG's initializer and
the player's toggle (KSR2\_UI\_Controller.cs), so that follows the
player.

