# src/DxgiProxy/Upscalers/NgxCore.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h)

## struct `redefinition::NgxParameters`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L42)

NGX's parameter map. The driver implements it; what has to agree is the
order of the virtual functions, which follows NVIDIA's declaration.

### function `redefinition::NgxParameters::Set(const char * name ,unsigned long long value)`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L45)

A value under name, as an unsigned 64-bit integer.

### function `redefinition::NgxParameters::Set(const char * name ,float value)`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L47)

Stores a float value under the given name in the parameter map.

### function `redefinition::NgxParameters::Set(const char * name ,double value)`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L49)

Stores a double value under the given name in the parameter map.

### function `redefinition::NgxParameters::Set(const char * name ,unsigned int value)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L51)

Stores an unsigned int value under the given name in the parameter map.

### function `redefinition::NgxParameters::Set(const char * name ,int value)`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L53)

Stores an int value under the given name in the parameter map.

### function `redefinition::NgxParameters::Set(const char * name ,ID3D11Resource * value)`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L55)

Stores a Direct3D 11 resource under the given name in the parameter map.

### function `redefinition::NgxParameters::Set(const char * name ,ID3D12Resource * value)`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L57)

Stores a Direct3D 12 resource under the given name in the parameter map.

### function `redefinition::NgxParameters::Set(const char * name ,void * value)`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L59)

A value under name, as an untyped pointer.

### function `redefinition::NgxParameters::Get(const char * name ,unsigned long long * value)`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L61)

The value under name as an unsigned 64-bit integer; an NGX result, failed where it has none.

### function `redefinition::NgxParameters::Get(const char * name ,float * value)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L63)

The value under name as a float; an NGX result.

### function `redefinition::NgxParameters::Get(const char * name ,double * value)`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L65)

The value under name as a double; an NGX result.

### function `redefinition::NgxParameters::Get(const char * name ,unsigned int * value)`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L67)

The value under name as an unsigned int; an NGX result.

### function `redefinition::NgxParameters::Get(const char * name ,int * value)`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L69)

The value under name as an int; an NGX result.

### function `redefinition::NgxParameters::Get(const char * name ,ID3D11Resource * * value)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L71)

The value under name as a Direct3D 11 resource; an NGX result.

### function `redefinition::NgxParameters::Get(const char * name ,ID3D12Resource * * value)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L73)

The value under name as a Direct3D 12 resource; an NGX result.

### function `redefinition::NgxParameters::Get(const char * name ,void * * value)`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L75)

The value under name as an untyped pointer; an NGX result.

### function `redefinition::NgxParameters::Reset`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L77)

Every value in the map cleared.

## struct `redefinition::NgxPathList`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L81)

NVSDK\_NGX\_PathListInfo: the folders NGX searches for a feature's DLL.

### field `redefinition::NgxPathList::path`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L84)

The folders, as wide strings, and how many there are.

### field `redefinition::NgxPathList::length`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L85)

(with the comment of the run above)

## struct `redefinition::NgxLoggingInfo`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L92)

NVSDK\_NGX\_FeatureCommonInfo's logging: where NGX's log lines go.

### field `redefinition::NgxLoggingInfo::callback`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L96)

The callback, the least level it is called for, and whether NGX's own sinks (nvngx.log, the console)
are switched off.

### field `redefinition::NgxLoggingInfo::minimumLevel`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L97)

(with the comment of the run above)

### field `redefinition::NgxLoggingInfo::disableOtherSinks`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L98)

(with the comment of the run above)

## struct `redefinition::NgxCommonInfo`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L102)

NVSDK\_NGX\_FeatureCommonInfo, handed to NGX's init.

### field `redefinition::NgxCommonInfo::pathList`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L105)

The search folders, a pointer NGX reserves (null), and the logging.

### field `redefinition::NgxCommonInfo::internalData`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L106)

(with the comment of the run above)

### field `redefinition::NgxCommonInfo::logging`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L107)

(with the comment of the run above)

## struct `redefinition::NgxSearch`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L149)

The folders NGX searches for a feature's DLL, and the common info that hands
them over with the logging. Kept alive for as long as NGX runs on the device.

### field `redefinition::NgxSearch::paths`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L152)

The folders, and the pointers to their characters NgxPathList hands NGX.

