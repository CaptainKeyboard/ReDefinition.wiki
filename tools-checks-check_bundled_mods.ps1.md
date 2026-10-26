# tools/checks/check_bundled_mods.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_bundled_mods.ps1)

## script `tools/checks/check_bundled_mods.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_bundled_mods.ps1#L1)

Checks the bundled mods outside the game. It loads the installed graphics mods,
then reads every registration in GameData\\ReDefinition\\Mods and builds its mod
with the built DLL, the reader and the registry the game runs. It reports
whether it found every member it needs, and which settings it offers. It
reports the rows, defaults and requirements it derives from them. It also
reports whether the assembly it takes toolbar buttons from is the one the
mod's button lives in. Nothing is read from or written to the mods: their
objects do not exist outside the game.

Runs in Windows PowerShell 5.1 and in PowerShell 7. The KSP folder is taken
from the KspRoot environment variable, as in Directory.Build.props, and
defaults to the Steam location.

Usage:

powershell -NoProfile -ExecutionPolicy Bypass -File tools\\checks\\check\_bundled\_mods.ps1

### function `Internal`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_bundled_mods.ps1#L54)

A property the framework keeps internal: PowerShell sees public members only.

### function `As-Mods`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_bundled_mods.ps1#L105)

The mods as an IBundledMod[] -- an IList&lt;IBundledMod&gt;, as the framework's
methods take them.

### function `Registration-Of`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_bundled_mods.ps1#L146)

The registration read from the shipped files under this id (case-sensitive), or null.

### function `Setting-Of`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_bundled_mods.ps1#L151)

The setting of that name in the registration of that id, or null where either is missing.

### function `Kind-Of`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_bundled_mods.ps1#L304)

The kind of a registered setting (Quality, Taste ...) as a string, or null where it is not registered.

### function `Refusal`

[line 311](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_bundled_mods.ps1#L311)

Why a profile may not set the mod's key to the value: no such setting, not a quality setting, or what
ProfileApplier.Refusal says; null where it may, or where the mod is neither installed nor has settings.

### function `Call`

[line 453](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_bundled_mods.ps1#L453)

A conversion that throws must fail its check, not skip it: without this the
statement would end and the script still report all checks passed.

### function `Check-Registrations`

[line 557](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_bundled_mods.ps1#L557)

Reads and builds the MOD\_SETTINGS nodes from $label, expects at least $atLeast without a problem, and for each
installed mod among them that it finds every member and has a default the game takes for every setting.

### function `Build-Registered`

[line 600](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_bundled_mods.ps1#L600)

Reads and builds the registrations in the config text; their problems land in $script:caseProblems.

### function `Case-Mod`

[line 608](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_bundled_mods.ps1#L608)

The text of a test registration of Waterfall's settings under the name, holding the SETTING bodies given.

### function `Case-Setting`

[line 610](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_bundled_mods.ps1#L610)

The text of a SETTING on Waterfall.Settings' member of the name, with further lines in $more.

