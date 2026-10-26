# tools/checks/check_docs.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_docs.ps1)

## script `tools/checks/check_docs.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_docs.ps1#L1)

Checks what the pages under docs/ have to hold (docs/development/writing-these-pages.md):
links that lead somewhere, paths that exist, no dash asides, lines that fit, and an
opening that says who the page is for. It also checks that the version the README and
the status page name is the project's.

Without -Strict only links and paths fail the run; the style counts are reported.
With it, every rule fails the run.

Usage:

powershell -NoProfile -ExecutionPolicy Bypass -File tools\\checks\\check\_docs.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File tools\\checks\\check\_docs.ps1 -Strict

### function `Fail`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_docs.ps1#L22)

Reports a problem that fails the run.

### function `Style`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/check_docs.ps1#L28)

Reports a style issue, which fails the run only with -Strict.

