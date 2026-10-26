# tools/check_docs.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_docs.ps1)

### script `tools/check_docs.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_docs.ps1#L1)

What the pages under docs/ have to hold, and that the version the README and the
status page name is the project's
(docs/development/writing-these-pages.md): links that lead somewhere, paths that
exist, no dash asides, lines that fit, and an opening that says who the page is for.

powershell -NoProfile -ExecutionPolicy Bypass -File tools\\check\_docs.ps1
powershell -NoProfile -ExecutionPolicy Bypass -File tools\\check\_docs.ps1 -Strict

Without -Strict only links and paths fail the run; the style counts are reported.
With it, every rule fails the run.

### function `Fail`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_docs.ps1#L20)

Reports a problem that fails the run.

### function `Style`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/check_docs.ps1#L26)

Reports a style issue, which fails the run only with -Strict.

