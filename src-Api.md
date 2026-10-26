# Api

The interface other mods call: the frame's state, history resets, hooks into the frame, the
chosen graphics profile, key bindings and Direct3D 12 compute.

## Start here

| File | Read it for |
|---|---|
| [`src/Api/ApiInfo.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/ApiInfo.cs) | `ApiInfo.Version`, the number that rises with every change of the interface |
| [`src/Api/Frame.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs) | `Frame`: upscaler and frame generation state, history reset, origin shift |
| [`src/Api/Hooks.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Hooks.cs) | `Hooks`: motion vectors, drawing after upscaling, overlay |
| [`src/Api/D3D12.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/D3D12.cs) | `D3D12`: compute passes on the proxy's Direct3D 12 queue, and their limits |
| [`src/Api/Internal/SharedFrame.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Internal/SharedFrame.cs) | Where the state lives, how it is set once per frame, and the shader globals |

## What it does

- `Frame` and `Profiles` expose read-only state and let a mod register for a reset or a profile
  change.
- `Hooks` lets a mod add commands at three places in the frame.
- `Keys` reads the key bindings a mod declared in its registration, from the store.
- `D3D12` creates, dispatches and destroys compute passes through `D3d12Bridge` in [`src/Proxy`](https://github.com/CaptainKeyboard/ReDefinition/tree/main/src/Proxy).
- [`src/Api/Internal`](https://github.com/CaptainKeyboard/ReDefinition/tree/main/src/Api/Internal) holds what the public classes share: `SharedFrame`, `HookList`,
  `HistoryResets` and `CameraCuts`.
- `CameraCuts` finds jumps of the flight camera and turns them into history resets.
- The shader side is [`unity/Assets/ReDefinition/Include/ReDefinition.cginc`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/unity/Assets/ReDefinition/Include/ReDefinition.cginc).

## What it uses and what uses it

It uses Core, Proxy, Settings, Ui, Upscaler and Window. The root, Diagnostics, Raytracing and
Upscaler use it.

## Rules of the area

- A published member keeps its name and signature. `ApiInfo.Version`, which is
  `SharedFrame.InterfaceVersion`, rises with every change of the interface.
- A public member takes and returns types of .NET, Unity and KSP only, so a mod reaches it by
  reflection. [`docs/modders/examples/ReDefinitionApi.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/modders/examples/ReDefinitionApi.cs) does so and is compiled by
  [`tests/ReDefinition.Tests/ReDefinition.Tests.csproj`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ReDefinition.Tests.csproj).
- You call it from the main thread. `Frame` holds the state of the frame that began before
  the first scene camera culled; read in `Update`, it is the previous frame's
  ([`src/Api/Frame.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Frame.cs)).
- A handler that throws is removed and logged, and the others still run
  ([`src/Api/Internal/HookList.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Internal/HookList.cs)).
- A dispatch has at most 8 read and 8 write textures and 256 bytes of constants, and at most 32
  dispatches run a frame (`D3d12Bridge.MaxTextures`, `D3d12Bridge.MaxConstants`,
  `D3d12Bridge.MaxDispatchesPerFrame`).
- `CameraCuts` ignores floating origin shifts on purpose. A reset on every shift would leave the
  upscaler without history ([`src/Api/Internal/CameraCuts.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/Internal/CameraCuts.cs)).

[The interface for other mods](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-mod-interface.md) follows each
member to its answer.

For the contract in full see [Shared foundation](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/modders/shared-foundation.md) for
mod authors and [Shared foundation](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-mod-interface.md) for the
internals.

136 elements in 10 files, 100.0 % documented.

**Uses:** [Core](src-Core), [Proxy](src-Proxy), [Settings](src-Settings), [Ui](src-Ui), [Upscaler](src-Upscaler), [Window](src-Window)

**Used by:** [add-on](src), [Diagnostics](src-Diagnostics), [Proxy](src-Proxy), [Raytracing](src-Raytracing), [Settings](src-Settings), [Upscaler](src-Upscaler)

| File | What it is |
|---|---|
| [ApiInfo.cs](src-Api-ApiInfo.cs) | &lt;summary&gt; The interface ReDefinition offers other mods: the frame's state and history resets (&lt;see cref="Frame"/&gt;), places in the frame (&lt;see cref="Hooks"/&gt;), the chosen graphics profile (&lt;see cref="Profiles"/&gt;) and Direct3D 12 (&lt;see cref="D3D12"/&gt;). |
| [D3D12.cs](src-Api-D3D12.cs) | &lt;summary&gt; The Direct3D 12 device and queue of ReDefinition's &lt;c&gt;dxgi.dll&lt;/c&gt;, for compute passes on Unity's textures. |
| [Frame.cs](src-Api-Frame.cs) | &lt;summary&gt; The frame's state, decided once per frame before its first scene camera culls. |
| [Hooks.cs](src-Api-Hooks.cs) | &lt;summary&gt; Places in the frame where a mod adds commands, while ReDefinition's upscaler or frame generation runs. |
| [CameraCuts.cs](src-Api-Internal-CameraCuts.cs) | Jump cuts of KSP's flight camera, found by comparing the camera's state with the previous look. |
| [HistoryResets.cs](src-Api-Internal-HistoryResets.cs) | Which frames reset the temporal history, and for whom (SharedFrame). |
| [HookList.cs](src-Api-Internal-HookList.cs) | Handlers other mods register with ReDefinition.Api. |
| [SharedFrame.cs](src-Api-Internal-SharedFrame.cs) | The frame's state every mod may read and add to (ReDefinition.Api), set once per frame before its first scene camera culls. |
| [Keys.cs](src-Api-Keys.cs) | &lt;summary&gt; The key bindings ReDefinition holds, so that a mod does not have to keep one of its own. |
| [Profiles.cs](src-Api-Profiles.cs) | &lt;summary&gt; The graphics profile the player chose in ReDefinition's window. |
