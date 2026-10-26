# tools/check_bundled_mods.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_bundled_mods.ps1)

### script `tools/check_bundled_mods.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_bundled_mods.ps1#L1)

Checks the bundled mods outside the game: loads the installed graphics mods,
then reads every registration in GameData\\ReDefinition\\Mods and builds its mod
with the built DLL -- the reader and the registry the game runs -- and
reports whether it found every member it needs, which settings it offers,
the rows, defaults and requirements it derives from them, and whether the
assembly it takes toolbar buttons from is the one the mod's button lives in.
Nothing is read from or written to the mods: their objects do not exist
outside the game.

powershell -NoProfile -ExecutionPolicy Bypass -File tools\\check\_bundled\_mods.ps1

Runs in Windows PowerShell 5.1 and in PowerShell 7. The KSP folder is taken
from the KspRoot environment variable, as in Directory.Build.props, and
defaults to the Steam location.

### function `Internal`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_bundled_mods.ps1#L52)

A property the framework keeps internal: PowerShell sees public members only.

### function `As-Mods`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_bundled_mods.ps1#L103)

The mods as an IBundledMod[] -- an IList&lt;IBundledMod&gt;, as the framework's
methods take them.

### function `Registration-Of`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_bundled_mods.ps1#L144)

The registration read from the shipped files under this id (case-sensitive), or null.

### function `Setting-Of`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_bundled_mods.ps1#L149)

The setting of that name in the registration of that id, or null where either is missing.

### function `Kind-Of`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_bundled_mods.ps1#L302)

The kind of a registered setting (Quality, Taste ...) as a string, or null where it is not registered.

### function `Refusal`

[line 309](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_bundled_mods.ps1#L309)

Why a profile may not set the mod's key to the value: no such setting, not a quality setting, or what
ProfileApplier.Refusal says; null where it may, or where the mod is neither installed nor has settings.

### function `Call`

[line 451](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_bundled_mods.ps1#L451)

A conversion that throws must fail its check, not skip it: without this the
statement would end and the script still report all checks passed.

### function `Check-Registrations`

[line 555](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_bundled_mods.ps1#L555)

Reads and builds the MOD\_SETTINGS nodes from $label, expects at least $atLeast without a problem, and for each
installed mod among them that it finds every member and has a default the game takes for every setting.

### function `Build-Registered`

[line 598](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_bundled_mods.ps1#L598)

Reads and builds the registrations in the config text; their problems land in $script:caseProblems.

### function `Case-Mod`

[line 606](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_bundled_mods.ps1#L606)

The text of a test registration of Waterfall's settings under the name, holding the SETTING bodies given.

### function `Case-Setting`

[line 608](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_bundled_mods.ps1#L608)

The text of a SETTING on Waterfall.Settings' member of the name, with further lines in $more.

