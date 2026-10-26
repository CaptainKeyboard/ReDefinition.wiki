# src/Dashboard/WebSocketServer.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs)

### class `ReDefinition.Dashboard.WebSocketServer`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L19)

&lt;summary&gt;
A WebSocket server (RFC 6455) for text frames, which also serves the dashboard's own files
over plain HTTP so a phone's browser can open it. It does what a dashboard needs and nothing
more: no extensions, no fragmentation of what it sends, no binary frames. Every client has a
reader thread; frames go out through a bounded queue so a stuck client can never stall the
game's main thread. On the network (not only this computer) it listens when asked to, and
then lets a WebSocket in only with the key from the dashboard's address.
&lt;/summary&gt;

### constant `ReDefinition.Dashboard.WebSocketServer.Guid`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L23)

The GUID RFC 6455 appends to a client's key for the handshake's answer; the listener, the log, the
connected clients under their lock, the thread that accepts them, and whether the server runs.

### field `ReDefinition.Dashboard.WebSocketServer.listener`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L24)

(with the comment of the run above)

### field `ReDefinition.Dashboard.WebSocketServer.log`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Dashboard.WebSocketServer.clientsLock`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Dashboard.WebSocketServer.clients`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Dashboard.WebSocketServer.acceptThread`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L28)

(with the comment of the run above)

### field `ReDefinition.Dashboard.WebSocketServer.running`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L29)

(with the comment of the run above)

### event `ReDefinition.Dashboard.WebSocketServer.MessageReceived`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L32)

&lt;summary&gt;Raised on a network thread when a client sent a text message.&lt;/summary&gt;

### event `ReDefinition.Dashboard.WebSocketServer.ClientConnected`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L33)

(with the comment of the run above)

### event `ReDefinition.Dashboard.WebSocketServer.ClientDisconnected`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Dashboard.WebSocketServer.key, webRoot`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L37)

The key a WebSocket from the network must carry in its address, and the folder the files come from.

### constructor `ReDefinition.Dashboard.WebSocketServer.WebSocketServer(int,Action<string>,bool,string,string)`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L41)

A server on that port, on every interface where `network` is set, else on 127.0.0.1 only; it
listens from Start on.

### method `ReDefinition.Dashboard.WebSocketServer.Start`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L50)

Opens the port, which throws where another program holds it, and starts accepting clients.

### method `ReDefinition.Dashboard.WebSocketServer.Stop`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L59)

Closes the port and every client; their threads end with their connections.

### method `ReDefinition.Dashboard.WebSocketServer.Snapshot`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L68)

The clients connected now, copied, so that the main thread can go through them while others connect.

### method `ReDefinition.Dashboard.WebSocketServer.AcceptLoop`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L74)

The accept thread: each connection gets a thread of its own (Serve) until the listener stops.

### method `ReDefinition.Dashboard.WebSocketServer.Serve(TcpClient)`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L88)

One connection's thread: a file request is answered and closed; a WebSocket becomes a client, read
here until it closes, and is announced on connecting and on leaving.

### method `ReDefinition.Dashboard.WebSocketServer.OriginAllowed(string)`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L127)

Only pages the player's own software serves may talk to the game: iCUE widgets (file:// or
an opaque origin) and no origin at all (tools). A website open in the browser must not
be able to press Stage, which is the reason for the origin check.

### method `ReDefinition.Dashboard.WebSocketServer.Handshake(System.IO.Stream,bool,string)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L137)

Reads the HTTP request; a plain GET is served a file, a WebSocket upgrade with the key or from an
allowed local origin is accepted. True only for an accepted WebSocket.

### method `ReDefinition.Dashboard.WebSocketServer.QueryValue(string,string)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L194)

The value of a parameter in the request's query string, URI-decoded; null where it has none.

### field `ReDefinition.Dashboard.WebSocketServer.ContentTypes`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L207)

The file types served, by extension, with their content types; any other file is not found.

### method `ReDefinition.Dashboard.WebSocketServer.ServeFile(System.IO.Stream,string)`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L215)

The dashboard's files, from the web folder only: "/" is index.html, nothing outside the folder.

### method `ReDefinition.Dashboard.WebSocketServer.Reply(System.IO.Stream,string)`

[line 246](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L246)

An empty HTTP answer with that status; a client already gone is ignored.

### method `ReDefinition.Dashboard.WebSocketServer.ReadLoop(Client)`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L254)

Reads the client's frames: text messages, joined from their fragments, go to MessageReceived; pings
are answered; a close, an unmasked or an oversized frame ends the connection.

### method `ReDefinition.Dashboard.WebSocketServer.ReadExact(System.IO.Stream,int)`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L294)

Exactly that many bytes from the stream; throws where it ends before.

### class `ReDefinition.Dashboard.WebSocketServer.Client`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L308)

One WebSocket connection, with its own writer thread that sends the queued frames.

### field `ReDefinition.Dashboard.WebSocketServer.Client.tcp`

[line 312](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L312)

The connection, the frames waiting to be written under their lock, the signal that wakes the
writer, and whether the client is closed.

### field `ReDefinition.Dashboard.WebSocketServer.Client.queueLock`

[line 313](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L313)

(with the comment of the run above)

### field `ReDefinition.Dashboard.WebSocketServer.Client.queue`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L314)

(with the comment of the run above)

### field `ReDefinition.Dashboard.WebSocketServer.Client.wake`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L315)

(with the comment of the run above)

### field `ReDefinition.Dashboard.WebSocketServer.Client.closed`

[line 316](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L316)

(with the comment of the run above)

### property `ReDefinition.Dashboard.WebSocketServer.Client.Stream`

[line 319](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L319)

The connection's stream, read by the reader thread and written by the writer thread.

### property `ReDefinition.Dashboard.WebSocketServer.Client.Origin`

[line 321](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L321)

The Origin header of the handshake, null where the client sent none.

### field `ReDefinition.Dashboard.WebSocketServer.Client.State`

[line 323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L323)

&lt;summary&gt;State the dashboard keeps per client (its subscriptions); owned by the caller.&lt;/summary&gt;

### constructor `ReDefinition.Dashboard.WebSocketServer.Client.Client(TcpClient,System.IO.Stream,string)`

[line 326](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L326)

A client on a connection whose handshake is done.

### method `ReDefinition.Dashboard.WebSocketServer.Client.StartWriter`

[line 332](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L332)

Starts the writer thread (WriteLoop).

### field `ReDefinition.Dashboard.WebSocketServer.Client.Dropped`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L338)

&lt;summary&gt;Set when a frame was dropped for a slow reader; whoever sends changes only resends all.&lt;/summary&gt;

### method `ReDefinition.Dashboard.WebSocketServer.Client.SendText(string)`

[line 341](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L341)

Queues a text frame; from any thread.

### method `ReDefinition.Dashboard.WebSocketServer.Client.EnqueueFrame(int,byte[])`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L347)

Frames the payload, unmasked and unfragmented as a server sends it, queues it and wakes the writer.

### method `ReDefinition.Dashboard.WebSocketServer.Client.WriteLoop`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L364)

The writer thread: writes the queued frames as they come; a failed write closes the client.

### method `ReDefinition.Dashboard.WebSocketServer.Client.Close`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/WebSocketServer.cs#L384)

Ends the writer and closes the connection, which ends the reader too; safe to call twice.

