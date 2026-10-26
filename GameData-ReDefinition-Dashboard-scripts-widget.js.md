# GameData/ReDefinition/Dashboard/scripts/widget.js

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js)

### script `GameData/ReDefinition/Dashboard/scripts/widget.js`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L1)

The dashboard's flight panels, its link to the mod and its demo; it shows the scene pages (menu.js, ksc.js,
editor.js) in their scenes and gives them window.Dashboard.

### function `copyRows`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L20)

An arrangement with f applied to every row of its one-, two- and three-row forms.

### function `mirror`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L22)

An arrangement mirrored left to right: every row's panels in reverse order.

### function `saveLayout`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L36)

Keeps the layout choice in the browser's storage, where there is one.

### function `arrangement`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L38)

The arrangement shown: the custom one once edited, else the chosen preset's (Default for an unknown one).

### function `rowWidth`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L40)

A row's width in layout pixels: its panels and the gaps between them.

### function `sizeOf`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L42)

The layout size [width, height] of an arrangement's rows, the padding round them included.

### function `place`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L47)

The standard row is the stylesheet's grid, which keeps the navball in the middle of the Xeneon
Edge; every other arrangement is placed here.

### function `fitScreen`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L66)

Lays the panels out: in iCUE the one-row arrangement in the widget's own size; in a browser the
arrangement scaled to the window and centred in it.

### function `applyIcueSettings`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L85)

iCUE: the arrangement from the widget's settings.

### function `isFullscreen`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L99)

Whether the page shows in full screen, WebKit's prefixed API included.

### function `addBrowserButtons`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L101)

Adds the LAYOUT and full-screen buttons to the navball panel's right column; nothing in iCUE.

### function `add`

[line 105](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L105)

Appends one button to the column: its id, lens content, tooltip and click.

### function `mark`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L120)

Lights the full-screen button as the state is, and fits the layout to the new size.

### function `openArranger`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L130)

Opens the arranger bar, or closes it with open false; called again after each change to draw its buttons anew.

### function `button`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L139)

One of the bar's buttons, its data attribute carrying what it sets; on lights it.

### function `editable`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L156)

Editing starts from what is shown: the preset becomes the custom arrangement.

### function `where`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L164)

The row and place of a panel in the rows, null when it is in none.

### function `choosePanel`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L166)

A tap on a panel while arranging: chooses it, unchooses it on a second tap, or swaps it with the chosen one.

### function `moveRow`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L177)

Moves the chosen panel to the end of the row above (dir -1) or below (1); a row's last panel stays.

### function `markChosen`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L185)

Outlines the chosen panel, and no other.

### function `arrangeTaps`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L187)

While arranging, a tap on a panel chooses it instead of working its controls.

### function `arranging`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L190)

Whether the arranger is open.

### function `block`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L192)

Swallows a touch on the panels while arranging, so no control under it works.

### function `num`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L214)

A finite number as it is, anything else (missing, NaN, text) as null.

### function `lcd`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L216)

Readouts as number and unit; the unit is drawn small.

### function `dist`

[line 218](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L218)

A distance as an LCD readout: whole metres, then km from 10 km on, Mm and Gm; "-" without one.

### function `speed`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L227)

A speed as an LCD readout: m/s with one decimal, km/s with two from 10 km/s on; "-" without one.

### function `clock`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L229)

A time span as [d] hh:mm:ss with Kerbin's six-hour days; empty for none or a negative one.

### function `two`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L233)

A clock field with a leading zero.

### function `truthy`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L237)

Whether a value the mod sends means on: true, 1 or the text True.

### function `send`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L240)

Sends an object to the mod as JSON while the connection is open; otherwise it is dropped.

### function `run`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L242)

Commands go to the mod, or without it to the demo rocket.

### function `buildUi`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L249)

Builds the flight panels' controls from the tables above (resource tapes, toggles, SAS modes, action
groups, warp, extras) and wires them and the levers, once at start.

### function `mk`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L257)

Adds a button to parent: its class, content and tap; key names the data that lights it (data-k).

### function `extra`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L277)

Views and the game; the lit ones show a state.

### function `lead`

[line 287](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L287)

A click handler that moves the node's lead (the share of the burn before the node) by step percent, within 0 to 100.

### function `holdButton`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L295)

Stage fires only when held, so a stray touch cannot launch or separate anything.

