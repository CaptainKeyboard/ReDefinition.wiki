# src/Proxy/ProxyEvents.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs)

## class `ReDefinition.Proxy.ProxyEvents`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs#L8)

The ids of the render events the mod raises on Unity's render thread for the proxy (the proxy's
ManagedBridge.cpp, DispatchRenderEvent). They are a frame for frame generation, a frame and a release for each
upscaler, the Direct3D 12 compute for mods, and the game's frame index for Reflex. The raytracing's own are
RtNative's. Each is PX\_EVENT\_&lt;NAME&gt; in src/DxgiProxy/Managed/ProxyContract.h, which ProxyContractTests holds
these to.

### constant `ReDefinition.Proxy.ProxyEvents.FramePacket`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs#L11)

Frame generation's packet of this frame; DLSS's frame, its release, and its question for render sizes.

### constant `ReDefinition.Proxy.ProxyEvents.DlssFrame`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs#L12)

(with the comment of the run above)

### constant `ReDefinition.Proxy.ProxyEvents.DlssRelease`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs#L13)

(with the comment of the run above)

### constant `ReDefinition.Proxy.ProxyEvents.DlssSizeQuery`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs#L14)

(with the comment of the run above)

### constant `ReDefinition.Proxy.ProxyEvents.AmdFrame`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs#L17)

AMD's upscaler: a frame, and the release of its context.

### constant `ReDefinition.Proxy.ProxyEvents.AmdRelease`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs#L18)

(with the comment of the run above)

### constant `ReDefinition.Proxy.ProxyEvents.XessFrame`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs#L21)

XeSS: a frame, and the release of its context.

### constant `ReDefinition.Proxy.ProxyEvents.XessRelease`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs#L22)

(with the comment of the run above)

### constant `ReDefinition.Proxy.ProxyEvents.D3d12CreatePass`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs#L25)

Direct3D 12 for mods: a compute pass made, destroyed and dispatched, and a texture's shared copy released.

### constant `ReDefinition.Proxy.ProxyEvents.D3d12DestroyPass`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs#L26)

(with the comment of the run above)

### constant `ReDefinition.Proxy.ProxyEvents.D3d12Dispatch`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs#L27)

(with the comment of the run above)

### constant `ReDefinition.Proxy.ProxyEvents.D3d12ReleaseTexture`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs#L28)

(with the comment of the run above)

### constant `ReDefinition.Proxy.ProxyEvents.ReflexFrame`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Proxy/ProxyEvents.cs#L31)

The game's frame index, issued before the frame's first Direct3D call, for Reflex.

