# src/Dashboard/DashboardServer.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs)

### class `ReDefinition.Dashboard.DashboardServer`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L17)

The dashboard's server: telemetry out and commands in over a WebSocket, and the dashboard's
own files (GameData/ReDefinition/Dashboard) for a phone's browser. It listens on this computer
always, and on the network where the settings say so (OwnSettings.DashboardNetwork); a change
there starts it again. The network threads only queue messages; everything that touches the
game runs here in Update.

### constant `ReDefinition.Dashboard.DashboardServer.Port`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L21)

Fixed on purpose: a dashboard's manifest, the iCUE widget's, names the port it may talk to.

### constant `ReDefinition.Dashboard.DashboardServer.KeyLetters`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L24)

The letters a new key is drawn from: lower case and digits without l, o, 0 and 1, which read alike.

### class `ReDefinition.Dashboard.DashboardServer.Subscriptions`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L27)

One client's state (WebSocketServer.Client.State): what it reads, how often, and what it was sent.

### field `ReDefinition.Dashboard.DashboardServer.Subscriptions.Keys`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L31)

The keys sent with every update, the keys read once with the next one, the time between
updates, and when the next one is due (Time.realtimeSinceStartup).

### field `ReDefinition.Dashboard.DashboardServer.Subscriptions.OneShot`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L32)

(with the comment of the run above)

### field `ReDefinition.Dashboard.DashboardServer.Subscriptions.IntervalSeconds`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Dashboard.DashboardServer.Subscriptions.NextSend`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Dashboard.DashboardServer.Subscriptions.Sent`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L36)

What each key was last sent as: a key goes out again only when that changes.

### struct `ReDefinition.Dashboard.DashboardServer.Incoming`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L40)

A message from a network thread, waiting for Update: the client that sent it and its text.

### field `ReDefinition.Dashboard.DashboardServer.Incoming.Client`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L43)

The sender and the message's JSON text.

### field `ReDefinition.Dashboard.DashboardServer.Incoming.Text`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Dashboard.DashboardServer.server`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L48)

The running server, null while none listens (not started yet, or the port was taken).

### field `ReDefinition.Dashboard.DashboardServer.listensOnNetwork`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L51)

What the server was last started with, null for not yet; it is started again where the
settings differ.

### field `ReDefinition.Dashboard.DashboardServer.listensWithKey`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Dashboard.DashboardServer.telemetry`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Dashboard.DashboardServer.incoming`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L54)

(with the comment of the run above)

### property `ReDefinition.Dashboard.DashboardServer.WebRoot`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L57)

The folder the dashboard's pages, scripts and pictures are served from.

### property `ReDefinition.Dashboard.DashboardServer.PhoneUrl`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L64)

The dashboard's address for a phone on the same network, with its key; null where it may
not be opened from the network, or this computer has no address there.

### property `ReDefinition.Dashboard.DashboardServer.Settings`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L77)

ReDefinition's settings once the add-on has loaded them.

### method `ReDefinition.Dashboard.DashboardServer.Awake`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L87)

Kept across scenes; the telemetry's readers and commands are built once.

### method `ReDefinition.Dashboard.DashboardServer.OnDestroy`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L94)

Closes the listener and every client as the game quits.

### method `ReDefinition.Dashboard.DashboardServer.Update`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L101)

Each frame: (re)starts the server where the settings changed, feeds the fly-by-wire the active vessel,
handles the queued messages, and sends each client whose interval is up the keys that changed.

### method `ReDefinition.Dashboard.DashboardServer.Listen(bool,string)`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L130)

Tried once per setting: a port another program holds is not tried every frame.

### method `ReDefinition.Dashboard.DashboardServer.NewKey`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L153)

A random key of eight letters for the settings, made where the file has none.

### method `ReDefinition.Dashboard.DashboardServer.Collect(Subscriptions)`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L163)

One update for a client: its subscribed keys whose value changed since the last send, its one-shot
reads whatever their value, and under "unknown" the keys the telemetry has no reader for.

### method `ReDefinition.Dashboard.DashboardServer.Handle(WebSocketServer.Client,string)`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L198)

One message from a client, a JSON object: "+" and "-" add and remove subscribed keys, "run" lists
commands (or one-shot reads), "rate" sets the milliseconds between updates.

### method `ReDefinition.Dashboard.DashboardServer.Run(string,Subscriptions)`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L231)

Runs one entry of a "run" list; a failing command is logged and the rest of the list goes on.

### method `ReDefinition.Dashboard.DashboardServer.LanAddress`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L247)

This computer's address on the local network: an interface that is up, not loopback or a
tunnel, with a gateway (the one towards the router).

### method `ReDefinition.Dashboard.DashboardServer.LogLine(string)`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L268)

Called from the network threads too: Unity's log takes lines from any thread.

