# tools/check_foreign_code.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_foreign_code.ps1)

### script `tools/check_foreign_code.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_foreign_code.ps1#L1)

Checks what ReDefinition takes for granted about other mods' code
(src/Core/ForeignAssumptions.cs) against the mods installed, outside the game:
loads their assemblies and the built DLL, and evaluates every assumption --
whether the types, methods, fields and string literals it names are there, and
whether the methods it rests on are the code it was checked against
(their fingerprints) or the versions it was.

powershell -NoProfile -ExecutionPolicy Bypass -File tools\\check\_foreign\_code.ps1

Per assumption: PASS where it is verified or its mod is not installed; FAIL
where something it names is missing, or its code or version changed -- with
the installed fingerprint, to add to the catalogue once the new code has been
read. Exit code: the number of FAILs.

Runs in Windows PowerShell 5.1 and in PowerShell 7. The KSP folder is taken
from the KspRoot environment variable, as in Directory.Build.props, and
defaults to the Steam location.

### function `Get`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_foreign_code.ps1#L38)

The value of a property, or else of a field, of that name on the object, public or not.