### function `stop`

[line 298](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L298)

Ends a hold early: the timer and the bar's animation stop, the bar empties.

### function `tick`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L302)

Fills the bar by the share of HOLD held so far, once per animation frame.

### function `abortLever`

[line 311](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L311)

Abort in two steps: the clear cover is pushed up (it shuts again by itself after a while),
then the lever under it is pulled all the way down. A lever let go early springs back.

### function `close`

[line 316](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L316)

Shuts the cover again.

### function `keepOpen`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L318)

Keeps the cover open for SHUT\_AFTER from now.

### function `coverUp`

[line 331](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L331)

Lets go of the cover: lifted more than halfway it stays open, else it falls shut.

### function `leverUp`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L358)

Lets go of the lever before the bottom: it springs back and nothing fires.

### function `setThrottleView`

[line 366](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L366)

The throttle lever: its handle follows the finger anywhere along the slot.

### function `throttleLever`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L375)

Wires the throttle slot: a press or drag puts the lever where the finger is and sends the throttle, at
most every 80 ms.

### function `apply`

[line 378](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L378)

Sets the throttle at the finger's height on the slot.

### function `el`

[line 395](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L395)

An element by id, looked up once and kept.

### function `put`

[line 397](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L397)

Writes an element's HTML when it differs from what it shows.

### function `putText`

[line 399](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L399)

Writes an element's text when it differs from what it shows.

### function `putStyle`

[line 401](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L401)

Sets one style property of a node when it differs from the value last set under key.

### function `render`

[line 406](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L406)

Writes the flight panels from the data: readouts, node, orbit, stage, resource tapes, throttle, lit
buttons and warp.

### function `tsigned`

[line 422](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L422)

Countdowns read "T- hh:mm:ss" as at apoapsis and periapsis, and "T+" once passed.

### function `renderBall`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L466)

The navball and its readout follow every update; the panels around it at most 30 times a second,
and only after new data, writing only what changed.

### function `signed`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L480)

Fixed width: every number padded to its longest form (HDG 359, PIT -90, ROL -180), signed.

### function `scenePage`

[line 496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L496)

The scene page shown; null while the flight panels show.

### function `keysOf`

[line 498](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L498)

A page's keys may change while it shows, with its tab: then they are a function.

### function `resubscribe`

[line 500](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L500)

Swaps the subscription to the shown page's present keys, for a page whose keys change with its tab.

### function `pageFor`

[line 509](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L509)

The page the data calls for: by scene, the flight panels for scenes without a page, the page shown while
the scene is unknown or between two; without the game the demo the address asks for.

### function `showPage`

[line 518](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L518)

Shows a page and swaps the subscribed keys from the last page's to its own; the flight panels are
fitted to the screen anew.

### function `subscription`

[line 529](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L529)

The keys the flight panels read.

### function `connect`

[line 537](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L537)

Connects to the mod, and again every 3 s while it cannot; asks for COMMON at RATE\_MS.

### function `unit`

[line 556](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L556)

A vector scaled to length 1.

### function `turnTowards`

[line 560](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L560)

Turns v towards to by at most maxRad, at an even pace at any angle (about the axis between
them; straight opposite, about axis). Blending the two vectors instead would hardly move v when
they point nearly opposite.

### function `demoRun`

[line 570](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L570)

Carries out a command on the demo rocket, as the mod would on the vessel.

### function `demoFrame`

[line 604](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L604)

The demo rocket's frame at the moment t (ms): attitude, orbit, node, resources and switches.

### function `off`

[line 623](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L623)

A direction off the nose by a, for the demo's markers.

### function `dryAt`

[line 631](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L631)

The marks (shares of the fuel left) at which boosters still burning run dry; emptyAt: whether one
ran dry within the last 6 % of the fuel, or the fuel is gone.

### function `saveSteerPrefs`

[line 674](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L674)

Keeps the two switches in the browser's storage, where there is one.

### function `onBall`

[line 687](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L687)

A point on the screen as a direction from the ball's centre, in the ball's screen frame
(right, up, towards the viewer); points off the ball are pulled onto its rim.

### function `cross`

[line 695](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L695)

The cross product of two 3-vectors.

### function `dot3`

[line 697](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L697)

The dot product of two 3-vectors.

### function `rollOf`

[line 701](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L701)

