# GameData/ReDefinition/Dashboard/scripts/menu.js

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/menu.js)

### script `GameData/ReDefinition/Dashboard/scripts/menu.js`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/menu.js#L1)

The dashboard's menu page (KSP loading, main menu), published as window.MenuPage for widget.js.

### function `stats`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/menu.js#L21)

What a save's summary holds, as the game mode has it: funds, reputation and contracts in a career,
science there and in science mode, vessels in every mode.

### function `cell`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/menu.js#L24)

One figure of a card: its plate label over the value on an LCD.

### function `card`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/menu.js#L36)

A save's card: name, mode, in-game date, its figures, when it was played, the KSP version it was
made with where that differs, and its hold button; big is the Continue card of the latest save.

### function `renderSaves`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/menu.js#L48)

Lays out the saves, the latest as Continue and the rest below, and gives each button its hold to load.

### function `render`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/menu.js#L62)

Draws the page from the frame's data: loading progress while KSP loads, else the saves and whether
their buttons may load now. connected is false in the demo.

### function `build`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/menu.js#L105)

Gives the quit button its hold, once when the page is set up.

### function `demo`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/menu.js#L114)

The made-up frame for the demo at the moment now (ms), the loading bar cycling every 20 s.

