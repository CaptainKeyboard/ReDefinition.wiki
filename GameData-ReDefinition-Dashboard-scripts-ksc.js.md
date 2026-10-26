# GameData/ReDefinition/Dashboard/scripts/ksc.js

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/ksc.js)

### script `GameData/ReDefinition/Dashboard/scripts/ksc.js`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/ksc.js#L1)

The dashboard's Space Center page, published as window.KscPage for widget.js.

### function `stat`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/ksc.js#L28)

One figure: its plate label over the value on an LCD.

### function `renderBuildings`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/ksc.js#L32)

The buildings' buttons in BUILDINGS' order, a tap entering one; destroyed ones marked, levels as pips
in a career. Buildings the mod does not send are left out.

### function `renderVessels`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/ksc.js#L49)

The vessels in flight, each with its body, situation, mission time and a FLY button held to switch to it.

### function `renderAlarms`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/ksc.js#L63)

The alarms, each with its countdown and a WARP TO button that warps to it at a tap.

### function `renderContracts`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/ksc.js#L73)

The active contracts, each with its rewards and, where it has one, the countdown to its deadline.

### function `reward`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/ksc.js#L76)

A contract's funds, science and reputation, the ones it gives.

### function `changed`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/ksc.js#L84)

Each list drawn again only when the mod sends it anew.

### function `render`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/ksc.js#L92)

Draws the page from the frame's data: figures, warp and crew where they changed, lists sent anew,
the clocks when g.ut moves on. connected is false in the demo.

### function `build`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/ksc.js#L128)

Wires the warp, quicksave and main-menu buttons, once when the page is set up.

### function `warp`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/ksc.js#L130)

A click handler that asks for the warp rate index to() gives, never below 1x.

### function `index`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/ksc.js#L132)

The warp rate index KSP is at now, from the last data.

### function `demo`

[line 144](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/ksc.js#L144)

The made-up frame for the demo at the moment now (ms): game time runs at the demo's warp rate.

### function `demoRun`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/ksc.js#L174)

The demo's time warp; every other command does nothing without the game.

