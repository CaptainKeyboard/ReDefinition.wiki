# src/Proxy/ProxyDll.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyDll.cs)

## class `ReDefinition.Proxy.ProxyDll`

[line 5](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyDll.cs#L5)

The library every call into the proxy is imported from. The proxy is called dxgi.dll because it stands
in for the system's, which is how the game loads it (ProxyLoad).

### constant `ReDefinition.Proxy.ProxyDll.Name`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyDll.cs#L8)

The name the P/Invoke declarations and the loader use; the one place that spells it.

