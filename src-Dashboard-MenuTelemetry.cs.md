# src/Dashboard/MenuTelemetry.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs)

## class `ReDefinition.Dashboard.MenuTelemetry`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L13)

What the dashboard's menu page shows and does, in no vessel: the game's scene, KSP's progress
while it loads, the saves to go on with, and loading one or quitting from the main menu.

### constant `ReDefinition.Dashboard.MenuTelemetry.SavesEvery`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L16)

A save is looked for again at most this often, and only in the scenes that show the list.

### field `ReDefinition.Dashboard.MenuTelemetry.Save.SfsTime, MetaTime`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L21)

when persistent.sfs and persistent.loadmeta were last written

### field `ReDefinition.Dashboard.MenuTelemetry.Save.Entry`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L22)

what the list shows of it (Entry)

### field `ReDefinition.Dashboard.MenuTelemetry.saves`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L26)

The saves read so far by folder name, the list as JSON when it was last made, and when that was.

### field `ReDefinition.Dashboard.MenuTelemetry.savesShown`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L27)

(with the comment of the run above)

### field `ReDefinition.Dashboard.MenuTelemetry.savesRead`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L28)

(with the comment of the run above)

### constant `ReDefinition.Dashboard.MenuTelemetry.LoadAgainAfter`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L31)

When a load was last asked for: a second one within LoadAgainAfter is not taken, so that
two dashboards, or a tap twice, do not load twice; a load KSP refused can be asked again.

### field `ReDefinition.Dashboard.MenuTelemetry.loadAskedAt`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L32)

(with the comment of the run above)

### property `ReDefinition.Dashboard.MenuTelemetry.Scene`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L35)

g.scene: the scene KSP has loaded, by its GameScenes name (MAINMENU, SPACECENTER, FLIGHT ...).

### property `ReDefinition.Dashboard.MenuTelemetry.KspVersion`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L41)

As a save's summary writes it: 1.12.5.

### method `ReDefinition.Dashboard.MenuTelemetry.Versions`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L52)

KSP's own version and this mod's.

### method `ReDefinition.Dashboard.MenuTelemetry.Loading`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L63)

While KSP loads at its start: the step it is at, how far it is, as its loading screen's bar
has it, and the seconds since the start; null in every other scene.

### method `ReDefinition.Dashboard.MenuTelemetry.LoadFraction(float[],bool[],float)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L93)

As KSP's loading screen counts it: the loaders done before the first one not done, and that
one's share, by their weights over the weight of all of them.

### method `ReDefinition.Dashboard.MenuTelemetry.Saves`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L113)

The saves, last played first, as one JSON array; null outside the main menu and the scenes
reached from it, so that no folder is read in flight.

### method `ReDefinition.Dashboard.MenuTelemetry.Read(string,string,Func<double,string>)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L129)

The saves in root: every folder with a persistent.sfs, what its .loadmeta (KSP's own summary,
written by its Load dialog and with each save) says of it, last played first. A summary is
read again only when its file has changed.

### method `ReDefinition.Dashboard.MenuTelemetry.Entry(string,DateTime,string,string,Func<double,string>)`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L170)

One save: its name and when it was last saved, and where KSP's summary is there, its mode,
date, funds, science, reputation, contracts and vessels, and the KSP version it was made with
where that is another.

### method `ReDefinition.Dashboard.MenuTelemetry.Number(ConfigNode,string,double)`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L202)

A value of the summary read as a number; false where it is missing or none.

### method `ReDefinition.Dashboard.MenuTelemetry.Date(double)`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L208)

In the game's calendar, as KSP writes a date: the Kerbin or the Earth one, or a mod's.

### field `ReDefinition.Dashboard.MenuTelemetry.LoadDialogFinished`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L215)

The main menu's private end of its Load dialog, which loads the save of that name; null where KSP has none.

### method `ReDefinition.Dashboard.MenuTelemetry.Load(string[])`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L221)

g.load[name]: the save loaded as KSP's Load dialog does, through the main menu's own end of
that dialog (its upgrade pipeline and all). The name comes URI-encoded, so that commas and
brackets in it survive the command's syntax.

### method `ReDefinition.Dashboard.MenuTelemetry.Quit`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L244)

g.quit: from the main menu only, where nothing is left unsaved.

### method `ReDefinition.Dashboard.MenuTelemetry.LogLine(string)`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L252)

A line in KSP.log under the dashboard's tag.

## class `ReDefinition.Dashboard.MenuTelemetry.Save`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/MenuTelemetry.cs#L19)

One save as last read: its files' times, by which a change is seen, and its entry in the list.

