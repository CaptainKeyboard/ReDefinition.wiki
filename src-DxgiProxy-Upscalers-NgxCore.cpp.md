# src/DxgiProxy/Upscalers/NgxCore.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.cpp)

### variable `redefinition::g_coreMutex`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.cpp#L14)

The driver's NGX core once loaded, and the lock its loading takes.

### variable `redefinition::g_core`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.cpp#L15)

(with the comment of the run above)

### function `redefinition::NgxCorePath`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.cpp#L18)

Where the driver registers its NGX core, empty without one.

### function `redefinition::NgxMutex`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.cpp#L41)

(documented at its other declaration)

### function `redefinition::NgxCoreModule(std string & error ,bool & stable)`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.cpp#L48)

(documented at its other declaration)

### function `redefinition::NgxCoreRegistered`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.cpp#L68)

(documented at its other declaration)

### function `redefinition::NgxLog(const char * message ,int ,int)`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.cpp#L75)

(documented at its other declaration)

### function `redefinition::ResetNgxLog`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.cpp#L88)

NgxLog's line count back to 0: the next start is logged in full.

### function `redefinition::NgxHex(uint32_t value)`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.cpp#L94)

An NGX result as eight hexadecimal digits, for messages.

### function `redefinition::NgxSize(unsigned int width ,unsigned int height)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.cpp#L102)

A size as "1920x1080", for messages.

### function `redefinition::NgxSearch::Set(const std vector std wstring & folders)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.cpp#L108)

The folders taken, without empty ones and those already there (case ignored), and pointers to them.

### function `redefinition::NgxSearch::Info`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.cpp#L125)

The common info NGX's init takes: these folders, and its log into the proxy's alone.

### function `redefinition::NgxSearch::Where`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.cpp#L138)

(documented at its other declaration)

### function `redefinition::LoadedNgxModule(const wchar_t * name)`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.cpp#L146)

(documented at its other declaration)

