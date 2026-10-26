# src/DxgiProxy/Common/Config.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp)

### variable `redefinition::g_config`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L19)

The settings, the ini's write time they were read at, and when the file was last looked at (once a
second at most).

### variable `redefinition::g_lastWrite`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L20)

(with the comment of the run above)

### variable `redefinition::g_lastCheckTicks`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L21)

(with the comment of the run above)

### variable `redefinition::g_writeLock`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L26)

Held while g\_config is written, and while the folders are copied out
for Unity's render thread (DlssDirectory, AmdUpscalerDirectory, XessDirectory). The
present path, which writes it, reads it without.

### function `redefinition::IniPath`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L29)

ReDefinitionProxy.ini next to the executable.

### function `redefinition::ReadFlag(const wchar_t * key ,const std wstring & file ,bool fallback)`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L35)

A [Proxy] key as 0 or not 0; fallback where the file or the key is missing.

### function `redefinition::ReadFloat(const wchar_t * key ,const std wstring & file ,float fallback)`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L44)

GetPrivateProfileInt cannot read a fraction, and the pacing values are
fractions of a millisecond.

### function `redefinition::ReadFileText(const std wstring & file ,std string & text)`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L58)

The whole file into text, under 16 MB; false where it cannot be read.

### function `redefinition::WriteFileText(const std wstring & file ,const std string & text)`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L77)

The whole of text into the file, replacing it; false on any failure.

### function `redefinition::HasKey(const std wstring & file ,const std string & key)`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L89)

Whether the player's file has the key in [Proxy], whatever its value.

### function `redefinition::LastSection(const std string & text)`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L98)

The last section header in the text, or "" where there is none.

### function `redefinition::CollectDefaults(const std string & templateText ,std vector std pair std string ,std string & defaults)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L120)

The keys of the template's [Proxy] section with their defaults.

### function `redefinition::ReadValue(const std wstring & file ,const wchar_t * section ,const std wstring & key ,std wstring & value)`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L147)

A key's value in a section of a file, and whether the file has the key.

### function `redefinition::RaiseDefaults(const std wstring & file ,const std vector std pair std string ,std string & defaults ,const std vector std string & added ,bool allWritten)`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L163)

The values the proxy wrote into the player's file itself, as it last wrote them,
in a file of its own beside it: ReDefinitionProxy.defaults. Where the player's
file still holds such a value, it is a default of then, not the player's choice,
and a later version's default takes its place; a value the player changed stays.
A key the proxy has no record of counts as its own where it holds today's
default, else as the player's.

### function `redefinition::CompleteIni(const std wstring & file)`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L204)

Every key of the template built into the proxy (ReDefinitionProxy.rc) stands in the
player's file with its default. A file from an earlier version gets the keys added since,
each after the comment above it in the template, and the player's own values stay.
Without a file, the template is written as it is. Where another section than [Proxy] ends
the file, or the file is UTF-16, the keys go into [Proxy] without their comments. Then the
defaults the proxy wrote earlier take this version's (RaiseDefaults).

### function `redefinition::WriteTimeOf(const std wstring & file ,FILETIME & out)`

[line 334](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L334)

The file's last write time into out; false where it cannot be read.

### function `redefinition::TechniqueName(int technique)`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L345)

The ini's word for a frameGenerationTechnique value.

### function `redefinition::ReadTechnique(const std wstring & file)`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L354)

frameGenerationTechnique: auto, fsr, dlss or xess, in any case; anything else
is auto, and said.

### function `redefinition::ReadXessUiMode(const std wstring & file)`

[line 371](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L371)

xessFgUiMode: one of XessUiModeName's names, in any case; anything else is
auto, and said.

### function `redefinition::ReadXessOwnWaitable(const std wstring & file)`

[line 387](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L387)

xessFgOwnWaitable: auto, 0 or 1; anything else is auto, and said.

### function `redefinition::ReadXessBadConstants(const std wstring & file)`

[line 401](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L401)

xessFgBadConstants: skip, fix or pass, in any case; anything else is skip, and said.

### function `redefinition::ReadDlssgMode(const std wstring & file)`

[line 416](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L416)

dlssgMode: on or dynamic, in any case; anything else is on, and said.

### function `redefinition::ReadDlssgUiAlpha(const std wstring & file)`

[line 431](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L431)

dlssgUiAlpha: binary or minimal, in any case; anything else is binary, and said.

### function `redefinition::ReadRrPath(const std wstring & file)`

[line 446](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L446)

rrPath: auto, streamline or ngx, in any case; anything else is auto, and said.

### function `redefinition::Describe(const ProxyConfig & c)`

[line 460](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L460)

(documented at its other declaration)

### function `redefinition::ReadInto(ProxyConfig & target ,const std wstring & file)`

[line 545](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L545)

Every setting from the file into target, the defaults for what it lacks.

### function `redefinition::Config`

[line 683](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L683)

The settings as last read; the present path re-reads them, others read without a lock.

### function `redefinition::LoadConfig`

[line 689](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L689)

Reads the ini at load, adding the settings it lacks with their defaults, and logs what it holds.

### function `redefinition::DlssDirectory`

[line 703](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L703)

(documented at its other declaration)

### function `redefinition::AmdUpscalerDirectory`

[line 710](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L710)

amdUpscalerDirectory, copied under the lock the settings are written under.

### function `redefinition::XessDirectory`

[line 717](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L717)

xessDirectory, copied under the lock the settings are written under.

### function `redefinition::StreamlineDirectory`

[line 726](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L726)

From the file itself: asked once per swapchain, which can be made before
the present path has re-read an ini written after the proxy loaded. Into a
buffer of its own -- g\_config is read by other threads without the lock.

### function `redefinition::FrameGenerationTechniqueAsked`

[line 734](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L734)

As StreamlineDirectory: from the file, once per swapchain.

### function `redefinition::ConfigAsked`

[line 741](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L741)

As StreamlineDirectory: from the file, once per swapchain, into a copy of its
own.

### function `redefinition::XessUiModeName(int mode)`

[line 749](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L749)

The ini's word for an xessFgUiMode value; auto for one out of range.

### function `redefinition::DlssgModeName(int mode)`

[line 758](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L758)

The ini's word for a dlssgMode value: on or dynamic.

### function `redefinition::DlssgUiAlphaName(int alpha)`

[line 764](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L764)

The ini's word for a dlssgUiAlpha value: binary or minimal.

### function `redefinition::RayReconstructionPathAsked`

[line 770](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L770)

As StreamlineDirectory: from the file, once per swapchain.

### function `redefinition::XessBadConstantsName(int mode)`

[line 776](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L776)

The ini's word for a xessFgBadConstants value: skip, fix or pass.

### function `redefinition::RrPathName(int path)`

[line 782](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L782)

The ini's word for an rrPath value: auto, streamline or ngx.

### function `redefinition::XessFgDirectory`

[line 788](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L788)

As StreamlineDirectory: from the file, once per swapchain.

### function `redefinition::ReloadConfigIfChanged(bool & rebuild)`

[line 795](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Common/Config.cpp#L795)

(documented at its other declaration)

