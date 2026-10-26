# Window

The settings window and everything around it: the ways to open it, the toolbar buttons it takes
over, and the controls that read keys and axes from the player.

## Start here

| File | Read it for |
|---|---|
| [`src/Window/SettingsWindow/SettingsWindow.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs) | The window itself: `Toggle`, `Open`, `Close`, `Build`, and the fields every tab shares. |
| [`src/Window/SettingsWindow/SettingsWindow.Apply.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.Apply.cs) | *Apply*, *Accept* and *Cancel* as one ordered pipeline. |
| [`src/Window/SettingsWindow/SettingsWindow.BundledRows.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.BundledRows.cs) | A bundled mod's row, by the kind of setting. |
| [`src/Window/KspSettingsSection.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs) | ReDefinition's section in KSP's own settings dialog, and `KspSettingsSection.Edit`. |
| [`src/Window/ToolbarTakeover.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs) | Hiding the toolbar button of a mod whose settings the window holds. |
| [`src/Window/Controls/KspKeyBindings.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KspKeyBindings.cs) | KSP's key bindings, read from `GameSettings`. |
| [`src/Window/ModWindowsAddon.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs) | The add-on that follows scenes, the toolbar and the mods' own windows. |

## What it does

- `SettingsWindow` is one static class in several files, one for each tab or concern: `Axes`,
  `Keys`, `Interface` (*Mods / Toolbar*), `Profiles` (*Graphics*), `Navigation`, `Waiting`,
  `Folds`, `Layout`, `Ampere`, `BundledRows` and `Apply`.
- Four things open it: `ToolbarButton`, `MainMenuEntry`, `PauseMenuEntry` and
  `KspSettingsSection`. The settings hotkey is handled in [`src/ReDefinitionAddon.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/ReDefinitionAddon.cs).
- `BundleNotice` and `ProxyNotice` speak in the main menu. `GameRestart` starts KSP again for
  settings that apply at a start.
- `ToolbarTakeover`, `ToolbarHides` and `ModWindowClose` deal with the bundled mods' toolbar
  buttons and their own windows, which *Advanced* opens.
- `Controls` holds `KeyCapture` and `AxisCapture`, which listen for the next key or axis, and
  `KspKeyBindings` and `KspAxes`, which list KSP's own.
- `Conflicts` marks bindings that share a combination in one situation.
- `WindowPause` holds game time while the window is open. `LoadingScreenWindows` keeps the
  toolbar's buttons and MechJeb's menu off the loading screen. `KspUiState` tells whether KSP's
  interface shows.

