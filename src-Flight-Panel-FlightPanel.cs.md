# src/Flight/Panel/FlightPanel.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs)

### class `ReDefinition.Flight.Panel.FlightPanelHooks`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L37)

The flight panel: KSP's maneuver panel with the player's profiles in place of
its three orbit tabs (docs/player/flight-panel.md). KSP builds the panel's
tabs from ManeuverNodeEditorManager.maneuverNodeEditorTabs as its Start runs,
each tab a copy of a prefab with a button beside the others (setupAllTabs;
decompiled). A prefix on that Start puts a tab of our own per profile in
place of the orbit, advanced orbit and intercept tabs (the left side's); the
maneuver node's own tabs, on the right, stay. The rendezvous tab takes the
intercept tab's name, by which KSP finds it for its target caption.

The panel grows to the right where a profile needs more than its two
columns: its left pane (LeftPane, 185 wide) by as much, its right pane
(RightPane, at 185) and the whole (UIModeManNodeEditor, 313) with it, and the
mode buttons beside it (UIModeSelector, a UIPanelTransition whose states 3 and
4 serve the maneuver modes; sharedassets7, FlightUIModeController's
UIPanelStates) by as much again.

It switches to the profile of the situation the vessel is in once that has
held (FlightProfiles.Held), while the setting says so
(OwnSettings.FlightPanelAuto). A tab the player picks stays until the
situation changes.

A profile added or deleted in the editor gets or loses its tab at once
(Refresh): ours are taken out of KSP's lists of tabs and buttons and made
anew the way its setupAllTabs makes them.

The prefix is installed once as the game starts (FlightPanelHooks), before
any flight scene's panel starts.

### method `ReDefinition.Flight.Panel.FlightPanelHooks.Awake`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L41)

Installs the prefix and the postfix on the panel's Start, once per game.

### class `ReDefinition.Flight.Panel.FlightPanel`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L48)

The flight panel in a flight scene, as the comment above describes: its tabs, its widening and its switching.

### field `ReDefinition.Flight.Panel.FlightPanel.hooked`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L53)

Whether the hooks are installed; the scene's flight panel, for the hooks.

### field `ReDefinition.Flight.Panel.FlightPanel.current`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightPanel.BlockTemplate`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L57)

KSP's apoapsis block from the orbit tab, kept switched off as the template of a readout's block.

### field `ReDefinition.Flight.Panel.FlightPanel.KeptPosition`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L60)

The position KSP's transitions animate from, kept privately (UIPanelTransition.panelPosition).

### field `ReDefinition.Flight.Panel.FlightPanel.leftPane`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L65)

The maneuver panel's left pane, right pane and whole; the mode buttons' transition; how much wider the panel
stands now.

### field `ReDefinition.Flight.Panel.FlightPanel.rightPane`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightPanel.root`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightPanel.selector`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightPanel.applied`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L69)

(with the comment of the run above)

### method `ReDefinition.Flight.Panel.FlightPanel.Awake`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L72)

The hooks find this scene's panel.

### method `ReDefinition.Flight.Panel.FlightPanel.Hook`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L78)

Once, at the game's start, before any flight scene's panel starts.

### method `ReDefinition.Flight.Panel.FlightPanel.OnDestroy`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L91)

The profile editor closes with the scene.

### method `ReDefinition.Flight.Panel.FlightPanel.BeforeStart(ManeuverNodeEditorManager)`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L98)

Before KSP builds its tabs: the profiles in place of its orbit tabs.

### method `ReDefinition.Flight.Panel.FlightPanel.Replace(ManeuverNodeEditorManager)`

[line 115](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L115)

Puts a tab per profile in place of KSP's orbit, advanced orbit and intercept tabs, and keeps the apoapsis block as
the readouts' template.

### field `ReDefinition.Flight.Panel.FlightPanel.holder`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L143)

Holds the template and the tabs' prefabs, switched off, under the manager.

### field `ReDefinition.Flight.Panel.FlightPanel.replaced`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L145)

The profiles stand in this panel in place of KSP's orbit tabs.

### field `ReDefinition.Flight.Panel.FlightPanel.orbitTab`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L146)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightPanel.interceptTab`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L147)

(with the comment of the run above)

### method `ReDefinition.Flight.Panel.FlightPanel.Template(FlightProfile,int)`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L150)

The prefab of a profile's tab, the `index`th of FlightProfiles.Current.

### field `ReDefinition.Flight.Panel.FlightPanel.LeftButtons`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L167)

KSP's list of the left pane's tab buttons, not public.

### method `ReDefinition.Flight.Panel.FlightPanel.AfterStart(ManeuverNodeEditorManager)`

[line 173](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L173)

After KSP built its tabs: the tab buttons narrowed to fit the pane
(KSP's are 44 wide, three of them), and a pencil after them, a copy of
one without its toggle, that opens the profile editor for the tab shown.

### method `ReDefinition.Flight.Panel.FlightPanel.Pencil(ManeuverNodeEditorManager)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L194)

The pencil after the tab buttons: a copy of KSP's tab button prefab with a Button that opens the profile editor
on the tab shown.

### method `ReDefinition.Flight.Panel.FlightPanel.Narrow(ManeuverNodeEditorManager,List<ManeuverNodeEditorTabButton>)`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L242)

The tab buttons as wide as lets them and the pencil share KSP's pane,
at most KSP's 44.

### field `ReDefinition.Flight.Panel.FlightPanel.LeftTabsParent`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L263)

KSP's members, not public: the parents of the left tabs and of their buttons, the tab button prefab, and a tab's
Setup.

### field `ReDefinition.Flight.Panel.FlightPanel.LeftButtonsParent`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L265)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightPanel.ButtonPrefab`

[line 267](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L267)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightPanel.SetupTab`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L269)

(with the comment of the run above)

### method `ReDefinition.Flight.Panel.FlightPanel.Refresh(int,bool)`

[line 276](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L276)

The tabs after the editor changed the profiles, `show` the one to open:
where the same profiles stand in the same order, their names on their
buttons and, with `build`, each built anew; otherwise ours taken out of KSP's lists and made
again, their buttons before the pencil.

### method `ReDefinition.Flight.Panel.FlightPanel.Shown(ManeuverNodeEditorManager)`

[line 352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L352)

The profile of the tab shown.

### method `ReDefinition.Flight.Panel.FlightPanel.Icons(PanelSituation,ManeuverNodeEditorTab,ManeuverNodeEditorTab,Sprite,Sprite)`

[line 366](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L366)

KSP's own icons for the orbit and the intercept; ours for the others
(GameData/ReDefinition/Icons/FlightPanel\_\*.png, tools/make\_icon.py).

### method `ReDefinition.Flight.Panel.FlightPanel.Icon(string)`

[line 388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L388)

One of the panel's own icons, by name; null where it is not loaded.

### method `ReDefinition.Flight.Panel.FlightPanel.Resize(ProfileTab,float)`

[line 397](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L397)

A tab asks for `width`: the panel grows to the right by what it needs
beyond the two columns KSP's pane holds, or back.

### method `ReDefinition.Flight.Panel.FlightPanel.Grow(ProfileTab,float)`

[line 409](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L409)

The left pane, the whole panel, and the right pane's and the mode buttons' states moved by what the tab needs
beyond two columns.

### method `ReDefinition.Flight.Panel.FlightPanel.Move(UIPanelTransition,float,int[])`

[line 437](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L437)

A transition's `states` by `delta` sideways, and where it stands in one of
them, its panel and the position it keeps to animate from.

### field `ReDefinition.Flight.Panel.FlightPanel.rightTransition`

[line 451](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L451)

The right pane's own transition; null where it has none.

### method `ReDefinition.Flight.Panel.FlightPanel.Find(ProfileTab)`

[line 454](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L454)

Finds the panes, the panel and the mode buttons' transition once; false where the panes are not found.

### constant `ReDefinition.Flight.Panel.FlightPanel.Interval`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L474)

How often, in seconds, the situation is looked at; when next; the situation the panel last switched for.

### field `ReDefinition.Flight.Panel.FlightPanel.next`

[line 475](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L475)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.FlightPanel.chosen`

[line 476](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L476)

(with the comment of the run above)

### method `ReDefinition.Flight.Panel.FlightPanel.Update`

[line 480](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/FlightPanel.cs#L480)

Every frame the profile editor ticks; every Interval, while the setting says so, the panel opens the held
situation's profile once that situation changes.

