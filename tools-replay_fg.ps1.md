# tools/replay_fg.ps1

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/replay_fg.ps1)

## script `tools/replay_fg.ps1`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/replay_fg.ps1#L1)

Plays an input dump through frame generation in the proxy harness and measures the
result. The recording is cut to the replay window at once, the rest of the screen
deleted, and the detail of rendered and generated frames printed.

NAME=VALUE pairs set harness variables for this run, e.g. REDEFINITION\_REPLAY\_NO\_JITTER=1.
REDEFINITION\_STREAMLINE\_DIR must name Streamline's DLLs. The replay window has to
stay in front while it runs; otherwise nothing is recorded.

Usage:

tools\\replay\_fg.ps1 &lt;dump folder&gt; [NAME=VALUE ...]

