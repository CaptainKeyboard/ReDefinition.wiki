# src/Api/ApiInfo.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/ApiInfo.cs)

### class `ReDefinition.Api.ApiInfo`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/ApiInfo.cs#L13)

&lt;summary&gt;
The interface ReDefinition offers other mods: the frame's state and history resets
(&lt;see cref="Frame"/&gt;), places in the frame (&lt;see cref="Hooks"/&gt;), the chosen graphics profile
(&lt;see cref="Profiles"/&gt;) and Direct3D 12 (&lt;see cref="D3D12"/&gt;). Every member takes and returns
types of .NET, Unity and KSP only, so a mod can reach it by reflection without referencing
ReDefinition (docs/modders/examples/ReDefinitionApi.cs). Call it from the main thread.
Reference: docs/modders/shared-foundation.md.
&lt;/summary&gt;

### constant `ReDefinition.Api.ApiInfo.Version`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Api/ApiInfo.cs#L18)

&lt;summary&gt;
Raised with every change of the interface. A published member keeps its name and signature.
&lt;/summary&gt;

