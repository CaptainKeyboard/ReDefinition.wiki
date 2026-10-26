# Diagnostics

The diagnostics window: the strip with what runs, the frame rates, the latency and the load,
the debug switches and the pages below them, and the report on other mods.

## Start here

| File | Read it for |
|---|---|
| [`src/Diagnostics/ReDefinitionAddon.Diagnostics.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.Diagnostics.cs) | The shell: `OnGUI`, the window, the page list, the foot |
| [`src/Diagnostics/DebugOptions.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs) | `DebugOption`, `DebugOptionSet`, `DebugPins`: the options as data |
| [`src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsOptions.cs) | Every option: where it is shown, how it is read and set |
| [`src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsRows.cs) | How an option is drawn by its kind |
| [`src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsLiveStrip.cs) | The strip, refreshed four times a second |
| [`src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ReDefinitionAddon.DiagnosticsMods.cs) | The *Other mods* page: state, registrations, code |

## What it does

- `ReDefinitionAddon.Diagnostics.cs`, `DiagnosticsPages`, `DiagnosticsMods`,
  `DiagnosticsLiveStrip`, `DiagnosticsRows` and `DiagnosticsOptions` are parts of the add-on
  ([`src/ReDefinitionAddon.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs)) that draw the window's regions.
- `DebugOption` holds an option's page, kind and persistence. `DebugOptionSet` filters, resets
  and pins them.
- `ReDefinitionAddon.FrameRates.cs` measures the rendered and the shown frame rate once a second.
- `DiagnosticsStyles` and `DiagnosticsContent` hold the styles and the `GUIContent` the window
  draws with, made once.
- `ForeignAssumptionReport` logs what came of the assumptions about other mods' code when the
  main menu first opens. The *Other mods* page shows the same.
- `HookProbe` registers a handler on each of `ReDefinition.Api`'s hooks and logs that each fired.

## What it uses and what uses it

It uses Api, Core, Modules, Proxy, Raytracing, Settings, Ui, Upscaler and Window. Modules uses
it.

## Rules of the area

- The window draws with copies of KSP's skin (`HighLogic.Skin`), so a UI theme reaches it
  ([`src/Diagnostics/DiagnosticsStyles.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsStyles.cs)). Do not copy Unity's default skin.
- `GUIContent`, widths and layout options are made once, not in each event, because IMGUI asks
  for them in the layout pass and again in the repaint ([`src/Diagnostics/DiagnosticsContent.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DiagnosticsContent.cs)).
- The strip's texts are made in `RefreshLiveStrip`. `OnGUI` only reads them.
- Each option states how long it lasts with `DebugPersistence`: `Saved`, `SessionOnly` or
  `NeedsRestart`. The window shows a marker for it on the row.
- `DebugOption` and `DebugOptionSet` stay free of Unity, so that their decisions are tested
  outside the game ([`tests/ReDefinition.Tests/DebugOptionsTests.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs)).
- The window is not drawn while KSP's interface is hidden, and it does not let clicks through
  (`UnityMouseEvents.ImguiWindow` in `ReDefinitionAddon.OnGUI`).
- `HookProbe` is never saved, because it exists to find out what the hooks give a mod author.

[Startup and scenes](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-startup.md) lists the add-on of every scene.

For the words see [the glossary](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/glossary.md).

318 elements in 12 files, 100.0 % documented.

**Uses:** [Api](src-Api), [Core](src-Core), [Modules](src-Modules), [Proxy](src-Proxy), [Raytracing](src-Raytracing), [Settings](src-Settings), [Ui](src-Ui), [Upscaler](src-Upscaler), [Window](src-Window)

**Used by:** [Modules](src-Modules)

| File | What it is |
|---|---|
| [DebugOptions.cs](src-Diagnostics-DebugOptions.cs) | The diagnostics window's pages. |
| [DiagnosticsContent.cs](src-Diagnostics-DiagnosticsContent.cs) | The GUIContent, widths and layout options the diagnostics window draws with in every event, made once. |
| [DiagnosticsStyles.cs](src-Diagnostics-DiagnosticsStyles.cs) | The diagnostics window's text and button styles, all copies of KSP's own skin (HighLogic.Skin) so that a UI theme reaching that skin's textures -- ZTheme through HUDReplacer -- reaches the window too. |
| [ForeignAssumptionReport.cs](src-Diagnostics-ForeignAssumptionReport.cs) | What came of the assumptions about other mods' code (ForeignAssumptions): once in KSP.log as the main menu first opens -- every assembly is loaded by then --, and as lines in the diagnostics window (Other mods). |
| [HookProbe.cs](src-Diagnostics-HookProbe.cs) | Registers a handler on each of the three hooks and writes down, once per scene and hook, that it was called and with what. |
| [ReDefinitionAddon.Diagnostics.cs](src-Diagnostics-ReDefinitionAddon.Diagnostics.cs) | The add-on's part for its diagnostics window (IMGUI), the shell: a live strip at the top (ReDefinitionAddon.DiagnosticsLiveStrip), the pages' list on the left, the selected page on the right (DiagnosticsPages, DiagnosticsMods), the pinned options at the foot. |
| [ReDefinitionAddon.DiagnosticsLiveStrip.cs](src-Diagnostics-ReDefinitionAddon.DiagnosticsLiveStrip.cs) | The diagnostics window's live strip: what runs, the frame rates, the frame time graph, latency and load, and the search, the "Changed" filter and the reset. |
| [ReDefinitionAddon.DiagnosticsMods.cs](src-Diagnostics-ReDefinitionAddon.DiagnosticsMods.cs) | The diagnostics window's page of other mods, three lists -- their state that decides the image, the registrations, and the assumptions about their code -- as tables the search filters by line. |
| [ReDefinitionAddon.DiagnosticsOptions.cs](src-Diagnostics-ReDefinitionAddon.DiagnosticsOptions.cs) | The diagnostics window's options as data (DebugOption): what each is, where it is shown, how it is read and set, where it does not apply and whether it is saved. |
| [ReDefinitionAddon.DiagnosticsPages.cs](src-Diagnostics-ReDefinitionAddon.DiagnosticsPages.cs) | The diagnostics window's pages. |
| [ReDefinitionAddon.DiagnosticsRows.cs](src-Diagnostics-ReDefinitionAddon.DiagnosticsRows.cs) | How the diagnostics window draws an option by its kind (DebugOption). |
| [ReDefinitionAddon.FrameRates.cs](src-Diagnostics-ReDefinitionAddon.FrameRates.cs) | The add-on's part for the frame rates the window compares: with and without the upscaler, rendered and presented, and the load behind them. |
