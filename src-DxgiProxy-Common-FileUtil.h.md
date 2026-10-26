# src/DxgiProxy/Common/FileUtil.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/FileUtil.h)

### function `redefinition::Narrow(const std wstring & text)`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/FileUtil.h#L11)

UTF-8, for log lines and status texts.

### function `redefinition::ExecutableDirectory`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/FileUtil.h#L14)

The folder of the game's executable, without a trailing backslash.

### function `redefinition::FileVersion(const std wstring & path)`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/FileUtil.h#L17)

"a.b.c.d" from a file's version resource, or empty.

### function `redefinition::FileStamp(const std wstring & path)`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/FileUtil.h#L21)

A file's size and last write time, or a dash where there is none: what
tells a DLL copied in since from the one that was there.

