# src/Window/ToolbarTakeover.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs)

## class `ReDefinition.Window.ToolbarTakeover`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L35)

Hides the toolbar buttons of the mods whose settings are bundled here,
for the run, and brings them back when the bundling is switched off. Only
where ReDefinition's window opens the mod's own (IBundledMod.OwnWindow) or a
dialog of the mod's (DIALOG), so that what the rows leave out stays reachable.
A build without the method its registration names for that window keeps its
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

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L39)

The buttons hidden here with the scenes they had, whose each button is (null for none of the bundled mods), and
the mods whose hiding the log has told.

### field `ReDefinition.Window.ToolbarTakeover.owners`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarTakeover.reported`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarTakeover.modList`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L46)

The launcher's lists of mod buttons, shown and hidden, looked up once.

### field `ReDefinition.Window.ToolbarTakeover.modListHidden`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarTakeover.resolved`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarTakeover.tcList`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L51)

ToolbarControl's static list of its instances and their nameSpace and stockButton fields, looked up once.

### field `ReDefinition.Window.ToolbarTakeover.tcNamespace`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L52)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarTakeover.tcStock`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarTakeover.tcResolved`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Window.ToolbarTakeover.ownButtons`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L59)

Buttons ReDefinition hides for its own reasons, whatever the bundling, by
the namespace they are registered with in ToolbarControl: shown while
their test holds (KeepOwn), with the scenes they had.

### field `ReDefinition.Window.ToolbarTakeover.ownHidden`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L60)

(with the comment of the run above)

### method `ReDefinition.Window.ToolbarTakeover.KeepOwn(string,Func<bool>)`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L64)

Hides the ToolbarControl button of that namespace while the test says false, shows it again once it says true.

### method `ReDefinition.Window.ToolbarTakeover.Refresh`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L71)

Every two seconds and at once after a change: ReDefinition's own buttons, then the bundled mods' buttons hidden
or shown again as the bundling and the player's choices say.

### method `ReDefinition.Window.ToolbarTakeover.OpenOwnWindow(IBundledMod)`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L150)

The mod's own settings window, through its own toolbar button, hidden
or not: the click handler behind it opens the window
(ApplicationLauncherButton.SetTrue, decompiled, sets the toggle's
state with the call made). Off first where the button still stands
on -- its window closed by its own close button, which not every mod
reports back to its button. False where it has no button here: none
in this scene, or one on Blizzy's toolbar only.

### method `ReDefinition.Window.ToolbarTakeover.CanHide(IBundledMod)`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L172)

Whether ReDefinition could hide this mod's button at all: it names one,
and ReDefinition's window opens the mod's own window in its place, or a
dialog the mod gives it (DIALOG).

### method `ReDefinition.Window.ToolbarTakeover.WouldHide(IBundledMod)`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L181)

Whether it is hidden: it could be, and the player has not kept it
(BundledSettings.HidesButton).

### method `ReDefinition.Window.ToolbarTakeover.HasButton(IBundledMod)`

[line 187](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L187)

Whether the mod has a toolbar button in this scene; false where looking throws.

### method `ReDefinition.Window.ToolbarTakeover.Hides(IBundledMod)`

[line 201](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L201)

Whether the mod's button is one hidden here: then its own window has
no way to be closed but the one this mod adds (ModWindowClose).

### method `ReDefinition.Window.ToolbarTakeover.CloseOwnWindow(IBundledMod)`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L215)

The mod's own window closed the way its button closes it. A window
opened by its hotkey can leave the button off, and turning off what is
off calls nothing: it is turned on first without a call
(UIRadioButton.SetState, CallType.APPLICATIONSILENT, decompiled).

### method `ReDefinition.Window.ToolbarTakeover.ButtonOf(IBundledMod)`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L226)

The mod's button: the one ToolbarControl made for its namespace, else the launcher's button its assembly owns.

### method `ReDefinition.Window.ToolbarTakeover.Hide(ApplicationLauncherButton,IBundledMod)`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L249)

Hides the button, its scenes kept to give back, and logs it once per mod.

### method `ReDefinition.Window.ToolbarTakeover.KeepOff(ApplicationLauncherButton)`

[line 277](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L277)

A button hidden here that stands on again.
When a scene starts, KSP's
launcher moves every button into its new layout and switches each on
there (SpawnSimpleLayout, UIList.AddItem).
DetermineVisibility then moves
a button only between its shown and hidden lists, so one in the hidden
list already stays on screen (ApplicationLauncher, decompiled).
It is switched off as the launcher's SetHidden does it.

### method `ReDefinition.Window.ToolbarTakeover.SwitchOff(ApplicationLauncherButton)`

[line 284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L284)

Switches the button's object off and has the launcher lay out its list again.

### field `ReDefinition.Window.ToolbarTakeover.scaleModList`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L295)

ApplicationLauncher.ScaleModList, looked up on first use.

### method `ReDefinition.Window.ToolbarTakeover.SwitchOnWhereShown(ApplicationLauncherButton)`

[line 300](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L300)

The counterpart of KeepOff: the launcher switches a button on only as it
moves it from its hidden list, so one switched off here while it stood in
the shown list is switched on here.

### method `ReDefinition.Window.ToolbarTakeover.CachedOwner(ApplicationLauncherButton)`

[line 307](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L307)

The bundled mod a button belongs to, looked up once per button.

### method `ReDefinition.Window.ToolbarTakeover.HideToolbarControlButtons`

[line 317](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L317)

Hides the ToolbarControl buttons of the bundled mods that are to be hidden.

### method `ReDefinition.Window.ToolbarTakeover.OwnButtons`

[line 338](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L338)

The buttons KeepOwn names, hidden or shown again as their test says, as
the bundled mods' are (Hide, KeepOff, Show).

### method `ReDefinition.Window.ToolbarTakeover.OwnerByNamespace(string)`

[line 384](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L384)

The installed bundled mod registered with that namespace in ToolbarControl; null for none.

### method `ReDefinition.Window.ToolbarTakeover.ResolveToolbarControl`

[line 394](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L394)

ToolbarControl is optional; without it, or in another shape, only its
buttons stay.

### method `ReDefinition.Window.ToolbarTakeover.Show(ApplicationLauncherButton)`

[line 414](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L414)

One button back where it was: the mod is still bundled, only its button
stays. Its scenes are kept where the launcher throws, so the next pass
tries again instead of leaving it hidden with nothing to restore to.

### method `ReDefinition.Window.ToolbarTakeover.RestoreAll`

[line 445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L445)

Every hidden button shown again with its scenes; one that throws is kept for the next pass.

### method `ReDefinition.Window.ToolbarTakeover.Forget`

[line 492](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L492)

Buttons destroyed with their scene.

### method `ReDefinition.Window.ToolbarTakeover.Prune(Dictionary<ApplicationLauncherButton,T>)`

[line 499](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L499)

Drops the destroyed buttons from a table.

### method `ReDefinition.Window.ToolbarTakeover.Owner(ApplicationLauncherButton)`

[line 513](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L513)

The bundled mod whose assembly holds the button's click handler; null for none.

### method `ReDefinition.Window.ToolbarTakeover.ModButtons`

[line 534](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L534)

The launcher's mod buttons, shown and hidden -- a copy, since hiding
one moves it from one list to the other.

### method `ReDefinition.Window.ToolbarTakeover.Add(List<ApplicationLauncherButton>,FieldInfo)`

[line 553](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Window/ToolbarTakeover.cs#L553)

Adds the buttons of one of the launcher's lists.

