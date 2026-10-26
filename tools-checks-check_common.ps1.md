# tools/checks/check_common.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_common.ps1)

## script `tools/checks/check_common.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_common.ps1#L1)

Shared by the check scripts. It sets $repo, $kspRoot (the KspRoot environment
variable, as in Directory.Build.props, by default the Steam location), $managed
and $gameData, resolves KSP's assemblies, and gives Expect. A script
dot-sources it at its top:

. ([IO.Path]::Combine($PSScriptRoot, 'check\_common.ps1'))

### function `Expect`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_common.ps1#L46)

Prints PASS or FAIL for one assertion and counts the failures; the cause in $lastThrow follows a failure.