### field `redefinition::NgxSearch::pointers`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L153)

(with the comment of the run above)

### function `redefinition::NgxSearch::Set(const std vector std wstring & folders)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L156)

The folders taken, without empty ones and those already there (case ignored), and pointers to them.

### function `redefinition::NgxSearch::Info`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L158)

The common info NGX's init takes: these folders, and its log into the proxy's alone.

### function `redefinition::NgxSearch::Where`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L160)

"a or b", for messages.

### variable `ID3D11Resource`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L12)

Only as pointer types in NGX's parameter map.

### variable `ID3D12Resource`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L13)

(with the comment of the run above)

### variable `redefinition::kNgxFeatureNotSupported`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L25)

NVSDK\_NGX\_Result\_FAIL\_FeatureNotSupported: the feature does not run on this GPU or driver.

### function `redefinition::NgxFailed(uint32_t result)`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L27)

Whether an NGX result is a failure: NVSDK\_NGX\_FAILED, the 0xBAD00000 range.

### variable `redefinition::kNgxVersionApi`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L30)

NVSDK\_NGX\_VERSION\_API\_MACRO, NVSDK\_NGX\_ENGINE\_TYPE\_CUSTOM, NVSDK\_NGX\_LOGGING\_LEVEL\_ON.

### variable `redefinition::kNgxEngineCustom`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L31)

(with the comment of the run above)

### variable `redefinition::kNgxLoggingOn`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L32)

(with the comment of the run above)

### variable `redefinition::kNgxFlagIsHdr`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L35)

NVSDK\_NGX\_DLSS\_Feature\_Flags.

### variable `redefinition::kNgxFlagMotionVectorsLowRes`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L36)

(with the comment of the run above)

### variable `redefinition::kNgxFlagDepthInverted`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L37)

(with the comment of the run above)

### variable `redefinition::kNgxFlagAutoExposure`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L38)

(with the comment of the run above)

### type `redefinition::NgxLogCallback`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L89)

NGX's logging callback: the message, its level and the component that sent it.

### type `redefinition::NgxGetParametersFn`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L111)

NVSDK\_NGX\_\*\_GetCapabilityParameters: a parameter map the driver allocates.

### type `redefinition::NgxDestroyParametersFn`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L113)

NVSDK\_NGX\_\*\_DestroyParameters: a map from GetCapabilityParameters let go.

### type `redefinition::NgxReleaseFeatureFn`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L115)

NVSDK\_NGX\_\*\_ReleaseFeature: a feature handle let go.

### type `redefinition::NgxOptimalSettingsFn`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L118)

The function a map holds under DLSSOptimalSettingsCallback: the render sizes for the output size and
quality.

### function `redefinition::NgxMutex`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L124)

"The NGX API is not thread safe. The client application must ensure that
thread safety is enforced as needed" (DLSS Programming Guide 5.2.4). One lock
for every call into NGX, whichever device: Super Resolution's on Unity's
render thread, Ray Reconstruction's under the raytracing's lock.

### function `redefinition::NgxCoreModule(std string & error ,bool & stable)`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L130)

The driver's NGX core, loaded once for the process: the folder in NGXPath
(HKLM\\SYSTEM\\CurrentControlSet\\Services\\nvlddmkm\\NGXCore), which holds
\_nvngx.dll. Null with the reason in error; stable is set where that stands
until the driver changes (no NGX registered at all).

### function `redefinition::NgxCoreRegistered`

[line 134](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L134)

Whether the driver registers an NGX core at all, without loading it; asked of
the registry once.

### function `redefinition::NgxLog(const char * message ,int level ,int component)`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L138)

NGX's log lines into the proxy's log: everything NGX says about a start and
its features, then quiet until the next ResetNgxLog.

### function `redefinition::ResetNgxLog`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L140)

NgxLog's line count back to 0: the next start is logged in full.

### function `redefinition::NgxHex(uint32_t value)`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L143)

An NGX result as eight hexadecimal digits, for messages.

### function `redefinition::NgxSize(unsigned int width ,unsigned int height)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L145)

A size as "1920x1080", for messages.

### function `redefinition::LoadedNgxModule(const wchar_t * name)`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Upscalers/NgxCore.h#L165)

The version and path of a feature DLL the core loaded, by its file name, for
the log.

