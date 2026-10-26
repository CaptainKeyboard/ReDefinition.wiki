# tools/checks/check_key_bindings.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_key_bindings.ps1)

## script `tools/checks/check_key_bindings.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_key_bindings.ps1#L1)

Checks the key bindings outside the game. It runs KeyCombination from the built
DLL on the texts the mods and KSP write, reads the shipped registrations' KEY
blocks, and reads KSP's own bindings from GameSettings.

Runs in Windows PowerShell 5.1 and in PowerShell 7. The KSP folder is taken
from the KspRoot environment variable, as in Directory.Build.props, and
defaults to the Steam location.

Usage:

powershell -NoProfile -ExecutionPolicy Bypass -File tools\\checks\\check\_key\_bindings.ps1

### function `Text`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_key_bindings.ps1#L26)

The text KeyCombination.Parse makes of the string, read and written back as the window shows it.

