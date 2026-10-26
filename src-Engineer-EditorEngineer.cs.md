# src/Engineer/EditorEngineer.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs)

### class `ReDefinition.Engineer.EditorEngineer`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L30)

The planner in the VAB and the SPH: a mode of the editor beside KSP's own
-- parts, actions, crew, cargo -- with a button of its own in their bar
(docs/player/planner.md). The vessel's numbers are KSP's own delta-v
simulation's (EditorReadout), read while the planner is open.

KSP's mode buttons, read from the editor scene (sharedassets6, UnityPy)
and EditorLogic (decompiled): four Buttons in the top bar, 48 wide, placed
by hand rather than by a layout group, each drawing its tile as its own
sprite with sprite swap; the active mode's button is the one KSP makes not
interactable. KSP places them once, from the anchors crewBtnOrigPos,
cargoBtnOrigPos and editorBtnOrigPos, and moves the switch-editor button
up where the crew button is hidden. The planner button takes the place one
step right of the last mode button, and the switch-editor button the one
after it. Both are set again every frame, so that they follow whatever KSP
does to the row, and the planner's button takes the cargo button's size.

### constant `ReDefinition.Engineer.EditorEngineer.TilePath`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L34)

Where the planner button's own drawn tiles lie, without the state (Normal, Hover, Active).

### constant `ReDefinition.Engineer.EditorEngineer.RefreshInterval`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L45)

