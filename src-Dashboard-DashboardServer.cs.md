# src/Dashboard/DashboardServer.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs)

## class `ReDefinition.Dashboard.DashboardServer`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L18)

The dashboard's server: telemetry out and commands in over a WebSocket, and the dashboard's
own files (GameData/ReDefinition/Dashboard) for a phone's browser. It listens on this computer
always, and on the network where the settings say so (OwnSettings.DashboardNetwork); a change
there starts it again. The network threads only queue messages; everything that touches the
game runs here in Update.

### constant `ReDefinition.Dashboard.DashboardServer.Port`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L22)

Fixed on purpose: a dashboard's manifest, the iCUE widget's, names the port it may talk to.

### constant `ReDefinition.Dashboard.DashboardServer.KeyLetters`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L25)

The letters a new key is drawn from: lower case and digits without l, o, 0 and 1, which read alike.

### field `ReDefinition.Dashboard.DashboardServer.Subscriptions.Keys`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L32)

The keys sent with every update, the keys read once with the next one, the time between
updates, and when the next one is due (Time.realtimeSinceStartup).

### field `ReDefinition.Dashboard.DashboardServer.Subscriptions.OneShot`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Dashboard.DashboardServer.Subscriptions.IntervalSeconds`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Dashboard.DashboardServer.Subscriptions.NextSend`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Dashboard.DashboardServer.Subscriptions.Sent`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L37)

What each key was last sent as: a key goes out again only when that changes.

### field `ReDefinition.Dashboard.DashboardServer.Incoming.Client`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L44)

The sender and the message's JSON text.

### field `ReDefinition.Dashboard.DashboardServer.Incoming.Text`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L45)

(with the comment of the run above)

### field `ReDefinition.Dashboard.DashboardServer.server`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L49)

The running server, null while none listens (not started yet, or the port was taken).

### field `ReDefinition.Dashboard.DashboardServer.listensOnNetwork`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L52)

What the server was last started with, null for not yet; it is started again where the
settings differ.

### field `ReDefinition.Dashboard.DashboardServer.listensWithKey`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Dashboard.DashboardServer.telemetry`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Dashboard.DashboardServer.incoming`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L55)

(with the comment of the run above)

### property `ReDefinition.Dashboard.DashboardServer.WebRoot`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L58)

The folder the dashboard's pages, scripts and pictures are served from.

### property `ReDefinition.Dashboard.DashboardServer.PhoneUrl`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L65)

The dashboard's address for a phone on the same network, with its key; null where it may
not be opened from the network, or this computer has no address there.

### property `ReDefinition.Dashboard.DashboardServer.Settings`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L78)

ReDefinition's settings once the add-on has loaded them.

### method `ReDefinition.Dashboard.DashboardServer.Awake`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L88)

Kept across scenes; the telemetry's readers and commands are built once.

### method `ReDefinition.Dashboard.DashboardServer.OnDestroy`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L95)

Closes the listener and every client as the game quits.

### method `ReDefinition.Dashboard.DashboardServer.Update`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L102)

Each frame: (re)starts the server where the settings changed, feeds the fly-by-wire the active vessel,
handles the queued messages, and sends each client whose interval is up the keys that changed.

### method `ReDefinition.Dashboard.DashboardServer.Listen(bool,string)`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L131)

Tried once per setting: a port another program holds is not tried every frame.

### method `ReDefinition.Dashboard.DashboardServer.NewKey`

[line 154](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L154)

A random key of eight letters for the settings, made where the file has none.

### method `ReDefinition.Dashboard.DashboardServer.Collect(Subscriptions)`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L164)

One update for a client: its subscribed keys whose value changed since the last send, its one-shot
reads whatever their value, and under "unknown" the keys the telemetry has no reader for.

### method `ReDefinition.Dashboard.DashboardServer.Handle(WebSocketServer.Client,string)`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L199)

One message from a client, a JSON object: "+" and "-" add and remove subscribed keys, "run" lists
commands (or one-shot reads), "rate" sets the milliseconds between updates.

### method `ReDefinition.Dashboard.DashboardServer.Run(string,Subscriptions)`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L232)

Runs one entry of a "run" list; a failing command is logged and the rest of the list goes on.

### method `ReDefinition.Dashboard.DashboardServer.LanAddress`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L248)

This computer's address on the local network: an interface that is up, not loopback or a
tunnel, with a gateway (the one towards the router).

### method `ReDefinition.Dashboard.DashboardServer.LogLine(string)`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L269)

Called from the network threads too: Unity's log takes lines from any thread.

## class `ReDefinition.Dashboard.DashboardServer.Subscriptions`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L28)

One client's state (WebSocketServer.Client.State): what it reads, how often, and what it was sent.

## struct `ReDefinition.Dashboard.DashboardServer.Incoming`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/DashboardServer.cs#L41)

A message from a network thread, waiting for Update: the client that sent it and its text.

