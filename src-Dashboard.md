# Dashboard

A web dashboard for a phone, a browser or a Corsair iCUE touch screen: the mod serves its pages
and one WebSocket, sends the values the page asks for and runs the commands it sends.

## Start here

| File | Read it for |
|---|---|
| [`src/Dashboard/DashboardServer.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs) | The add-on: starting the server, queued messages, and the per-client update loop. |
| [`src/Dashboard/Telemetry.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs) | The keys a page can read and the commands it can run, by name. |
| [`src/Dashboard/WebSocketServer.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs) | The WebSocket and HTTP server, the handshake and who is let in. |
| [`GameData/ReDefinition/Dashboard/index.html`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/index.html) | The page, and the order its scripts load in. |
| [`GameData/ReDefinition/Dashboard/scripts/widget.js`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js) | The flight panels, the connection to the mod and `window.Dashboard`. |
| [`src/Dashboard/FlyByWire.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs) | Steering the active vessel from the page. |

## What it does

- `DashboardServer` listens on port 8765, on this computer or on the network, and sends each
  client the keys that changed.
- `Telemetry` holds the flight readers and commands. `GameTelemetry`, `MenuTelemetry`,
  `KscTelemetry`, `EditorTelemetry` and `FuelTelemetry` add the keys of the game, the menu, the
  space centre, the editors and the resource tapes.
- `WebSocketServer` also serves the files in [`GameData/ReDefinition/Dashboard`](https://github.com/CaptainKeyboard/ReDefinition/tree/main/GameData/ReDefinition/Dashboard) over HTTP.
- `Json` writes and reads the little JSON the dashboard needs. `QrCode` and `ConnectDialog` show
  the address for a phone in the settings window.
- `FlyByWire` turns rates and a target attitude from the page into the vessel's controls.
- In the browser, `widget.js` shows the flight panels and `navball.js` draws the navball. The
  scene pages `menu.js`, `ksc.js` and `editor.js` share the helpers of `pages.js`.
- `manifest.json` describes the dashboard to iCUE and names the port it may talk to.

The path of a value and of a command is in
[The dashboard](https://github.com/CaptainKeyboard/ReDefinition/blob/main/docs/development/flow-dashboard.md).

## What it uses and what uses it

It uses Core, Engineer and Modules. Modules uses it.

## Rules of the area

- Network threads only queue messages. Everything that touches the game runs in
  `DashboardServer.Update` on the main thread ([`src/Dashboard/DashboardServer.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs)).
- The port is fixed at `DashboardServer.Port`, because `manifest.json` has to name it.
- Key names and the bracket syntax follow Telemachus' API, so dashboards written for it keep
  working ([`src/Dashboard/Telemetry.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs)).
- A client without the dashboard key gets in only from this computer, and only with no origin,
  the origin `null` or a `file://` origin (`WebSocketServer.OriginAllowed`).
- A rate from the page holds for `FlyByWire.HoldSeconds`, so a dropped connection never leaves the
  controls deflected ([`src/Dashboard/FlyByWire.cs`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/FlyByWire.cs)).
- In `index.html`, `pages.js` loads before `menu.js`, `ksc.js` and `editor.js`, and `widget.js`
  loads last ([`GameData/ReDefinition/Dashboard/index.html`](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/index.html)).

325 elements in 12 files, 100.0 % documented.

**Uses:** [Core](src-Core), [Engineer](src-Engineer), [Modules](src-Modules)

**Used by:** [Modules](src-Modules)

| File | What it is |
|---|---|
| [ConnectDialog.cs](src-Dashboard-ConnectDialog.cs) | What the settings window's Connect button shows (OurModules.Dialogs): the QR code of the dashboard's address, so that a phone on the same network opens it by scanning. |
| [DashboardServer.cs](src-Dashboard-DashboardServer.cs) | The dashboard's server: telemetry out and commands in over a WebSocket, and the dashboard's own files (GameData/ReDefinition/Dashboard) for a phone's browser. |
| [EditorTelemetry.cs](src-Dashboard-EditorTelemetry.cs) | What the dashboard's VAB and SPH page shows and does. |
| [FlyByWire.cs](src-Dashboard-FlyByWire.cs) | &lt;summary&gt; Steers the active vessel from a dashboard, in two ways. |
| [FuelTelemetry.cs](src-Dashboard-FuelTelemetry.cs) | What the dashboard's resource tapes mark: where on each tape engines run dry, and whether an engine lit now is empty. |
| [GameTelemetry.cs](src-Dashboard-GameTelemetry.cs) | What every page of a game in progress may show, in no vessel: the game's mode, its funds, science and reputation, the time and the calendar, and time warp; saving and leaving to the main menu. |
| [Json.cs](src-Dashboard-Json.cs) | &lt;summary&gt; The little JSON this mod needs: values out, objects and arrays among them, and flat objects of strings, numbers and arrays of strings in. |
| [KscTelemetry.cs](src-Dashboard-KscTelemetry.cs) | What the dashboard's Space Center page shows and does: the buildings, the vessels to fly, the alarms, the active contracts and the crew. |
| [MenuTelemetry.cs](src-Dashboard-MenuTelemetry.cs) | What the dashboard's menu page shows and does, in no vessel: the game's scene, KSP's progress while it loads, the saves to go on with, and loading one or quitting from the main menu. |
| [QrCode.cs](src-Dashboard-QrCode.cs) | &lt;summary&gt; A QR code for a short text: byte mode, error correction level M, the smallest version (1 to 10) that holds it, mask 0. |
| [Telemetry.cs](src-Dashboard-Telemetry.cs) | &lt;summary&gt; The keys a dashboard can read and the commands it can run. |
| [WebSocketServer.cs](src-Dashboard-WebSocketServer.cs) | &lt;summary&gt; A WebSocket server (RFC 6455) for text frames, which also serves the dashboard's own files over plain HTTP so a phone's browser can open it. |