The vessel read again only where it changed: KSP modified, loaded or
started a new one (onEditorShipModified, which the part action window's
fields and resource sliders fire too; onEditorLoad, onEditorRestart),
finished its delta-v simulation (onDeltaVCalcsCompleted, which follows a
crossfeed, a resource's flow or a staging change), or its delta-v app
took another situation (onDeltaVAppAtmosphereChanged); and as the
planner opens, for what changed while it was closed (the crew).
Decompiled: UIPartActionFieldItem, UIPartActionResourceEditor,
VesselDeltaV, DeltaVAppSituation. At most one read in RefreshInterval,
so that a change and the simulation it starts make one or two reads.

### field `ReDefinition.Engineer.EditorEngineer.editor`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L49)

The editor; the planner's button, with the tile it shows as KSP's active mode (open) and as not clickable (closed);
the planner's panel once made; whether the buttons went to the log; and whether the planner stands open.

### field `ReDefinition.Engineer.EditorEngineer.button`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorEngineer.tileActive`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorEngineer.tileDisabled`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorEngineer.panel`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorEngineer.measured`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorEngineer.open`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorEngineer.switching`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L58)

Set while this view switches KSP's mode itself, so that the screen
change it causes does not close the view it is opening.

### field `ReDefinition.Engineer.EditorEngineer.nextRefresh`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorEngineer.changed`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L60)

(with the comment of the run above)

### property `ReDefinition.Engineer.EditorEngineer.Readout`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L63)

The vessel as last read from KSP's delta-v simulation, which the planner works out its plan from.

### method `ReDefinition.Engineer.EditorEngineer.Start`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L66)

Waits for the editor's own buttons, then adds the planner's button beside them and listens for the vessel's changes.

### method `ReDefinition.Engineer.EditorEngineer.OnDestroy`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L101)

Lets go of KSP's events and the canvas hook, and destroys the panel, the button and the tiles made for it.

### property `ReDefinition.Engineer.EditorEngineer.Instance`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L121)

The editor's planner while a dashboard shows it (src/Dashboard/EditorTelemetry.cs):
it asks at every update it sends, and the planner works out its plan with the panel
closed as well, as long as it keeps asking.

### constant `ReDefinition.Engineer.EditorEngineer.AskedFor`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L124)

How long, in seconds, one ask of the dashboard keeps the planner working with its panel closed; the time of the last
ask, and whether making the planner for the dashboard was tried.

### field `ReDefinition.Engineer.EditorEngineer.dashboardAsked`

[line 125](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L125)

(with the comment of the run above)

### field `ReDefinition.Engineer.EditorEngineer.dashboardTried`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L126)

(with the comment of the run above)

### method `ReDefinition.Engineer.EditorEngineer.PlannerForDashboard`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L129)

The planner, made where it was not yet; null where it cannot be.

### property `ReDefinition.Engineer.EditorEngineer.DashboardShows`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L150)

Whether the dashboard asked for the planner within the last AskedFor seconds.

### method `ReDefinition.Engineer.EditorEngineer.Awake`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L156)

The dashboard finds the planner from the scene's start on.

### method `ReDefinition.Engineer.EditorEngineer.Update`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L163)

While the planner is open or the dashboard asks: reads the vessel again where it changed, at most once per
RefreshInterval, and draws the panel, or works out its plan with the panel hidden.

### method `ReDefinition.Engineer.EditorEngineer.OnShipModified(ShipConstruct)`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L197)

KSP's events of a changed vessel: each marks the vessel to be read again.

### method `ReDefinition.Engineer.EditorEngineer.OnShipChanged`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L203)

The delta-v simulation finished, or KSP started a new vessel.

### method `ReDefinition.Engineer.EditorEngineer.OnShipLoaded(ShipConstruct,CraftBrowserDialog.LoadType)`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L209)

KSP loaded a vessel or merged one in.

### method `ReDefinition.Engineer.EditorEngineer.OnSituationChanged(DeltaVSituationOptions)`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L215)

The delta-v app took another body or altitude: the stages' numbers change with it.

### method `ReDefinition.Engineer.EditorEngineer.Toggle`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L223)

The planner button: opens the planner, or closes it back to the parts list.

### method `ReDefinition.Engineer.EditorEngineer.Open`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L230)

Opens the planner where KSP would allow a mode change, first switching to the parts mode where another is in.

### method `ReDefinition.Engineer.EditorEngineer.BringInWhenSettled`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L273)

Brings the planner in once KSP's parts panel stands in, or after three seconds at most.

### method `ReDefinition.Engineer.EditorEngineer.Close(bool)`

[line 283](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L283)

`toParts`: back to the parts list, as KSP's parts button asks; any
other mode KSP brings in itself, and takes the planner out with it.

### method `ReDefinition.Engineer.EditorEngineer.OnScreenChange(EditorScreen)`

[line 298](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L298)

KSP changed mode: the planner closes, unless it switched the mode itself as it opens.

### method `ReDefinition.Engineer.EditorEngineer.OnPartsButton`

[line 305](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L305)

KSP's parts button, which the open view makes clickable again: it
leads back to the parts list.

### method `ReDefinition.Engineer.EditorEngineer.ModeSwitchAllowed`

[line 312](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L312)

As KSP allows its own mode buttons: not while a part is held, nor while
a mode change is under way or locked.

### method `ReDefinition.Engineer.EditorEngineer.AddButton`

[line 323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L323)

The planner's button, a copy of KSP's cargo button with the planner's click, tiles and tooltip.

### field `ReDefinition.Engineer.EditorEngineer.madeFrom`

[line 361](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L361)

The copy's tiles, made from the cargo button's tiles as they are: KSP's
own, or a UI theme's (ModeButtonTiles). Made again if the cargo
button's tile changes, as when a theme sets its own after the editor
starts. The drawn tiles stand in where one cannot be made.

### method `ReDefinition.Engineer.EditorEngineer.OnGuiReady(GameScenes)`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L364)

A UI theme may have swapped the cargo button's pixels as the scene's UI got ready: the tiles are made again.

### method `ReDefinition.Engineer.EditorEngineer.TilesAgainLater`

[line 370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L370)

A second time, one second after the editor starts, for a theme that sets its tiles later.

### field `ReDefinition.Engineer.EditorEngineer.imagesOfCargo, imagesOfButton`

[line 378](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L378)

The cargo button's and the planner button's pictures, looked up once per
pair: asked for at every canvas render.

### field `ReDefinition.Engineer.EditorEngineer.cargoImage, buttonImage`

[line 379](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L379)

(with the comment of the run above)

### method `ReDefinition.Engineer.EditorEngineer.Images(Button,Image,Image)`

[line 382](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L382)

The cargo button's and the planner button's Images.

### method `ReDefinition.Engineer.EditorEngineer.Tiles(Button)`

[line 397](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L397)

Makes the planner button's tiles from the cargo button's, where the cargo button shows a tile they were not yet
made from; KSP's drawn tiles stand in for one that cannot be made.

### field `ReDefinition.Engineer.EditorEngineer.madeTiles`

[line 431](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L431)

The tiles ModeButtonTiles made, each with a texture of its own; destroyed
once the button shows newer ones, and with the editor.

### method `ReDefinition.Engineer.EditorEngineer.Made(Sprite,List<Sprite>)`

[line 434](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L434)

Keeps a made tile in the list of those to destroy, and passes it on.

### method `ReDefinition.Engineer.EditorEngineer.DestroyTiles`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L441)

Destroys the tiles made before, with their textures.

### method `ReDefinition.Engineer.EditorEngineer.Tile(string)`

[line 453](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L453)

One of the planner button's own drawn tiles, by its state.

### field `ReDefinition.Engineer.EditorEngineer.locked`

[line 463](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L463)

While a panel slides in or out, no mode button can be clicked. KSP
locks its buttons for its own transitions, but the planner's pass
its lock by; a mode chosen during one left the planner standing
beside the new panel (UIPanelTransitionManager, decompiled). KSP
sets the buttons as they belong again once the panels stand still.

### method `ReDefinition.Engineer.EditorEngineer.PanelsSliding`

[line 466](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L466)

Whether one of the editor's panels is sliding in or out.

### method `ReDefinition.Engineer.EditorEngineer.LockWhileSliding`

[line 476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L476)

Locks every mode button while a panel slides, and lets KSP set them again once the panels stand still.

### method `ReDefinition.Engineer.EditorEngineer.KeepButtons`

[line 496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L496)

Before the canvases draw, after every Update and LateUpdate: the row's
places, and which buttons can be clicked. KSP sets its buttons'
interactable state in its own update; the open view makes the parts
button clickable, which leads back to the parts list.

### method `ReDefinition.Engineer.EditorEngineer.Match(Button)`

[line 526](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L526)

The cargo button's size, anchors, scale and picture settings: the copy
was made from it, but KSP may change the original after it starts.
The first frame writes both to the log.

### method `ReDefinition.Engineer.EditorEngineer.Describe(Button)`

[line 551](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L551)

A button's size, scale, picture and place among its siblings, for the log.

### field `ReDefinition.Engineer.EditorEngineer.modes`

[line 566](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L566)

KSP's mode buttons, kept: asked for at every canvas render.

### method `ReDefinition.Engineer.EditorEngineer.Place`

[line 570](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L570)

Places the planner button one step right of the rightmost shown mode button, and KSP's switch-editor button
a step after it; the step is the distance between KSP's cargo and switch-editor anchors.

### method `ReDefinition.Engineer.EditorEngineer.MoveTo(Transform,Vector3)`

[line 592](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/EditorEngineer.cs#L592)

Written only where it changes: a write marks the layout dirty.

