# tools/check_common.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_common.ps1)

### script `tools/check_common.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_common.ps1#L1)

Shared by the check scripts, dot-sourced at their top:

. ([IO.Path]::Combine($PSScriptRoot, 'check\_common.ps1'))

Sets $repo, $kspRoot (the KspRoot environment variable, as in
Directory.Build.props, by default the Steam location), $managed and $gameData,
resolves KSP's assemblies, and gives Expect.

### function `Expect`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_common.ps1#L47)

Prints PASS or FAIL for one assertion and counts the failures; the cause in $lastThrow follows a failure.

