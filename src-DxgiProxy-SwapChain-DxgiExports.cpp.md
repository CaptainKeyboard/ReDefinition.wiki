# src/DxgiProxy/SwapChain/DxgiExports.cpp

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp)

### variable `g_realDxgi`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L32)

The system dxgi.dll once loaded, and the once flags of loading it and patching the factory vtable.

### variable `g_loadOnce`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L33)

(with the comment of the run above)

### variable `g_hookOnce`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L34)

(with the comment of the run above)

### type `CreateSwapChainForHwndFn`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L37)

The signature of IDXGIFactory2::CreateSwapChainForHwnd as a vtable entry.

### variable `g_originalCreateSwapChainForHwnd`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L42)

The factory's own CreateSwapChainForHwnd, which the hook falls through to.

### function `LoadRealDxgi`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L45)

The system dxgi.dll from System32, loaded once by full path, never freed.

### function `ExportOf(HMODULE module ,const char * name)`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L65)

An export of the system dxgi.dll, read from its export table rather than through
GetProcAddress. A tool that hooks GetProcAddress, as RenderDoc does, hands back its own
CreateDXGIFactory\*. That calls the first dxgi.dll in the process, this one, which asks
GetProcAddress again, without end. This was seen under renderdoccmd, where the process ended
right after loading the system dxgi.dll. Null for a forwarded export or a name not there.

### function `RealProc(const char * name)`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L95)

An export of the system dxgi.dll as type T, loading it first; GetProcAddress where the export table has
none of that name; null without the system library.

### function `HookedCreateSwapChainForHwnd(IDXGIFactory2 * factory ,IUnknown * device ,HWND hwnd ,const DXGI_SWAP_CHAIN_DESC1 * desc ,const DXGI_SWAP_CHAIN_FULLSCREEN_DESC * fullscreenDesc ,IDXGIOutput * restrictToOutput ,IDXGISwapChain1 * * swapChain)`

[line 110](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L110)

The replacement. Anything that fails falls through to the original, and the
game renders as without the proxy.

### function `HookFactory(IDXGIFactory2 * factory)`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L176)

The vtable is patched rather than the factory wrapped in a COM proxy, which
would reimplement every IDXGIFactory method and QueryInterface across six
interface generations. The vtable is shared by every factory instance, so
one patch covers all of them however they were obtained.

Index 15 is CreateSwapChainForHwnd: 3 for IUnknown, 4 for IDXGIObject,
5 for IDXGIFactory, 2 for IDXGIFactory1, then IsWindowedStereoEnabled.

### function `HookIfFactory(void * object)`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L203)

The vtable hooked where the object a CreateDXGIFactory\* returned is an IDXGIFactory2.

### function `DllMain(HMODULE module ,DWORD reason ,LPVOID reserved)`

[line 219](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L219)

Attach: the log opened, the ini read and the load monitor told whether the proxy is on. Detach: the log
closed, unless the process is ending.

### function `CreateDXGIFactory(REFIID riid ,void * * factory)`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L250)

The system's factory, its CreateSwapChainForHwnd hooked on the way out (HookIfFactory).

### function `CreateDXGIFactory1(REFIID riid ,void * * factory)`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L265)

The system's factory, its CreateSwapChainForHwnd hooked on the way out (HookIfFactory).

### function `CreateDXGIFactory2(UINT flags ,REFIID riid ,void * * factory)`

[line 280](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L280)

The system's factory, its CreateSwapChainForHwnd hooked on the way out (HookIfFactory).

### function `DXGIDeclareAdapterRemovalSupport`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L295)

Passed to the system dxgi.dll; E\_FAIL where it is missing.

### function `DXGIGetDebugInterface1(UINT flags ,REFIID riid ,void * * debug)`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/SwapChain/DxgiExports.cpp#L303)

Passed to the system dxgi.dll; E\_FAIL where it is missing.

