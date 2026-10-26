# tools/checks/audit_ffx_fields.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/audit_ffx_fields.py)

## module `tools/checks/audit_ffx_fields.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/audit_ffx_fields.py#L1)

Checks that every field of the FidelityFX descriptors the proxy fills is accounted for.

A `= {}` initialiser leaves an unset field without a compiler warning, a runtime
error or a log line -- `frameGenerationCallback`, without which the swapchain
never asks for an interpolated frame, or the camera basis vectors PrepareV2
requires. Every field of the descriptors is enumerated from the vendored headers
and matched against what FrameGeneration\*.cpp assign. A field left out is listed
below with its reason, or this fails.

Usage:  python tools/checks/audit\_ffx\_fields.py

### function `read`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/audit_ffx_fields.py#L56)

The file's text, undecodable bytes replaced.

### function `fields_of`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/audit_ffx_fields.py#L61)

The field names of the structure in the header, in order, without its header member; exits if it is missing.

### function `without_comments`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/audit_ffx_fields.py#L79)

The C++ text with its block and line comments removed, so a field named in a comment does not count.

### function `assigned`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/audit_ffx_fields.py#L85)

Whether the code assigns the field: prefix.name, or an element of it, on the
    left of an equals sign. A longer field name, a comparison or a comment does not
    count.

### function `main`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/checks/audit_ffx_fields.py#L93)

Print every field of each descriptor as set, left unset with its reason, or missing; 1 if any is missing.

