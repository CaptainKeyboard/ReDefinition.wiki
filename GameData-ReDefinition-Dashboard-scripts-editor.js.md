# GameData/ReDefinition/Dashboard/scripts/editor.js

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js)

## script `GameData/ReDefinition/Dashboard/scripts/editor.js`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L1)

The dashboard's VAB and SPH page, published as window.EditorPage for widget.js.

### function `run`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L18)

Sends a command to the mod through the dashboard's link.

### function `change`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L20)

Sends one of the planner's changes, e.change[...] with its arguments joined by commas.

### function `fixed`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L25)

A number with exactly digits decimals in the viewer's locale; "-" without one.

### function `tonnes`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L27)

A mass in tonnes, two decimals.

### function `speed`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L29)

A speed or delta-v in whole metres a second.

### function `burn`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L31)

A burn time as hours, minutes and seconds, the leading zero parts left out; "-" without a burn.

### function `stat`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L38)

One figure: its plate label over the value on an LCD; over marks it red, past what the building allows.

### function `renderShip`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L44)

Draws the Engineer tab from e.ship: the craft's figures against the building's limits, the stage table,
the resources and the crew; without parts only "No vessel yet".

### function `of`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L56)

A figure followed by "of" the building's limit, where the building has one.

### function `part`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L93)

A part of the planner under its header bar, folded where the player folded it.

### function `button`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L98)

A planner button; cmd is the command a tap sends (none for a button handled otherwise).

### function `chooser`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L100)

A button that folds out the planner's list named list for the row a, b, as its own button does.

### function `choice`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L102)

One option of a choice, lit when on; a tap sends cmd.

### function `bar`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L104)

A delta-v bar: each piece its share in its stage's colour, the rest left empty.

### function `renderPlan`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L108)

Draws the planner tab from e.plan in its four parts: craft and sections, route, fuel plan and thrust.

### function `stepHtml`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L149)

A step on the route: where it goes, who flies it, its bar and delta-v; the grey lines, its
choices, and in red what blocks it.

### function `fuelHtml`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L166)

The fuel plan: each step with what it needs and leaves, its stages with Use and Drop after.

### function `thrustHtml`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L183)

The thrust part: each step that burns, with what it needs and has and how fast it turns; its stages,
RCS, burns, notes and body.

### function `row`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L187)

A table row of rich-text cells.

### function `openPicker`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L200)

The list a planner button folds out, asked of the mod and shown over the page; a tap picks.

### function `closePicker`

[line 208](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L208)

Hides the folded-out list and forgets what it was for.

### function `renderPicker`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L210)

Fills the folded-out list once the mod's answer to this very request arrives; older answers are ignored.

### function `showTab`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L222)

Shows the Engineer or the planner tab, remembers it, and has widget.js subscribe that tab's keys.

### function `render`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L232)

Draws the page from the frame's data: each tab only when its data is new. connected is false in the demo.

### function `build`

[line 244](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L244)

Wires the tabs, the planner's buttons, folds and altitude fields, and the list, once when the page is set up.

### function `c`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L287)

Text in a rich-text colour, as the mod's rows write it.

### function `demo`

[line 289](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L289)

The made-up frame for the demo, built once: the Kerbal X with a Mun plan.

### function `step`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L292)

A demo route step, the fields not given left empty.

### function `fuelStage`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L294)

A demo stage of the fuel plan, in its colour, usable and droppable.

### function `demoRun`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/editor.js#L354)

Without the game, a picked list shows the bodies.

