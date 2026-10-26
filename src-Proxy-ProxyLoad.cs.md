# src/Proxy/ProxyLoad.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyLoad.cs)

## class `ReDefinition.Proxy.ProxyLoad`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyLoad.cs#L16)

Whether the dxgi.dll next to KSP\_x64.exe is the one the game loaded. Windows
may refuse it. Smart App Control and other code integrity policies block a DLL
without a trusted signature, and the game then runs on System32's dxgi.dll
without a word. Seen with Smart App Control on, 2026-10-19: the
CodeIntegrity log named the proxy, and KSP loaded System32's.

### method `ReDefinition.Proxy.ProxyLoad.GetModuleHandle(string)`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyLoad.cs#L19)

A loaded module's handle by name or full path; zero where none of it is loaded.

### method `ReDefinition.Proxy.ProxyLoad.GetModuleFileName(IntPtr,StringBuilder,int)`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyLoad.cs#L23)

The full path of a loaded module.

### field `ReDefinition.Proxy.ProxyLoad.asked`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyLoad.cs#L27)

Whether Refused has found out, and what it found.

### field `ReDefinition.Proxy.ProxyLoad.refused`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyLoad.cs#L28)

(with the comment of the run above)

### property `ReDefinition.Proxy.ProxyLoad.Refused`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyLoad.cs#L32)

Why the proxy beside the game is not the dxgi.dll it loaded, or null: where
it is, or where there is none.

### method `ReDefinition.Proxy.ProxyLoad.Ask`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyLoad.cs#L56)

The refusal, put into words with what may have caused it; null where the proxy is the one loaded or
there is none beside the game.

### method `ReDefinition.Proxy.ProxyLoad.SmartAppControlOn`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyLoad.cs#L82)

Smart App Control's state as Windows keeps it: 0 off, 1 on, 2 evaluation,
which only watches.

