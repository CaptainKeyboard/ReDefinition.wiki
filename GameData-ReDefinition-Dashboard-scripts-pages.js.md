# GameData/ReDefinition/Dashboard/scripts/pages.js

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/pages.js)

## script `GameData/ReDefinition/Dashboard/scripts/pages.js`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/pages.js#L1)

The scene pages' shared helpers, published as window.Pages for menu.js, ksc.js and editor.js.

### function `esc`

[line 6](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/pages.js#L6)

What the scene pages (menu.js, ksc.js, editor.js) share: their hold buttons, how they write
numbers and times, and text made safe for their HTML.

### function `num`

[line 8](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/pages.js#L8)

A finite number as it is, anything else (missing, NaN, text) as null.

### function `whole`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/pages.js#L10)

A number rounded and grouped in the viewer's locale; "-" without one.

### function `hold`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/pages.js#L13)

A button that fires once held for ms; its bar (.prog) fills while it is held.

### function `stop`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/pages.js#L17)

Ends a hold early: the timer and the bar's animation stop, the bar empties.

### function `tick`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/pages.js#L23)

Fills the bar by the share of ms held so far, once per animation frame.

### function `holdButton`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/pages.js#L30)

The HTML of a hold button for hold(): its label, a HOLD hint and the empty bar; attrs go into the tag.

### function `ago`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/pages.js#L33)

Real time since a moment, for when a save was played.

### function `minutes`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/pages.js#L43)

Minutes and seconds, for KSP's loading.

### function `span`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/pages.js#L45)

Game time in the game's calendar (g.calendar, Kerbin's without it): years and days, then hh:mm:ss.

### function `two`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/pages.js#L52)

A clock field with a leading zero.

### function `countdown`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/pages.js#L56)

T- before a moment, T+ after it.

### function `rich`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/pages.js#L61)

KSP's rich text, as the mod's own panels write it (the planner's rows), as HTML: its colours,
bold, italic and underline; a &lt;pos=..&gt; column as a gap; sizes and alignment dropped. Everything else
stays text.