The roll as the readout shows it (against the horizon), and the top that gives a roll at a nose.
Straight up or down the roll has no meaning, and the turned top is kept as it is.

### function `topForRoll`

[line 703](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L703)

The top that gives a roll at the nose T; straight up or down, fallback.

### function `dragTarget`

[line 715](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L715)

The ball turned the finger (or the fingers' midpoint) from v0 to v1, and two fingers turned its
picture by phi counter-clockwise. What lies in the middle now (and what lies above it) was,
before, the middle (and the top) turned back by both; in north/east/up through the attitude at
the start. Returns the target's nose and top, six numbers. Turning the picture counter-clockwise
is what rolling right looks like on the navball. The top turns with the ball, so the target
goes over the zenith without turning round; with ROLL LOCK the roll is held instead.

### function `turnTarget`

[line 727](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L727)

The target's nose and top the drag d gives, the picture turned by phi: what dragTarget sends without
ROLL LOCK.

### function `back`

[line 732](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L732)

Turns a direction in the ball's screen frame back by the drag's turn, then by phi about the line of sight.

### function `screen`

[line 744](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L744)

A world direction in the frame the ball is seen from (right, top, nose).

### function `tapTarget`

[line 753](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L753)

The target's nose and top a tap at d.x0, d.y0 gives.

### function `setRoll`

[line 770](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L770)

Sets the target's roll (as the readout shows it) to what `to` makes of it: snapped to the nearest
multiple of 45 degrees, or 0; without a target the vessel's attitude is the one turned.

### function `snapRoll`

[line 784](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L784)

Snaps the target's roll to the nearest 45 degrees.

### function `levelRoll`

[line 786](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L786)

Levels the target's roll to 0.

### function `setupSteering`

[line 790](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L790)

Wires the steering by touch: drags and taps on the ball, the roll buttons, snap, level, ROLL LOCK and
VIEW TGT.

### function `showDot`

[line 793](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L793)

Shows the drag dot under the finger, or under the two fingers' midpoint.

### function `pair`

[line 803](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L803)

The two fingers' midpoint and the angle between them.

### function `present`

[line 809](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L809)

The attitude a gesture starts from: the vessel's, the target (or the vessel's attitude) as the base
to turn, and the axes the ball is seen from.

### function `end`

[line 847](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L847)

A finger lifted: a short, still tap sets the target under it; the drag ends with its finger, a
two-finger drag with either.

### function `showPrefs`

[line 862](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L862)

Lights ROLL LOCK and VIEW TGT as they are set, and names the view.

### function `off(#2)`

[line 874](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L874)

The roll button let go.

### function `steerTick`

[line 879](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L879)

Sends the drag's target and the held roll every 50 ms while they last, and v.steerLetGo once the drag ends.

### function `fineStep`

[line 905](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L905)

The fine step at an altitude: 100 m below 100 km, 1 km below 1000 km, 10 km above.

### function `jogZone`

[line 907](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L907)

The slider's zone at a deflection: 0 in the middle, then fine steps, ten times and a hundred times them.

### function `stepAltitude`

[line 910](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L910)

One step from altitude m towards dir at the zone's size: onto its grid where m is off it, else one
along it; never below 0.

### function `stepLabel`

[line 917](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L917)

A step size as the knob shows it: 100m, 10km.

### function `altText`

[line 920](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L920)

The target altitude as its steps show it: metres below 10 km, then km with one decimal, then whole km.
With step (metres) the digit that the next step changes is marked, as a cursor under it.

### function `setupAltitude`

[line 935](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L935)

Wires the altitude slider, the curve switch, reset and play/pause.

### function `end(#2)`

[line 952](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L952)

The slider let go: it springs back to the middle, and the altitude reached is sent.

### function `altitudeTick`

[line 967](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L967)

Steps the altitude each frame while the slider is held, and shows it: the stepped value, the mod's
target or the present altitude.

### function `curveShown`

[line 1003](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L1003)

A mod from before auto sends only whether the curve is an S-curve.

### function `renderSteerButtons`

[line 1005](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L1005)

Shows the play/pause button and the curve switch as the mod has them, writing them only on a change.

### function `frame`

[line 1026](https://github.com/CaptainKeyboard/ReDefinition/blob/main/GameData/ReDefinition/Dashboard/scripts/widget.js#L1026)

One drawing loop at the display's pace: whatever arrived since the last frame is drawn once.

