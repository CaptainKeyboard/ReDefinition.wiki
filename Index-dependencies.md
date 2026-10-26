# Dependencies between areas

From the usings and the qualified names of the C# sources. `tests/ReDefinition.Tests/ArchitectureTests.cs` holds this table: a dependency that is not in it fails the tests.

| Area | Uses | Used by |
|---|---|---|
| [Api](src-Api) | [Core](src-Core), [Proxy](src-Proxy), [Settings](src-Settings), [Ui](src-Ui), [Upscaler](src-Upscaler), [Window](src-Window) | [add-on](src), [Diagnostics](src-Diagnostics), [Proxy](src-Proxy), [Raytracing](src-Raytracing), [Settings](src-Settings), [Upscaler](src-Upscaler) |
| [Core](src-Core) |  | [add-on](src), [Api](src-Api), [Dashboard](src-Dashboard), [Diagnostics](src-Diagnostics), [Engineer](src-Engineer), [Hud](src-Hud), [Menu](src-Menu), [Modules](src-Modules), [Probe](src-Probe), [Proxy](src-Proxy), [Raytracing](src-Raytracing), [Scaling](src-Scaling), [Scenery](src-Scenery), [Settings](src-Settings), [Ui](src-Ui), [Upscaler](src-Upscaler), [Vendor](src-Vendor), [Window](src-Window) |
| [Dashboard](src-Dashboard) | [Core](src-Core), [Engineer](src-Engineer), [Modules](src-Modules) | [Modules](src-Modules) |
| [Diagnostics](src-Diagnostics) | [Api](src-Api), [Core](src-Core), [Modules](src-Modules), [Proxy](src-Proxy), [Raytracing](src-Raytracing), [Settings](src-Settings), [Ui](src-Ui), [Upscaler](src-Upscaler), [Window](src-Window) | [Modules](src-Modules) |
| [Engineer](src-Engineer) | [Core](src-Core), [Hud](src-Hud), [Ui](src-Ui), [Window](src-Window) | [Dashboard](src-Dashboard), [Hud](src-Hud) |
| [Hud](src-Hud) | [Core](src-Core), [Engineer](src-Engineer), [Modules](src-Modules), [Ui](src-Ui), [Window](src-Window) | [Engineer](src-Engineer), [Modules](src-Modules) |
| [Menu](src-Menu) | [Core](src-Core), [Modules](src-Modules) |  |
| [Modules](src-Modules) | [Core](src-Core), [Dashboard](src-Dashboard), [Diagnostics](src-Diagnostics), [Hud](src-Hud), [Proxy](src-Proxy), [Raytracing](src-Raytracing), [Scenery](src-Scenery), [Settings](src-Settings), [Upscaler](src-Upscaler), [Vendor](src-Vendor), [Window](src-Window) | [Dashboard](src-Dashboard), [Diagnostics](src-Diagnostics), [Hud](src-Hud), [Menu](src-Menu), [Probe](src-Probe), [Raytracing](src-Raytracing), [Vendor](src-Vendor), [Window](src-Window) |
| [Probe](src-Probe) | [Core](src-Core), [Modules](src-Modules), [Proxy](src-Proxy), [Raytracing](src-Raytracing), [Scenery](src-Scenery), [Settings](src-Settings), [Ui](src-Ui), [Vendor](src-Vendor), [Window](src-Window) |  |
| [Proxy](src-Proxy) | [Api](src-Api), [Core](src-Core) | [add-on](src), [Api](src-Api), [Diagnostics](src-Diagnostics), [Modules](src-Modules), [Probe](src-Probe), [Raytracing](src-Raytracing), [Settings](src-Settings), [Upscaler](src-Upscaler), [Vendor](src-Vendor), [Window](src-Window) |
| [Raytracing](src-Raytracing) | [Api](src-Api), [Core](src-Core), [Modules](src-Modules), [Proxy](src-Proxy), [Upscaler](src-Upscaler) | [add-on](src), [Diagnostics](src-Diagnostics), [Modules](src-Modules), [Probe](src-Probe), [Settings](src-Settings), [Upscaler](src-Upscaler) |
| [Scaling](src-Scaling) | [Core](src-Core) |  |
| [Scenery](src-Scenery) | [Core](src-Core), [Upscaler](src-Upscaler) | [Modules](src-Modules), [Probe](src-Probe) |
| [Settings](src-Settings) | [Api](src-Api), [Core](src-Core), [Proxy](src-Proxy), [Raytracing](src-Raytracing), [Vendor](src-Vendor) | [add-on](src), [Api](src-Api), [Diagnostics](src-Diagnostics), [Modules](src-Modules), [Probe](src-Probe), [Upscaler](src-Upscaler), [Window](src-Window) |
| [Ui](src-Ui) | [Core](src-Core), [Upscaler](src-Upscaler), [Window](src-Window) | [add-on](src), [Api](src-Api), [Diagnostics](src-Diagnostics), [Engineer](src-Engineer), [Hud](src-Hud), [Probe](src-Probe), [Vendor](src-Vendor), [Window](src-Window) |
| [Upscaler](src-Upscaler) | [Api](src-Api), [Core](src-Core), [Proxy](src-Proxy), [Raytracing](src-Raytracing), [Settings](src-Settings) | [add-on](src), [Api](src-Api), [Diagnostics](src-Diagnostics), [Modules](src-Modules), [Raytracing](src-Raytracing), [Scenery](src-Scenery), [Ui](src-Ui) |
| [Vendor](src-Vendor) | [Core](src-Core), [Modules](src-Modules), [Proxy](src-Proxy), [Ui](src-Ui), [Window](src-Window) | [Modules](src-Modules), [Probe](src-Probe), [Settings](src-Settings), [Window](src-Window) |
| [Window](src-Window) | [Core](src-Core), [Modules](src-Modules), [Proxy](src-Proxy), [Settings](src-Settings), [Ui](src-Ui), [Vendor](src-Vendor) | [add-on](src), [Api](src-Api), [Diagnostics](src-Diagnostics), [Engineer](src-Engineer), [Hud](src-Hud), [Modules](src-Modules), [Probe](src-Probe), [Ui](src-Ui), [Vendor](src-Vendor) |
