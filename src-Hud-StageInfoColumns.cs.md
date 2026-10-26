# src/Hud/StageInfoColumns.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs)

## class `ReDefinition.Hud.StageInfoColumnsEditor`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L26)

The stage details of KSP's staging stack in two columns once more than four
are chosen in the delta-v tools, so that each stage grows wider rather than
taller (docs/player/stage-details.md). KSP puts one line per chosen value
under the stage's info panel (StageGroup.InfoPanelLayout, its lines
StageGroupInfoItem in the private list stageGroupInfos), one below the
other. The panel is as wide as InfoPanelWidth (GameSettings.
STAGE\_GROUP\_INFO\_WIDTH\_EDITOR or \_FLIGHT, 100) and each line's name and
value are sized from that width (StageGroupInfoItem.Setup); decompiled. Here,
with more than four lines, the panel is twice as wide (InfoPanelWidth, which
KSP's slide in and out also takes). Its vertical layout gives way to a grid
of two columns filled top to bottom, and each line is sized for one column.
With four or fewer, the panel's own layout comes back. The columns follow
the panel's width as KSP slides it in and out (StageGroup.ToggleInfoPanel,
preferredWidth from 0 to InfoPanelWidth), so the lines slide in as before.
Checked before the canvases draw, after KSP's own updates of the lines.

## class `ReDefinition.Hud.StageInfoColumnsFlight`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L32)

The same columns in flight.

## class `ReDefinition.Hud.StageDetailsSetup`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L38)

Once, as the game starts: the delta-v tools' hooks installed, and KSP's delta-v line taken out once it exists.

### method `ReDefinition.Hud.StageDetailsSetup.Awake`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L42)

Kept across scenes; installs the delta-v tools' Harmony hooks.

### method `ReDefinition.Hud.StageDetailsSetup.Update`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L50)

Once KSP has made its lines (DeltaVGlobals.InitInfoLines), before any scene
builds its delta-v tools.

## class `ReDefinition.Hud.StageInfoColumns`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L70)

The stage details in columns, as the comment on StageInfoColumnsEditor has them, in the editors and in flight.
While a stage's details are out, its part icons stand in two columns as
well (StageGroup.IconsUIList, a vertical layout, swapped for IconColumnsLayout;
its column, StageIcons, and the list as wide as two icons). They move from one
column to two as the details slide in, and back as they slide out. They stay
in two columns while an icon or a stage is dragged. KSP finds where a dragged
icon lands by the icons' heights (StageGroup.GetStageGroupIndex), which in two
columns picks the row, and its placeholder (a ResizingLayoutElement among the
icons) takes a place in the grid. A stage without icons takes the width the
others have, from the size an icon had last. KSP fits the stack's hover area to
its widest stage only once a slide ends (StageManager.UpdateHoverArea, from
StageGroup.OnInfoPanelSlideComplete). The stages hang from that area, so it is
fitted every frame here, and the stages move with the slide rather than at its
end.

### constant `ReDefinition.Hud.StageInfoColumns.MostInOneColumn`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L73)

More lines than this go into two columns; the name of KSP's delta-v line.

### constant `ReDefinition.Hud.StageInfoColumns.DeltaVLine`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L74)

(with the comment of the run above)

### constant `ReDefinition.Hud.StageInfoColumns.Buttons`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L76)

The add and delete buttons beside a stage (StageManager.plusMinusButtonWidth).

### constant `ReDefinition.Hud.StageInfoColumns.IconsColumn`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L78)

KSP's icons column (StageGroup's StageIcons, LayoutElement width 50).

### field `ReDefinition.Hud.StageInfoColumns.stack`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L80)

The stack root as last seen, and KSP's own width of it.

### field `ReDefinition.Hud.StageInfoColumns.stackWidth`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L81)

(with the comment of the run above)

### method `ReDefinition.Hud.StageInfoColumns.TakeOutDeltaV`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L87)

KSP's delta-v line taken out of the values to choose; true once done. The stages'
delta-v, which KSP writes under each stage's number anyway, is no value: its line
(DeltaVAppValues.infoLines, "DELTAV") is taken out as the game starts
(StageDetailsSetup).

### constant `ReDefinition.Hud.StageInfoColumns.TwrLine`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L98)

The name of KSP's TWR line.

### field `ReDefinition.Hud.StageInfoColumns.twrWidened`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L100)

