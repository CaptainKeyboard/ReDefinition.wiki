# src/Hud/Panel/FlightPanel.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs)

## class `ReDefinition.Hud.Panel.FlightPanelHooks`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L33)

The flight panel: KSP's maneuver panel with the player's profiles in place of
its three orbit tabs (docs/player/flight-panel.md). KSP builds the panel's
tabs from ManeuverNodeEditorManager.maneuverNodeEditorTabs as its Start runs,
each tab a copy of a prefab with a button beside the others (setupAllTabs;
decompiled). A prefix on that Start puts a tab of our own per profile in
place of the orbit, advanced orbit and intercept tabs (the left side's); the
maneuver node's own tabs, on the right, stay. The rendezvous tab takes the
intercept tab's name, by which KSP finds it for its target caption.

The panel grows to the right where a profile needs more than its two
columns (Resize).

It switches to the profile of the situation the vessel is in once that has
held (FlightProfiles.Held), while the setting says so
(OwnSettings.FlightPanelAuto). A tab the player picks stays until the
situation changes.

A profile added or deleted in the editor gets or loses its tab at once
(Refresh).

The prefix is installed once as the game starts (FlightPanelHooks), before
any flight scene's panel starts.

### method `ReDefinition.Hud.Panel.FlightPanelHooks.Awake`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L37)

Installs the prefix and the postfix on the panel's Start, once per game.

## class `ReDefinition.Hud.Panel.FlightPanel`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L44)

The flight panel in a flight scene, as the comment above describes: its tabs, its widening and its switching.

### field `ReDefinition.Hud.Panel.FlightPanel.hooked`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L49)

Whether the hooks are installed; the scene's flight panel, for the hooks.

### field `ReDefinition.Hud.Panel.FlightPanel.current`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightPanel.BlockTemplate`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L53)

KSP's apoapsis block from the orbit tab, kept switched off as the template of a readout's block.

### field `ReDefinition.Hud.Panel.FlightPanel.KeptPosition`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L56)

The position KSP's transitions animate from, kept privately (UIPanelTransition.panelPosition).

### field `ReDefinition.Hud.Panel.FlightPanel.leftPane`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L61)

The maneuver panel's left pane, right pane and whole; the mode buttons' transition; how much wider the panel
stands now.

### field `ReDefinition.Hud.Panel.FlightPanel.rightPane`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightPanel.root`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightPanel.selector`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightPanel.applied`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L65)

(with the comment of the run above)

### method `ReDefinition.Hud.Panel.FlightPanel.Awake`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L68)

The hooks find this scene's panel.

### method `ReDefinition.Hud.Panel.FlightPanel.Hook`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L74)

Once, at the game's start, before any flight scene's panel starts.

### method `ReDefinition.Hud.Panel.FlightPanel.OnDestroy`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L87)

The profile editor closes with the scene.

### method `ReDefinition.Hud.Panel.FlightPanel.BeforeStart(ManeuverNodeEditorManager)`

[line 94](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L94)

Before KSP builds its tabs: the profiles in place of its orbit tabs.

### method `ReDefinition.Hud.Panel.FlightPanel.Replace(ManeuverNodeEditorManager)`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L111)

Puts a tab per profile in place of KSP's orbit, advanced orbit and intercept tabs, and keeps the apoapsis block as
the readouts' template.

### field `ReDefinition.Hud.Panel.FlightPanel.holder`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L139)

Holds the template and the tabs' prefabs, switched off, under the manager.

### field `ReDefinition.Hud.Panel.FlightPanel.replaced`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L141)

The profiles stand in this panel in place of KSP's orbit tabs.

### field `ReDefinition.Hud.Panel.FlightPanel.orbitTab`

[line 142](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L142)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightPanel.interceptTab`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L143)

(with the comment of the run above)

### method `ReDefinition.Hud.Panel.FlightPanel.Template(FlightProfile,int)`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L146)

The prefab of a profile's tab, the `index`th of FlightProfiles.Current.

### field `ReDefinition.Hud.Panel.FlightPanel.LeftButtons`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L163)

KSP's list of the left pane's tab buttons, not public.

### method `ReDefinition.Hud.Panel.FlightPanel.AfterStart(ManeuverNodeEditorManager)`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L169)

Runs after KSP built its tabs. It narrows the tab buttons to fit the pane
(KSP's are 44 wide, three of them). It adds a pencil after them, a copy of
one without its toggle, that opens the profile editor for the tab shown.

### method `ReDefinition.Hud.Panel.FlightPanel.Pencil(ManeuverNodeEditorManager)`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L190)

The pencil after the tab buttons: a copy of KSP's tab button prefab with a Button that opens the profile editor
on the tab shown.

### method `ReDefinition.Hud.Panel.FlightPanel.Narrow(ManeuverNodeEditorManager,List<ManeuverNodeEditorTabButton>)`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L238)

The tab buttons as wide as lets them and the pencil share KSP's pane,
at most KSP's 44.

### field `ReDefinition.Hud.Panel.FlightPanel.LeftTabsParent`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L259)

KSP's members, not public: the parents of the left tabs and of their buttons, the tab button prefab, and a tab's
Setup.

### field `ReDefinition.Hud.Panel.FlightPanel.LeftButtonsParent`

[line 261](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L261)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightPanel.ButtonPrefab`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L263)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightPanel.SetupTab`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L265)

(with the comment of the run above)

### method `ReDefinition.Hud.Panel.FlightPanel.Refresh(int,bool)`

[line 273](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L273)

Brings the tabs up to date after the editor changed the profiles. A profile added or
deleted gets or loses its tab at once. `show` is the one to open. Where the same
profiles stand in the same order, their names go on their buttons and, with `build`,
each is built anew. Otherwise ours are taken out of KSP's lists of tabs and buttons
and made anew the way its setupAllTabs makes them, their buttons before the pencil.

### method `ReDefinition.Hud.Panel.FlightPanel.Shown(ManeuverNodeEditorManager)`

[line 349](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L349)

The profile of the tab shown.

### method `ReDefinition.Hud.Panel.FlightPanel.Icons(PanelSituation,ManeuverNodeEditorTab,ManeuverNodeEditorTab,Sprite,Sprite)`

[line 363](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L363)

KSP's own icons for the orbit and the intercept; ours for the others
(GameData/ReDefinition/Icons/FlightPanel\_\*.png, tools/make\_icon.py).

### method `ReDefinition.Hud.Panel.FlightPanel.Icon(string)`

[line 385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L385)

One of the panel's own icons, by name; null where it is not loaded.

### method `ReDefinition.Hud.Panel.FlightPanel.Resize(ProfileTab,float)`

[line 398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L398)

A tab asks for `width`. The panel grows to the right by what the tab needs
beyond the two columns KSP's pane holds, or back. Its left pane (LeftPane, 185 wide)
grows by as much. Its right pane (RightPane, at 185) and the whole
(UIModeManNodeEditor, 313) grow with it. The mode buttons beside it (UIModeSelector,
a UIPanelTransition whose states 3 and 4 serve the maneuver modes; sharedassets7,
FlightUIModeController's UIPanelStates) grow by as much again.

### method `ReDefinition.Hud.Panel.FlightPanel.Grow(ProfileTab,float)`

[line 410](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L410)

The left pane, the whole panel, and the right pane's and the mode buttons' states moved by what the tab needs
beyond two columns.

### method `ReDefinition.Hud.Panel.FlightPanel.Move(UIPanelTransition,float,int[])`

[line 438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L438)

A transition's `states` by `delta` sideways, and where it stands in one of
them, its panel and the position it keeps to animate from.

### field `ReDefinition.Hud.Panel.FlightPanel.rightTransition`

[line 452](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L452)

The right pane's own transition; null where it has none.

### method `ReDefinition.Hud.Panel.FlightPanel.Find(ProfileTab)`

[line 455](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L455)

Finds the panes, the panel and the mode buttons' transition once; false where the panes are not found.

### constant `ReDefinition.Hud.Panel.FlightPanel.Interval`

[line 475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L475)

How often, in seconds, the situation is looked at; when next; the situation the panel last switched for.

### field `ReDefinition.Hud.Panel.FlightPanel.next`

[line 476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L476)

(with the comment of the run above)

### field `ReDefinition.Hud.Panel.FlightPanel.chosen`

[line 477](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L477)

(with the comment of the run above)

### method `ReDefinition.Hud.Panel.FlightPanel.Update`

[line 481](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/Panel/FlightPanel.cs#L481)

Every frame the profile editor ticks; every Interval, while the setting says so, the panel opens the held
situation's profile once that situation changes.

