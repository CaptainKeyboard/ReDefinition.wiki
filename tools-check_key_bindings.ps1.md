# tools/check_key_bindings.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_key_bindings.ps1)

### script `tools/check_key_bindings.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_key_bindings.ps1#L1)

Checks the key bindings outside the game: KeyCombination from the built DLL on
the texts the mods and KSP write, the shipped registrations' KEY blocks, and
KSP's own bindings read from GameSettings.

powershell -NoProfile -ExecutionPolicy Bypass -File tools\\check\_key\_bindings.ps1

Runs in Windows PowerShell 5.1 and in PowerShell 7. The KSP folder is taken
from the KspRoot environment variable, as in Directory.Build.props, and
defaults to the Steam location.

### function `Text`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_key_bindings.ps1#L24)

The text KeyCombination.Parse makes of the string, read and written back as the window shows it.