The line given both TWRs: TakeOutDeltaV runs every frame, the line keeps them.

### method `ReDefinition.Hud.StageInfoColumns.WidenTwr(DeltaVAppValues)`

[line 108](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L108)

KSP's TWR line with the TWR at the stage's end beside the one at its
start, "1.45-2.80". Each is the stage's thrust in the situation chosen against its
start mass and its end mass (DeltaVStageInfo.GetSituationTWR, startMass,
endMass; KSP's line gives the first, DeltaVGlobals.InitInfoLines;
decompiled). The thrust is the same at both ends, so the end's is the
start's times the start mass over the end mass.

### constant `ReDefinition.Hud.StageInfoColumns.Private`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L127)

StageManager's members that are not public.

### field `ReDefinition.Hud.StageInfoColumns.HoverArea`

[line 130](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L130)

KSP's StageManager.UpdateHoverArea, called every frame; null where KSP has none.

### method `ReDefinition.Hud.StageInfoColumns.HoverAreaCall`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L133)

A delegate to StageManager.UpdateHoverArea; null where it has none or it cannot be made.

### field `ReDefinition.Hud.StageInfoColumns.LayoutSnapshot.Padding`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L150)

The layout's padding, spacing and alignment, and whether it controls and stretches its children's sizes.

### field `ReDefinition.Hud.StageInfoColumns.LayoutSnapshot.Spacing`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L151)

(with the comment of the run above)

### field `ReDefinition.Hud.StageInfoColumns.LayoutSnapshot.Alignment`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L152)

(with the comment of the run above)

### field `ReDefinition.Hud.StageInfoColumns.LayoutSnapshot.ControlWidth, ControlHeight, ExpandWidth, ExpandHeight`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L153)

(with the comment of the run above)

### constructor `ReDefinition.Hud.StageInfoColumns.LayoutSnapshot.LayoutSnapshot(VerticalLayoutGroup)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L156)

Copied from the layout as it stands.

### method `ReDefinition.Hud.StageInfoColumns.LayoutSnapshot.CopyPadding`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L168)

A copy of the padding, for a layout that takes it.

### method `ReDefinition.Hud.StageInfoColumns.LayoutSnapshot.Restore(GameObject)`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L174)

A vertical layout with these settings, added to `host`.

### field `ReDefinition.Hud.StageInfoColumns.Column.LineHeight`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L191)

One line's height as KSP laid it out: the grid's cell height.

### constructor `ReDefinition.Hud.StageInfoColumns.Column.Column(VerticalLayoutGroup)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L194)

The panel's layout as it stands.

### field `ReDefinition.Hud.StageInfoColumns.columns`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L200)

Per info panel in two columns, its own layout.

### field `ReDefinition.Hud.StageInfoColumns.IconColumn.ListWidth, ColumnWidth`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L206)

The list's and its column's preferred widths, -1 where it has no layout element.

### constructor `ReDefinition.Hud.StageInfoColumns.IconColumn.IconColumn(VerticalLayoutGroup)`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L209)

The icon list's layout as it stands.

### field `ReDefinition.Hud.StageInfoColumns.iconColumns`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L215)

Per icon list in two columns, its own layout and widths.

### field `ReDefinition.Hud.StageInfoColumns.lastCell`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L217)

The size of an icon as KSP laid it out last, for a stage without icons.

### property `ReDefinition.Hud.StageInfoColumns.TwoColumnIcons`

[line 220](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L220)

A stage's icons column in two columns, from the icon size seen last.

### field `ReDefinition.Hud.StageInfoColumns.twoColumnPadding`

[line 227](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L227)

The icon list's padding across, from the last list put in two columns; whether the log had the grid; whether
something failed, which leaves the details as they are.

### field `ReDefinition.Hud.StageInfoColumns.noted`

[line 228](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L228)

(with the comment of the run above)

### field `ReDefinition.Hud.StageInfoColumns.failed`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L229)

(with the comment of the run above)

### field `ReDefinition.Hud.StageInfoColumns.columnsOn`

[line 231](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L231)

The details in two columns in this scene (OwnSettings.StageDetailColumns).

### method `ReDefinition.Hud.StageInfoColumns.Start`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L234)

Leaves the details in one column where KSP's stages lack a field used here; else reads the player's setting.

