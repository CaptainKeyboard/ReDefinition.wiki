# src/Window/ToolbarTakeover.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs)

### class `ReDefinition.Window.ToolbarTakeover`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L34)

Hides the toolbar buttons of the mods whose settings are bundled here,
for the run, and brings them back when the bundling is switched off. Only
where ReDefinition's window opens the mod's own (IBundledMod.OwnWindow) or a
dialog of the mod's (DIALOG): what the rows leave out stays reachable -- a
build without the method its registration names for that window keeps its
button.

KSP's launcher, decompiled: ApplicationLauncherButton.VisibleInScenes is
public, and its setter calls ApplicationLauncher.DetermineVisibility,
which moves the button to the launcher's visible or hidden list. So
NEVER hides a button and the value it had brings it back; nothing is
removed, and the mod keeps its button. Whose a button is: the assembly
of its click handler (onTrue), looked up once per button. The mods make
their buttons anew in every scene, some a little after the launcher is
ready, so this looks every two seconds.

A button made through ToolbarControl (TUFX's) has ToolbarControl's
handler, so it is found by the namespace it registered with -- the
instances' tcList, nameSpace and stockButton, decompiled. Only KSP's own
launcher is touched: Blizzy's toolbar saves its layout to its own file
whenever a button's visibility changes (toolbar-settings.dat), so a
button there stays.

### field `ReDefinition.Window.ToolbarTakeover.hidden`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L38)

The buttons hidden here with the scenes they had, whose each button is (null for none of the bundled mods), and
the mods whose hiding the log has told.

### field `ReDefinition.Window.ToolbarTakeover.owners`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarTakeover.reported`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarTakeover.modList`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L45)

The launcher's lists of mod buttons, shown and hidden, looked up once.

### field `ReDefinition.Window.ToolbarTakeover.modListHidden`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L46)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarTakeover.resolved`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarTakeover.tcList`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L50)

ToolbarControl's static list of its instances and their nameSpace and stockButton fields, looked up once.

### field `ReDefinition.Window.ToolbarTakeover.tcNamespace`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarTakeover.tcStock`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarTakeover.tcResolved`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarTakeover.ownButtons`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L58)

Buttons ReDefinition hides for its own reasons, whatever the bundling, by
the namespace they are registered with in ToolbarControl: shown while
their test holds (KeepOwn), with the scenes they had.

### field `ReDefinition.Window.ToolbarTakeover.ownHidden`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L59)

(with the comment of the run above)

### method `ReDefinition.Window.ToolbarTakeover.KeepOwn(string,Func<bool>)`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L63)

Hides the ToolbarControl button of that namespace while the test says false, shows it again once it says true.

### method `ReDefinition.Window.ToolbarTakeover.Refresh`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L70)

Every two seconds and at once after a change: ReDefinition's own buttons, then the bundled mods' buttons hidden
or shown again as the bundling and the player's choices say.

### method `ReDefinition.Window.ToolbarTakeover.OpenOwnWindow(IBundledMod)`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L149)

The mod's own settings window, through its own toolbar button, hidden
or not: the click handler behind it opens the window
(ApplicationLauncherButton.SetTrue, decompiled, sets the toggle's
state with the call made). Off first where the button still stands
on -- its window closed by its own close button, which not every mod
reports back to its button. False where it has no button here: none
in this scene, or one on Blizzy's toolbar only.

### method `ReDefinition.Window.ToolbarTakeover.CanHide(IBundledMod)`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L171)

Whether ReDefinition could hide this mod's button at all: it names one,
and ReDefinition's window opens the mod's own window in its place, or a
dialog the mod gives it (DIALOG).

### method `ReDefinition.Window.ToolbarTakeover.WouldHide(IBundledMod)`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L180)

Whether it is hidden: it could be, and the player has not kept it
(BundledSettings.HidesButton).

### method `ReDefinition.Window.ToolbarTakeover.HasButton(IBundledMod)`

[line 186](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L186)

Whether the mod has a toolbar button in this scene; false where looking throws.

### method `ReDefinition.Window.ToolbarTakeover.Hides(IBundledMod)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L200)

Whether the mod's button is one hidden here: then its own window has
no way to be closed but the one this mod adds (ModWindowClose).

### method `ReDefinition.Window.ToolbarTakeover.CloseOwnWindow(IBundledMod)`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L214)

The mod's own window closed the way its button closes it. A window
opened by its hotkey can leave the button off, and turning off what is
off calls nothing: it is turned on first without a call
(UIRadioButton.SetState, CallType.APPLICATIONSILENT, decompiled).

### method `ReDefinition.Window.ToolbarTakeover.ButtonOf(IBundledMod)`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L225)

The mod's button: the one ToolbarControl made for its namespace, else the launcher's button its assembly owns.

### method `ReDefinition.Window.ToolbarTakeover.Hide(ApplicationLauncherButton,IBundledMod)`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L248)

Hides the button, its scenes kept to give back, and logs it once per mod.

### method `ReDefinition.Window.ToolbarTakeover.KeepOff(ApplicationLauncherButton)`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L274)

A button hidden here that stands on again. When a scene starts, KSP's
launcher moves every button into its new layout and switches each on
there (SpawnSimpleLayout, UIList.AddItem); DetermineVisibility then moves
a button only between its shown and hidden lists, so one in the hidden
list already stays on screen (ApplicationLauncher, decompiled). It is
switched off as the launcher's SetHidden does it.

### method `ReDefinition.Window.ToolbarTakeover.SwitchOff(ApplicationLauncherButton)`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L281)

Switches the button's object off and has the launcher lay out its list again.

### field `ReDefinition.Window.ToolbarTakeover.scaleModList`

[line 292](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L292)

ApplicationLauncher.ScaleModList, looked up on first use.

### method `ReDefinition.Window.ToolbarTakeover.SwitchOnWhereShown(ApplicationLauncherButton)`

[line 297](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L297)

The counterpart of KeepOff: the launcher switches a button on only as it
moves it from its hidden list, so one switched off here while it stood in
the shown list is switched on here.

### method `ReDefinition.Window.ToolbarTakeover.CachedOwner(ApplicationLauncherButton)`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L304)

The bundled mod a button belongs to, looked up once per button.

### method `ReDefinition.Window.ToolbarTakeover.HideToolbarControlButtons`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L314)

Hides the ToolbarControl buttons of the bundled mods that are to be hidden.

### method `ReDefinition.Window.ToolbarTakeover.OwnButtons`

[line 335](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L335)

The buttons KeepOwn names, hidden or shown again as their test says, as
the bundled mods' are (Hide, KeepOff, Show).

### method `ReDefinition.Window.ToolbarTakeover.OwnerByNamespace(string)`

[line 381](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L381)

The installed bundled mod registered with that namespace in ToolbarControl; null for none.

### method `ReDefinition.Window.ToolbarTakeover.ResolveToolbarControl`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L391)

ToolbarControl is optional; without it, or in another shape, only its
buttons stay.

### method `ReDefinition.Window.ToolbarTakeover.Show(ApplicationLauncherButton)`

[line 411](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L411)

One button back where it was: the mod is still bundled, only its button
stays. Its scenes are kept where the launcher throws, so the next pass
tries again instead of leaving it hidden with nothing to restore to.

### method `ReDefinition.Window.ToolbarTakeover.RestoreAll`

[line 442](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L442)

Every hidden button shown again with its scenes; one that throws is kept for the next pass.

### method `ReDefinition.Window.ToolbarTakeover.Forget`

[line 489](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L489)

Buttons destroyed with their scene.

### method `ReDefinition.Window.ToolbarTakeover.Prune(Dictionary<ApplicationLauncherButton,T>)`

[line 496](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L496)

Drops the destroyed buttons from a table.

### method `ReDefinition.Window.ToolbarTakeover.Owner(ApplicationLauncherButton)`

[line 510](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L510)

The bundled mod whose assembly holds the button's click handler; null for none.

### method `ReDefinition.Window.ToolbarTakeover.ModButtons`

[line 531](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L531)

The launcher's mod buttons, shown and hidden -- a copy, since hiding
one moves it from one list to the other.

### method `ReDefinition.Window.ToolbarTakeover.Add(List<ApplicationLauncherButton>,FieldInfo)`

[line 550](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L550)

Adds the buttons of one of the launcher's lists.

