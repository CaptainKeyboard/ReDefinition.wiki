# src/Dashboard/GameTelemetry.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs)

### class `ReDefinition.Dashboard.GameTelemetry`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs#L9)

What every page of a game in progress may show, in no vessel: the game's mode, its funds, science
and reputation, the time and the calendar, and time warp; saving and leaving to the main menu.

### property `ReDefinition.Dashboard.GameTelemetry.WarpShown`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs#L13)

The scenes with time warp but no vessel of their own; in flight it is there while the
flight runs.

### property `ReDefinition.Dashboard.GameTelemetry.LeavesLikeKsc`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs#L24)

The scenes saved and left as KSP's own pause menu there does it.

### method `ReDefinition.Dashboard.GameTelemetry.Mode`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs#L30)

g.mode: KSP's name of the game's mode (CAREER, SCIENCE\_SANDBOX, SANDBOX ...), null without a game.

### method `ReDefinition.Dashboard.GameTelemetry.Funds`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs#L36)

Null where the game's mode keeps none.

### method `ReDefinition.Dashboard.GameTelemetry.Science`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs#L42)

g.science: the science points to spend; null where the game's mode keeps none.

### method `ReDefinition.Dashboard.GameTelemetry.Reputation`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs#L50)

g.reputation: the space program's reputation; null where the game's mode keeps none.

### method `ReDefinition.Dashboard.GameTelemetry.Ut`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs#L58)

g.ut: the universal time in seconds, null without a game.

### method `ReDefinition.Dashboard.GameTelemetry.Date`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs#L64)

As KSP writes the date, in its calendar or a mod's.

### method `ReDefinition.Dashboard.GameTelemetry.Calendar`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs#L71)

The calendar's day and year in seconds, for countdowns written as KSP writes them.

### method `ReDefinition.Dashboard.GameTelemetry.WarpRate`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs#L78)

t.currentRate: the time warp's factor, where the scene shows warp.

### method `ReDefinition.Dashboard.GameTelemetry.WarpRateIndex`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs#L84)

t.currentRateIndex: the index of that rate in the warp mode's rates, where the scene shows warp.

### method `ReDefinition.Dashboard.GameTelemetry.SetWarp(string[])`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs#L90)

t.timeWarp[index]: one of the rates of the warp mode in force, clamped to them.

### method `ReDefinition.Dashboard.GameTelemetry.QuickSave`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs#L100)

g.quicksave: as F5 saves at the Space Center and in the Tracking Station.

### method `ReDefinition.Dashboard.GameTelemetry.MainMenu`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/GameTelemetry.cs#L108)

g.mainMenu: saved and left as the Space Center's pause menu does it.

