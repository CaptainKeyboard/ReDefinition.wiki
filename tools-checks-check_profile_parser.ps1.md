# tools/checks/check_profile_parser.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_profile_parser.ps1)

## script `tools/checks/check_profile_parser.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_profile_parser.ps1#L1)

Checks the graphics profile reader outside the game. It runs KSP's own
ConfigNode.Parse, then GraphicsProfile.FromConfigNode from the built DLL, on
profiles with one mistake of each kind the reader has to survive.

Runs in Windows PowerShell 5.1 and in PowerShell 7. The KSP folder is taken
from the KspRoot environment variable, as in Directory.Build.props, and
defaults to the Steam location.

Usage:

powershell -NoProfile -ExecutionPolicy Bypass -File tools\\checks\\check\_profile\_parser.ps1

### function `Has`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_profile_parser.ps1#L21)

Whether exactly one entry of the list matches the wildcard pattern: a problem reported once.

### function `Read-Profile`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_profile_parser.ps1#L29)

GraphicsProfile.FromConfigNode on the GRAPHICS\_PROFILE in the text; the node and the problems stay in $callArgs.

### function `Read-Mod`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_profile_parser.ps1#L61)

ModRegistration.FromConfigNode on the MOD\_SETTINGS in the text; the node and the problems stay in $callArgs.

