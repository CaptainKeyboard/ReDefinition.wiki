# src/DxgiProxy/Managed/ProxyContract.h

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h)

### macro `PX_EVENT_FRAME_PACKET`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h#L11)

Frame generation's packet of this frame; DLSS's frame, its release, and its question for render sizes.

### macro `PX_EVENT_DLSS_FRAME`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h#L12)

(with the comment of the run above)

### macro `PX_EVENT_DLSS_RELEASE`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h#L13)

(with the comment of the run above)

### macro `PX_EVENT_DLSS_SIZE_QUERY`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h#L14)

(with the comment of the run above)

### macro `PX_EVENT_AMD_FRAME`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h#L17)

AMD's upscaler: a frame, and the release of its context.

### macro `PX_EVENT_AMD_RELEASE`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h#L18)

(with the comment of the run above)

### macro `PX_EVENT_XESS_FRAME`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h#L21)

XeSS: a frame, and the release of its context.

### macro `PX_EVENT_XESS_RELEASE`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h#L22)

(with the comment of the run above)

### macro `PX_EVENT_D3D12_CREATE_PASS`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h#L25)

Direct3D 12 for mods: a compute pass made, destroyed and dispatched, and a texture's shared copy released.

### macro `PX_EVENT_D3D12_DESTROY_PASS`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h#L26)

(with the comment of the run above)

### macro `PX_EVENT_D3D12_DISPATCH`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h#L27)

(with the comment of the run above)

### macro `PX_EVENT_D3D12_RELEASE_TEXTURE`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h#L28)

(with the comment of the run above)

### macro `PX_EVENT_REFLEX_FRAME`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/DxgiProxy/Managed/ProxyContract.h#L31)

The game's frame index, issued before the frame's first Direct3D call, for Reflex.