### event `ReDefinition.Hud.StageInfoColumns.Arranged`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L247)

Arranged, for the delta-v tools' window to follow in the same frame.

### method `ReDefinition.Hud.StageInfoColumns.LateUpdate`

[line 252](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L252)

After every Update, KSP's slide and its lines' updates included, and
before the canvases are laid out, so that everything set here is laid out
in the same frame.

### method `ReDefinition.Hud.StageInfoColumns.Arrange`

[line 259](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L259)

Every stage's details and icons for the frame, the stack's width and its hover area; a failure leaves them as they are.

### method `ReDefinition.Hud.StageInfoColumns.Arrange(StageGroup,float)`

[line 284](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L284)

One stage: its icons blended with its slide, and its details in one column or two, the panel KSP slides taking the
new width.

### method `ReDefinition.Hud.StageInfoColumns.Grid(GameObject,List<StageGroupInfoItem>,float,int,LayoutElement)`

[line 316](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L316)

The panel's lines in a grid of two columns filled top to bottom, the cells as wide as the panel is now; its own
layout kept to be put back.

### method `ReDefinition.Hud.StageInfoColumns.List(GameObject,List<StageGroupInfoItem>,float)`

[line 357](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L357)

The panel's own layout back, its lines sized for one column.

### field `ReDefinition.Hud.StageInfoColumns.nextPrune`

[line 369](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L369)

The layouts kept for stages KSP has since destroyed, let go of once a second.

### field `ReDefinition.Hud.StageInfoColumns.dead`

[line 370](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L370)

(with the comment of the run above)

### method `ReDefinition.Hud.StageInfoColumns.Prune`

[line 373](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L373)

Once a second, the layouts kept for destroyed stages are let go of.

### method `ReDefinition.Hud.StageInfoColumns.RemoveDead(Dictionary<GameObject,T>)`

[line 382](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L382)

Removes the entries whose object is destroyed.

### method `ReDefinition.Hud.StageInfoColumns.LineHeight(List<StageGroupInfoItem>)`

[line 392](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L392)

As tall as KSP's layout made a line.

### method `ReDefinition.Hud.StageInfoColumns.Size(List<StageGroupInfoItem>,float)`

[line 408](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L408)

Each line's name and value in the width of its column, in the shares KSP
gives them (GameSettings.STAGE\_GROUP\_INFO\_NAME\_PERCENTAGE).

### method `ReDefinition.Hud.StageInfoColumns.IconsWidth(StageGroup)`

[line 422](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L422)

The width of a stage's icons column now, KSP's or two icons wide.

### method `ReDefinition.Hud.StageInfoColumns.ColumnOf(StageGroup)`

[line 429](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L429)

The stage's icons column: the layout element two levels above its icon list; null where it has none.

### method `ReDefinition.Hud.StageInfoColumns.Icons(StageGroup,float)`

[line 438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L438)

The part icons blended between KSP's one column (0) and two (1); KSP's own
vertical layout back once at one column.

### method `ReDefinition.Hud.StageInfoColumns.Widen(IconColumn,IconColumnsLayout,float,LayoutElement,LayoutElement)`

[line 486](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L486)

The list and its column from KSP's width to two icons wide, with the blend.

### method `ReDefinition.Hud.StageInfoColumns.IconSize(RectTransform)`

[line 495](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L495)

As large as KSP's layout made an icon.

### method `ReDefinition.Hud.StageInfoColumns.KeepStackWide(StageManager)`

[line 513](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L513)

The stack at least as wide as its widest stage with its details out, so that
the list's mask clips nothing of it; KSP's own width otherwise. The stage list
clips what it shows to the stack's own width (its ScrollRect's Mask), and a
stage with details in two columns outgrows that. The stack root is 250 wide in the
editor, 265 in flight (read from the prefabs). So the root is widened to a stage's
full width while details are out, and back to KSP's once they are in.

## class `ReDefinition.Hud.StageInfoColumns.LayoutSnapshot`

[line 147](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L147)

A vertical layout's settings, to be put back.

## class `ReDefinition.Hud.StageInfoColumns.Column`

[line 188](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L188)

The panel's own vertical layout, to be put back.

## class `ReDefinition.Hud.StageInfoColumns.IconColumn`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/StageInfoColumns.cs#L203)

An icon list's own vertical layout and widths, to be put back.