The area is a stop on [A setting's path](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-setting.md) and on
[Startup and scenes](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-startup.md). The player's side is in
[The settings window](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/player/settings-window.md).

## What it uses and what uses it

It uses Core, Hud, Modules, Proxy, Settings, Ui and Vendor. Api, Diagnostics, Modules, Probe, Ui
and Vendor use it, and so do the files directly under `src/`.

## Rules of the area

- The window edits copies: ReDefinition's own settings in an `OwnSettings` copy, the bundled mods'
  values in `SettingsEdit`. Nothing reaches a mod before *Apply*, and *Cancel* leaves everything as
  it was ([`src/Window/SettingsWindow/SettingsWindow.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs)).
- The window is built from KSP's own dialog elements, not IMGUI, so a UI theme such as ZTheme
  themes it ([`src/Window/SettingsWindow/SettingsWindow.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/SettingsWindow/SettingsWindow.cs), [`src/Window/KspSettingsSection.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/KspSettingsSection.cs)).
- `SettingsWindow.Close` must release what the window held: `WindowPause.Release`,
  `KeyCapture.Stop` and `AxisCapture.Stop`. A row still listening would keep KSP's controls locked.
- Escape cancels a listening row and does nothing else, through `EscapeGuard`
  ([`src/Window/Controls/KeyCapture.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/Controls/KeyCapture.cs)).
- A toolbar button is hidden only where ReDefinition's window opens the mod's own window or a
  dialog in its place ([`src/Window/ToolbarTakeover.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs), `IBundledMod.OwnWindow`).
- `ModWindowsAddon` calls `SettingsWindow.SceneChanged` once a scene's GUI is ready, so waiting
  changes of the last scene drop ([`src/Window/ModWindowsAddon.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ModWindowsAddon.cs)).

700 elements in 33 files, 100.0 % documented.

**Uses:** [Core](src-Core), [Modules](src-Modules), [Proxy](src-Proxy), [Settings](src-Settings), [Ui](src-Ui), [Vendor](src-Vendor)

**Used by:** [add-on](src), [Api](src-Api), [Diagnostics](src-Diagnostics), [Engineer](src-Engineer), [Hud](src-Hud), [Modules](src-Modules), [Probe](src-Probe), [Ui](src-Ui), [Vendor](src-Vendor)

| File | What it is |
|---|---|
| [BundleNotice.cs](src-Window-BundleNotice.cs) | The main menu's word about ReDefinition. |
| [Conflicts.cs](src-Window-Conflicts.cs) | Which bindings in the Keys tab share a combination in the same situation. |
| [AxisCapture.cs](src-Window-Controls-AxisCapture.cs) | Taking an axis from the player, as KSP's own input screen does it (SettingsInputBinding.SetupAxis and Update, decompiled). |
| [KeyCapture.cs](src-Window-Controls-KeyCapture.cs) | Taking a key from the player: the row says it is listening, the next key pressed is taken, Escape cancels (and does nothing else: EscapeGuard). |
| [KspAxes.cs](src-Window-Controls-KspAxes.cs) | KSP's joystick and gamepad axes, as its input screen lists them (InputSettings.xml in sharedassets3.assets): the flight controls, the four custom axes, the wheels, EVA and the camera. |
| [KspKeyBindings.cs](src-Window-Controls-KspKeyBindings.cs) | KSP's own key bindings, read from GameSettings rather than listed by hand: every static KeyBinding field there (about 119 in KSP 1.12.5), each with a primary and a secondary key. |
| [GameRestart.cs](src-Window-GameRestart.cs) | KSP started anew, for settings that take effect only at a start. |
| [KspSettingsSection.cs](src-Window-KspSettingsSection.cs) | A ReDefinition section in KSP's own settings dialog -- the one the pause menus of flight and the space centre open -- at the end of its graphics part. |
| [KspShipped.cs](src-Window-KspShipped.cs) | What KSP ships for its settings, read without touching the player's. |
| [KspUiState.cs](src-Window-KspUiState.cs) | Whether KSP's interface shows, as the mods read it. |
| [LoadingScreenWindows.cs](src-Window-LoadingScreenWindows.cs) | Keeps the Toolbar's buttons and MechJeb's menu off KSP's black screen between scenes. |
| [MainMenuEntry.cs](src-Window-MainMenuEntry.cs) | A ReDefinition entry in KSP's main menu, directly under Settings. |
| [ModWindowClose.cs](src-Window-ModWindowClose.cs) | A close button on the own settings window of a mod bundled here. |
| [ModWindowsAddon.cs](src-Window-ModWindowsAddon.cs) | The windows around the bundled settings: close buttons on the mods' own windows (ModWindowClose), the toolbar buttons taken over (ToolbarTakeover), and the open settings window following a change made in another window. |
| [PauseMenuEntry.cs](src-Window-PauseMenuEntry.cs) | A ReDefinition button in the menu Escape opens, next to KSP's own. |
| [ProxyNotice.cs](src-Window-ProxyNotice.cs) | The main menu's word, once a game, where Windows refused the dxgi.dll proxy next to KSP\_x64.exe (ProxyLoad): without it, DLSS, AMD's upscaler, frame generation and raytracing are missing, and nothing else would say why. |
| [SettingsWindow.Ampere.cs](src-Window-SettingsWindow-SettingsWindow.Ampere.cs) |  |
| [SettingsWindow.Apply.cs](src-Window-SettingsWindow-SettingsWindow.Apply.cs) | Apply and Accept as one ordered pipeline (Apply), Cancel, and what waits for either: the window's rows against what the game and the mods hold. |
| [SettingsWindow.Axes.cs](src-Window-SettingsWindow-SettingsWindow.Axes.cs) | The Axes tab: KSP's joystick and gamepad axes (KspAxes), each with its primary and its secondary binding. |
| [SettingsWindow.BundledRows.cs](src-Window-SettingsWindow-SettingsWindow.BundledRows.cs) | A bundled mod's row: its control over the edit model, by the kind of setting, and a choice row's list, which a value from outside it joins. |
| [SettingsWindow.Folds.cs](src-Window-SettingsWindow-SettingsWindow.Folds.cs) | Groups that open and fold, for the long tabs -- Gameplay, Axes, Devices -- as the Keys tab's sections do: a header button with the group's name, and the rows shown only while it is open. |
| [SettingsWindow.Interface.cs](src-Window-SettingsWindow-SettingsWindow.Interface.cs) | The Mods / Toolbar tab: Replace original settings, the bundling switch, the toolbar buttons, Restore, and what the window cannot show. |
| [SettingsWindow.Keys.cs](src-Window-SettingsWindow-SettingsWindow.Keys.cs) | The Keys tab: every binding a player has -- ReDefinition's own, the bundled mods' and KSP's -- with a search field above them, since KSP alone brings about 119. |
| [SettingsWindow.Layout.cs](src-Window-SettingsWindow-SettingsWindow.Layout.cs) | KSP's keyboard layout, above the Keys tab's bindings as in KSP's input screen, and as that screen offers it (SettingsLayoutConfig, SettingsKeyboardLayoutOs, SettingsKeyboardLayoutInput, decompiled). |
| [SettingsWindow.Navigation.cs](src-Window-SettingsWindow-SettingsWindow.Navigation.cs) | How the settings window is found through. |
| [SettingsWindow.Probe.cs](src-Window-SettingsWindow-SettingsWindow.Probe.cs) | For the scene probe's window steps (Probe.WindowProbe): a row set as the player's click sets it, and Accept as its button runs it. |
| [SettingsWindow.Profiles.cs](src-Window-SettingsWindow-SettingsWindow.Profiles.cs) | The Graphics tab: the profiles Low to Max, their status line, and Reset, which fills every row with its default and chooses High over it. |
| [SettingsWindow.Waiting.cs](src-Window-SettingsWindow-SettingsWindow.Waiting.cs) | Changes that do not take effect at once, said between Reset and Apply in yellow: rows changed and not applied yet, and rows applied that wait for the next scene or a restart -- the bundled mods' and ReDefinition's own. |
| [SettingsWindow.cs](src-Window-SettingsWindow-SettingsWindow.cs) | One window for the settings -- KSP's own, ReDefinition's and those of the mods bundled here -- sorted by feature, as KSP's own settings screen sorts, with the mod a setting comes from named beside it. |
| [ToolbarButton.cs](src-Window-ToolbarButton.cs) | Button in KSP's own toolbar. |
| [ToolbarHides.cs](src-Window-ToolbarHides.cs) | Toolbar buttons ReDefinition hides for good, whatever the bundling, where its settings window holds what the button did (ToolbarTakeover.KeepOwn). |
| [ToolbarTakeover.cs](src-Window-ToolbarTakeover.cs) | Hides the toolbar buttons of the mods whose settings are bundled here, for the run, and brings them back when the bundling is switched off. |
| [WindowPause.cs](src-Window-WindowPause.cs) | The pause button at the top of the settings window: while it is on and the window is open, game time stands still. |
