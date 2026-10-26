# src/Dashboard/Telemetry.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs)

### class `ReDefinition.Dashboard.Telemetry`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L15)

&lt;summary&gt;
The keys a dashboard can read and the commands it can run. The key names and the bracket
syntax (&lt;c&gt;f.setThrottle[0.5]&lt;/c&gt;) follow Telemachus' API (https://github.com/TeaGuild/Telemachus-1,
MIT), so dashboards written for it keep working; what is behind them is this mod's own code.
Unlike Telemachus nothing here depends on an antenna part or on the vessel's power.
&lt;/summary&gt;

### delegate `ReDefinition.Dashboard.Telemetry.Reader`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L18)

A key's value on the active vessel, from the arguments in its brackets.

### delegate `ReDefinition.Dashboard.Telemetry.Action`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L20)

A command run on the active vessel with the arguments in its brackets.

### field `ReDefinition.Dashboard.Telemetry.readers`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L23)

The vessel's keys and commands by name, read and run in flight only, while the game is not paused.

### field `ReDefinition.Dashboard.Telemetry.actions`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L24)

(with the comment of the run above)

### delegate `ReDefinition.Dashboard.Telemetry.SceneReader`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L28)

Keys and commands with no vessel, read and run in every scene: the menu's, the game's, the Space
Center's and the editors' pages.

### delegate `ReDefinition.Dashboard.Telemetry.SceneAction`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L30)

A command of that kind, run with the arguments in its brackets.

### field `ReDefinition.Dashboard.Telemetry.sceneReaders`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L32)

Those keys and commands by name, and the readers for each page's scene that keep state between reads.

### field `ReDefinition.Dashboard.Telemetry.sceneActions`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L33)

(with the comment of the run above)

### field `ReDefinition.Dashboard.Telemetry.menu`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Dashboard.Telemetry.ksc`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Dashboard.Telemetry.editor`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L36)

(with the comment of the run above)

### field `ReDefinition.Dashboard.Telemetry.fuel`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L37)

(with the comment of the run above)

### field `ReDefinition.Dashboard.Telemetry.resourceFrame`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L40)

Resource totals are summed over the whole vessel once per frame and then looked up per key.

### field `ReDefinition.Dashboard.Telemetry.resources`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Dashboard.Telemetry.CustomGroups`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L44)

KSP's ten custom action groups, behind v.ag1Value .. v.ag10Value and f.ag1 .. f.ag10.

### constructor `ReDefinition.Dashboard.Telemetry.Telemetry`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L52)

Registers every key and command by name, grouped by the page and the part of the game they belong to.

### method `ReDefinition.Dashboard.Telemetry.PauseState`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L276)

&lt;summary&gt;0 flight scene ok, 1 paused, 5 not in the flight scene (Telemachus' p.paused values).&lt;/summary&gt;

### method `ReDefinition.Dashboard.Telemetry.TryRead(string,object)`

[line 284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L284)

&lt;summary&gt;Reads a key; false when the key is unknown or has no value right now.&lt;/summary&gt;

### field `ReDefinition.Dashboard.Telemetry.Steps`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L302)

How finely a value is sent: no finer than the dashboard shows it, so a value that has not
changed on the screen is not sent again. Distances as the readouts show them (whole metres,
then 0.01 km, 0.01 Mm, 0.01 Gm), speeds to 0.1 m/s, times to 0.1 s, directions to 1e-4.

### constructor `ReDefinition.Dashboard.Telemetry.Telemetry(#2)`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L305)

Fills Steps: each rounded key with the step it is sent in, which may depend on the value's size.

### method `ReDefinition.Dashboard.Telemetry.Round(string,object)`

[line 324](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L324)

&lt;summary&gt;The value rounded to what the dashboard shows of it; directions to 1e-4.&lt;/summary&gt;

### method `ReDefinition.Dashboard.Telemetry.TryRun(string)`

[line 343](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L343)

&lt;summary&gt;Runs a command on the active vessel, or one of every scene. Must be called on the main thread.&lt;/summary&gt;

### method `ReDefinition.Dashboard.Telemetry.IsKnown(string)`

[line 357](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L357)

Whether the name is a key or a command here, read or run in any scene; arguments do not matter.

### method `ReDefinition.Dashboard.Telemetry.Resource(Vessel,string[],int)`

[line 367](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L367)

r.resource[name] (index 0) and r.resourceMax[name] (index 1): the vessel's amount or capacity of that
resource, 0 where it carries none.

### field `ReDefinition.Dashboard.Telemetry.nodeLead`

[line 388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L388)

The share of a node's burn to lie before the node (o.nodeLead), half until the dashboard sets it.

### method `ReDefinition.Dashboard.Telemetry.BurnTime(Vessel,double)`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L394)

&lt;summary&gt;
Seconds to burn dv at full thrust, stage by stage as KSP's delta-v readout sees them
(rocket equation per stage), or null when the stages cannot burn it.
&lt;/summary&gt;

### method `ReDefinition.Dashboard.Telemetry.SpeedShown(Vessel)`

[line 414](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L414)

The speed the navball shows, by its speed mode.

### method `ReDefinition.Dashboard.Telemetry.FirstNode(Vessel)`

[line 427](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L427)

The vessel's first maneuver node, null without one or before the solver exists.

### method `ReDefinition.Dashboard.Telemetry.CircularizeAtApoapsis(Vessel)`

[line 437](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L437)

&lt;summary&gt;
Adds a maneuver node at the next apoapsis whose prograde burn makes the orbit circular
there: the circular speed at that height, sqrt(mu / r), less the speed the vessel will have.
&lt;/summary&gt;

### method `ReDefinition.Dashboard.Telemetry.Frame(Vessel,Vector3d,Vector3d,Vector3d)`

[line 461](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L461)

&lt;summary&gt;The vessel's north, east and up in world space (all unit vectors).&lt;/summary&gt;

### method `ReDefinition.Dashboard.Telemetry.Local(Vessel,Vector3d)`

[line 476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L476)

A world direction in the vessel's north, east, up frame, as the navball keys send it.

### method `ReDefinition.Dashboard.Telemetry.Local(Vessel,Vector3)`

[line 484](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L484)

The same for a single-precision direction, such as a transform's axis.

### method `ReDefinition.Dashboard.Telemetry.Prograde(Vessel)`

[line 490](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L490)

&lt;summary&gt;The direction the navball's prograde marker shows, by the speed display mode.&lt;/summary&gt;

### method `ReDefinition.Dashboard.Telemetry.Group(Vessel,KSPActionGroup,string[])`

[line 504](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L504)

Toggles an action group, or with an argument sets it to true or false.

### method `ReDefinition.Dashboard.Telemetry.Float(string[],int)`

[line 512](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L512)

The argument at i as a number with a decimal point; throws where it is missing or none, which fails
the command (DashboardServer.Run logs it).

### method `ReDefinition.Dashboard.Telemetry.Split(string,string,string[])`

[line 518](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/Telemetry.cs#L518)

&lt;summary&gt;"f.setThrottle[0.5]" becomes ("f.setThrottle", ["0.5"]).&lt;/summary&gt;

