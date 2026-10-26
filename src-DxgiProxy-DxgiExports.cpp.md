# src/DxgiProxy/DxgiExports.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp)

### variable `g_realDxgi`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L32)

The system dxgi.dll once loaded, and the once flags of loading it and patching the factory vtable.

### variable `g_loadOnce`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L33)

(with the comment of the run above)

### variable `g_hookOnce`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L34)

(with the comment of the run above)

### type `CreateSwapChainForHwndFn`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L37)

The signature of IDXGIFactory2::CreateSwapChainForHwnd as a vtable entry.

### variable `g_originalCreateSwapChainForHwnd`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L42)

The factory's own CreateSwapChainForHwnd, which the hook falls through to.

### function `LoadRealDxgi`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L45)

The system dxgi.dll from System32, loaded once by full path, never freed.

### function `ExportOf(HMODULE module ,const char * name)`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L66)

An export of the system dxgi.dll, read from its export table rather than
through GetProcAddress: a tool that hooks GetProcAddress -- RenderDoc does
-- hands back its own CreateDXGIFactory\*, which calls the first dxgi.dll in
the process, this one, which asks GetProcAddress again: without end (seen
under renderdoccmd, where the process ended right after loading the system
dxgi.dll). Null for a forwarded export or a name not there.

### function `RealProc(const char * name)`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L96)

An export of the system dxgi.dll as type T, loading it first; GetProcAddress where the export table has
none of that name; null without the system library.

### function `HookedCreateSwapChainForHwnd(IDXGIFactory2 * factory ,IUnknown * device ,HWND hwnd ,const DXGI_SWAP_CHAIN_DESC1 * desc ,const DXGI_SWAP_CHAIN_FULLSCREEN_DESC * fullscreenDesc ,IDXGIOutput * restrictToOutput ,IDXGISwapChain1 * * swapChain)`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L111)

The replacement. Anything that fails falls through to the original, and the
game renders as without the proxy.

### function `HookFactory(IDXGIFactory2 * factory)`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L177)

The vtable is patched rather than the factory wrapped in a COM proxy, which
would reimplement every IDXGIFactory method and QueryInterface across six
interface generations. The vtable is shared by every factory instance, so
one patch covers all of them however they were obtained.

Index 15 is CreateSwapChainForHwnd: 3 for IUnknown, 4 for IDXGIObject,
5 for IDXGIFactory, 2 for IDXGIFactory1, then IsWindowedStereoEnabled.

### function `HookIfFactory(void * object)`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L204)

The vtable hooked where the object a CreateDXGIFactory\* returned is an IDXGIFactory2.

### function `DllMain(HMODULE module ,DWORD reason ,LPVOID reserved)`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L220)

Attach: the log opened, the ini read and the load monitor told whether the proxy is on. Detach: the log
closed, unless the process is ending.

### function `CreateDXGIFactory(REFIID riid ,void * * factory)`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L251)

The system's factory, its CreateSwapChainForHwnd hooked on the way out (HookIfFactory).

### function `CreateDXGIFactory1(REFIID riid ,void * * factory)`

[line 266](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L266)

The system's factory, its CreateSwapChainForHwnd hooked on the way out (HookIfFactory).

### function `CreateDXGIFactory2(UINT flags ,REFIID riid ,void * * factory)`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L281)

The system's factory, its CreateSwapChainForHwnd hooked on the way out (HookIfFactory).

### function `DXGIDeclareAdapterRemovalSupport`

[line 296](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L296)

Passed to the system dxgi.dll; E\_FAIL where it is missing.

### function `DXGIGetDebugInterface1(UINT flags ,REFIID riid ,void * * debug)`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/DxgiExports.cpp#L304)

Passed to the system dxgi.dll; E\_FAIL where it is missing.

