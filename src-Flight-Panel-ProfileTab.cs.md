# src/Flight/Panel/ProfileTab.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs)

### class `ReDefinition.Flight.Panel.ProfileTab`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L18)

One profile of the flight panel, as a tab of KSP's maneuver panel: its
readouts in KSP's own blocks, copies of the orbit tab's apoapsis block
(ResultApoapsis: 88 by 64, KSP's emboss frame, a title and two value fields;
sharedassets7). A readout with two values takes the whole block; one with a
single value the block without its second field, 42 high. They fill columns
top down, as many as the tab's height takes, and the columns run left to
right; the panel grows to the right for more than two (FlightPanel.Resize).
Readouts that do not apply now (a target's, without one) leave their place.
KSP calls UpdateUIElements while its panel is open, every
updateCooldownSeconds.

### constant `ReDefinition.Flight.Panel.ProfileTab.CellWidth`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L22)

In KSP's UI units: a block's width, the gap between columns, and the height of a block with two values and
with one.

### constant `ReDefinition.Flight.Panel.ProfileTab.Gap`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L23)

(with the comment of the run above)

### constant `ReDefinition.Flight.Panel.ProfileTab.PairHeight`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L24)

(with the comment of the run above)

### constant `ReDefinition.Flight.Panel.ProfileTab.SingleHeight`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.ProfileTab.Profile`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L31)

Which profile of FlightProfiles.Current this tab shows as KSP builds it;
copied along as KSP instantiates the tab. From then on the tab holds the
profile itself (Bound), so that deleting or adding one moves no tab to
another's readouts; a tab whose profile is gone stays empty.

### field `ReDefinition.Flight.Panel.ProfileTab.Bound`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L34)

The profile the tab shows, once bound (SetInitialValues).

### class `ReDefinition.Flight.Panel.ProfileTab.Cell`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L37)

One readout's block on the tab.

### field `ReDefinition.Flight.Panel.ProfileTab.Cell.Readout`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L40)

The readout; its block; its value field and its second one (null for none); whether it shows now.

### field `ReDefinition.Flight.Panel.ProfileTab.Cell.Block`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.ProfileTab.Cell.Value`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L42)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.ProfileTab.Cell.Second`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L43)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.ProfileTab.Cell.Shown`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L44)

(with the comment of the run above)

### field `ReDefinition.Flight.Panel.ProfileTab.cells`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L48)

The tab's blocks in the profile's order, and how many columns they fill.

### field `ReDefinition.Flight.Panel.ProfileTab.columns`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L49)

(with the comment of the run above)

### method `ReDefinition.Flight.Panel.ProfileTab.SetInitialValues`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L52)

KSP sets the tab up: bound to its profile, its blocks built and filled.

### method `ReDefinition.Flight.Panel.ProfileTab.IsTabInteractable`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L60)

The tab can always be picked.

### method `ReDefinition.Flight.Panel.ProfileTab.Build`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L66)

The blocks anew, for the profile as it stands.

### method `ReDefinition.Flight.Panel.ProfileTab.Anchor(RectTransform,float)`

[line 120](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L120)

The block hangs from its top left, CellWidth wide and `height` high.

### method `ReDefinition.Flight.Panel.ProfileTab.UpdateUIElements`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L127)

Every block's values anew, a block hidden where its readout does not apply now; laid out again where that changed.

### method `ReDefinition.Flight.Panel.ProfileTab.Text(System.Func<ReadoutFrame,string>,ReadoutFrame)`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L158)

The readout's text; "-" where reading it fails.

### method `ReDefinition.Flight.Panel.ProfileTab.Layout(bool)`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L172)

The shown blocks top down in columns as high as the tab, left to right;
the panel as wide as they need.

### property `ReDefinition.Flight.Panel.ProfileTab.Width`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L198)

How wide the tab's shown blocks stand.

### method `ReDefinition.Flight.Panel.ProfileTab.OnEnable`

[line 204](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/Panel/ProfileTab.cs#L204)

Shown again: the panel takes the tab's width.

