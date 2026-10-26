# src/Flight/HudTooltips.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs)

### class `ReDefinition.Flight.HudTooltipsFlight`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L34)

Tooltips for the buttons of KSP's HUD that have none, in KSP's own wording --
a name or two words, as "Toggle SAS", "Docking Mode", "Warp to Sunrise"
(TooltipController\_Text on KSP's own buttons; sharedassets7, with KSP's
dictionary) -- and with KSP's own tooltip (UiHygiene.Tooltip):

the staging stack, in flight and in the editors: a stage's plus and minus
buttons (StageGroup.addButton, deleteButton), its delta-v bar, which opens
and closes its details (StageGroup.DeltaVHeadingObject; the click is the
group's, StageGroup.OnPointerClick), the total delta-v's button
(StageManager.deltaVTotalButton), and the button of KSP's delta-v tools on
the toolbar (DeltaVApp.appLauncherButton);

in flight: the alarm clock's button in the time panel (TimeFrame/alarmButton),
the altimeter's mode switch (AltitudeModeButton) and the navball's speed
field, a click on which goes from surface to orbit to target
(SpeedDisplay.button);

in the editors: the staging's reset button (StageManager.resetButton), which
also asks before it resets.

Stages come and go, and KSP builds its HUD over the first frames: looked at
twice a second, and set only where the tooltip is not there yet.

### constant `ReDefinition.Flight.HudTooltipsFlight.LookFor`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L43)

The flight's three buttons, each set as soon as it is found, looked for
over the first half minute of the scene, as KSP builds its HUD: the
alarm clock's through a search of every loaded object, the costly one,
at growing intervals (0.5 s, doubled each time), the others at every
pass. Then what was not found is written to the log, and none is looked
for again.

### field `ReDefinition.Flight.HudTooltipsFlight.modeSet, alarmSet, speedSet, done`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Flight.HudTooltipsFlight.giveUpAt, alarmNext, alarmEvery`

[line 45](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L45)

(with the comment of the run above)

### method `ReDefinition.Flight.HudTooltipsFlight.Awake`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L48)

The half minute to look for the flight's buttons starts with the scene.

### method `ReDefinition.Flight.HudTooltipsFlight.Pass`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L55)

The staging stack's tooltips, then the flight's three buttons, each until it is found or the half minute is over.

### class `ReDefinition.Flight.HudTooltipsEditor`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L114)

The editors' tooltips, with the staging's reset button, which asks before it resets.

### field `ReDefinition.Flight.HudTooltipsEditor.ResetMethod`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L119)

KSP's StageManager.Reset, not public: what the reset button does once the player agrees; the button whose click
asks now.

### field `ReDefinition.Flight.HudTooltipsEditor.asking`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L121)

(with the comment of the run above)

### field `ReDefinition.Flight.HudTooltipsEditor.asks`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L123)

The reset asks first in this scene (OwnSettings.StagingResetAsks).

### method `ReDefinition.Flight.HudTooltipsEditor.Awake`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L126)

Reads whether the reset asks first in this scene.

### method `ReDefinition.Flight.HudTooltipsEditor.Pass`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L133)

The staging stack's tooltips, the reset button's, and its click made to ask first.

### method `ReDefinition.Flight.HudTooltipsEditor.Ask(StageManager)`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L150)

Asks before the staging is reset as KSP's reset button would.

### class `ReDefinition.Flight.HudTooltips`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L161)

The tooltips both scenes share: the staging stack's and the delta-v tools' button, checked twice a second.

### field `ReDefinition.Flight.HudTooltips.next`

[line 164](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L164)

When the next pass runs; whether one failed, which ends the passes for the scene.

### field `ReDefinition.Flight.HudTooltips.failed`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L165)

(with the comment of the run above)

### property `ReDefinition.Flight.HudTooltips.Tips`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L167)

The tooltips in this scene (OwnSettings.HudTooltips).

### method `ReDefinition.Flight.HudTooltips.Awake`

[line 170](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L170)

Reads whether the tooltips are on in this scene.

### method `ReDefinition.Flight.HudTooltips.Update`

[line 176](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L176)

A pass twice a second; one that fails is logged and ends the passes.

### method `ReDefinition.Flight.HudTooltips.Pass`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L193)

The staging stack's tooltips: the total delta-v's button, each stage's plus, minus and delta-v bar, and the delta-v
tools' button.

### method `ReDefinition.Flight.HudTooltips.Tip(HarmonyLib.AccessTools.FieldRef<StageGroup,T>,StageGroup,string)`

[line 214](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L214)

The tooltip on the stage's part that `field` reaches, where the stage has it.

### method `ReDefinition.Flight.HudTooltips.Tip(GameObject,string)`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L221)

Only where it is not there yet: asked for twice a second.

### method `ReDefinition.Flight.HudTooltips.Above(Transform,string)`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L230)

The first transform of that name from `from` upwards.

### method `ReDefinition.Flight.HudTooltips.Named(Transform,string)`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/HudTooltips.cs#L238)

The first transform of that name under `under`, hidden ones too.

