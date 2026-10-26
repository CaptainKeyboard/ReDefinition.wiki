# Proxy exports

The functions of `dxgi.dll` that the mod calls (`src/Proxy` declares each with `DllImport`) and the exports Windows loads it for.

| Function | What it does | File |
|---|---|---|

The DXGI exports are listed in `src/DxgiProxy/ReDefinitionProxy.def`; each forwards to the system's library.
