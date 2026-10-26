# src/Flight/StageInfoColumns.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs)

### class `ReDefinition.Flight.StageInfoColumnsEditor`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L48)

The stage details of KSP's staging stack in two columns once more than four
are chosen in the delta-v tools, so that each stage grows wider rather than
taller (docs/player/stage-details.md). KSP puts one line per chosen value
under the stage's info panel (StageGroup.InfoPanelLayout, its lines
StageGroupInfoItem in the private list stageGroupInfos), one below the
other, the panel as wide as InfoPanelWidth (GameSettings.
STAGE\_GROUP\_INFO\_WIDTH\_EDITOR or \_FLIGHT, 100) and each line's name and
value sized from that width (StageGroupInfoItem.Setup); decompiled. Here,
with more than four lines, the panel is twice as wide (InfoPanelWidth, which
KSP's slide in and out also takes), its vertical layout gives way to a grid
of two columns filled top to bottom, and each line is sized for one column.
With four or fewer, the panel's own layout comes back. The columns follow
the panel's width as KSP slides it in and out (StageGroup.ToggleInfoPanel,
preferredWidth from 0 to InfoPanelWidth), so the lines slide in as before.
Checked before the canvases draw, after KSP's own updates of the lines.

While a stage's details are out, its part icons stand in two columns as
well (StageGroup.IconsUIList, a vertical layout, swapped for IconColumnsLayout;
its column, StageIcons, and the list as wide as two icons), moving from one
column to two as the details slide in, and back as they slide out. They stay
in two columns while an icon or a stage is dragged: KSP finds where a dragged
icon lands by the icons' heights (StageGroup.GetStageGroupIndex), which in two
columns picks the row, and its placeholder (a ResizingLayoutElement among the
icons) takes a place in the grid. A stage without icons takes the width the
others have, from the size an icon had last. KSP fits the stack's hover area to
its widest stage only once a slide ends (StageManager.UpdateHoverArea, from
StageGroup.OnInfoPanelSlideComplete); the stages hang from that area, so it is
fitted every frame here, and the stages move with the slide rather than at its
end.

The stage list clips what it shows to the stack's own width (its ScrollRect's
Mask; the stack root 250 wide in the editor, 265 in flight, read from the
prefabs), which a stage with details in two columns outgrows: the root is
widened to a stage's full width while details are out, and back to KSP's once
they are in. And the stages' delta-v, which KSP writes under each stage's
number anyway, is no value: its line (DeltaVAppValues.infoLines, "DELTAV") is
taken out as the game starts (StageDetailsSetup).

### class `ReDefinition.Flight.StageInfoColumnsFlight`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L54)

The same columns in flight.

### class `ReDefinition.Flight.StageDetailsSetup`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L60)

Once, as the game starts: the delta-v tools' hooks installed, and KSP's delta-v line taken out once it exists.

### method `ReDefinition.Flight.StageDetailsSetup.Awake`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L64)

Kept across scenes; installs the delta-v tools' Harmony hooks.

### method `ReDefinition.Flight.StageDetailsSetup.Update`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L72)

Once KSP has made its lines (DeltaVGlobals.InitInfoLines), before any scene
builds its delta-v tools.

### class `ReDefinition.Flight.StageInfoColumns`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L79)

The stage details in columns, as the comment above has them, in the editors and in flight.

### constant `ReDefinition.Flight.StageInfoColumns.MostInOneColumn`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L82)

More lines than this go into two columns; the name of KSP's delta-v line.

### constant `ReDefinition.Flight.StageInfoColumns.DeltaVLine`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L83)

(with the comment of the run above)

### constant `ReDefinition.Flight.StageInfoColumns.Buttons`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L85)

The add and delete buttons beside a stage (StageManager.plusMinusButtonWidth).

### constant `ReDefinition.Flight.StageInfoColumns.IconsColumn`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L87)

KSP's icons column (StageGroup's StageIcons, LayoutElement width 50).

### field `ReDefinition.Flight.StageInfoColumns.stack`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L89)

The stack root as last seen, and KSP's own width of it.

### field `ReDefinition.Flight.StageInfoColumns.stackWidth`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L90)

(with the comment of the run above)

### method `ReDefinition.Flight.StageInfoColumns.TakeOutDeltaV`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L93)

KSP's delta-v line taken out of the values to choose; true once done.

### constant `ReDefinition.Flight.StageInfoColumns.TwrLine`

[line 104](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L104)

The name of KSP's TWR line.

### field `ReDefinition.Flight.StageInfoColumns.twrWidened`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L106)

The line given both TWRs: TakeOutDeltaV runs every frame, the line keeps them.

### method `ReDefinition.Flight.StageInfoColumns.WidenTwr(DeltaVAppValues)`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L114)

KSP's TWR line with the TWR at the stage's end beside the one at its
start, "1.45-2.80": the stage's thrust in the situation chosen against its
start mass and its end mass (DeltaVStageInfo.GetSituationTWR, startMass,
endMass; KSP's line gives the first, DeltaVGlobals.InitInfoLines;
decompiled). The thrust is the same at both ends, so the end's is the
start's times the start mass over the end mass.

### constant `ReDefinition.Flight.StageInfoColumns.Private`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L133)

StageManager's members that are not public.

### field `ReDefinition.Flight.StageInfoColumns.HoverArea`

[line 136](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L136)

KSP's StageManager.UpdateHoverArea, called every frame; null where KSP has none.

### method `ReDefinition.Flight.StageInfoColumns.HoverAreaCall`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L139)

A delegate to StageManager.UpdateHoverArea; null where it has none or it cannot be made.

### class `ReDefinition.Flight.StageInfoColumns.LayoutSnapshot`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L153)

A vertical layout's settings, to be put back.

### field `ReDefinition.Flight.StageInfoColumns.LayoutSnapshot.Padding`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L156)

The layout's padding, spacing and alignment, and whether it controls and stretches its children's sizes.

### field `ReDefinition.Flight.StageInfoColumns.LayoutSnapshot.Spacing`

[line 157](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L157)

(with the comment of the run above)

### field `ReDefinition.Flight.StageInfoColumns.LayoutSnapshot.Alignment`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L158)

(with the comment of the run above)

### field `ReDefinition.Flight.StageInfoColumns.LayoutSnapshot.ControlWidth, ControlHeight, ExpandWidth, ExpandHeight`

[line 159](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L159)

(with the comment of the run above)

### constructor `ReDefinition.Flight.StageInfoColumns.LayoutSnapshot.LayoutSnapshot(VerticalLayoutGroup)`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L162)

Copied from the layout as it stands.

### method `ReDefinition.Flight.StageInfoColumns.LayoutSnapshot.CopyPadding`

[line 174](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L174)

A copy of the padding, for a layout that takes it.

### method `ReDefinition.Flight.StageInfoColumns.LayoutSnapshot.Restore(GameObject)`

[line 180](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L180)

A vertical layout with these settings, added to `host`.

### class `ReDefinition.Flight.StageInfoColumns.Column`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L194)

The panel's own vertical layout, to be put back.

### field `ReDefinition.Flight.StageInfoColumns.Column.LineHeight`

[line 197](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L197)

One line's height as KSP laid it out: the grid's cell height.

### constructor `ReDefinition.Flight.StageInfoColumns.Column.Column(VerticalLayoutGroup)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L200)

The panel's layout as it stands.

### field `ReDefinition.Flight.StageInfoColumns.columns`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L206)

Per info panel in two columns, its own layout.

### class `ReDefinition.Flight.StageInfoColumns.IconColumn`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L209)

An icon list's own vertical layout and widths, to be put back.

### field `ReDefinition.Flight.StageInfoColumns.IconColumn.ListWidth, ColumnWidth`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L212)

The list's and its column's preferred widths, -1 where it has no layout element.

### constructor `ReDefinition.Flight.StageInfoColumns.IconColumn.IconColumn(VerticalLayoutGroup)`

[line 215](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L215)

The icon list's layout as it stands.

### field `ReDefinition.Flight.StageInfoColumns.iconColumns`

[line 221](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L221)

Per icon list in two columns, its own layout and widths.

### field `ReDefinition.Flight.StageInfoColumns.lastCell`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L223)

The size of an icon as KSP laid it out last, for a stage without icons.

### property `ReDefinition.Flight.StageInfoColumns.TwoColumnIcons`

[line 226](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L226)

A stage's icons column in two columns, from the icon size seen last.

### field `ReDefinition.Flight.StageInfoColumns.twoColumnPadding`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L233)

The icon list's padding across, from the last list put in two columns; whether the log had the grid; whether
something failed, which leaves the details as they are.

### field `ReDefinition.Flight.StageInfoColumns.noted`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L234)

(with the comment of the run above)

### field `ReDefinition.Flight.StageInfoColumns.failed`

[line 235](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L235)

(with the comment of the run above)

### field `ReDefinition.Flight.StageInfoColumns.columnsOn`

[line 237](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L237)

The details in two columns in this scene (OwnSettings.StageDetailColumns).

### method `ReDefinition.Flight.StageInfoColumns.Start`

[line 240](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L240)

Leaves the details in one column where KSP's stages lack a field used here; else reads the player's setting.

### event `ReDefinition.Flight.StageInfoColumns.Arranged`

[line 253](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L253)

Arranged, for the delta-v tools' window to follow in the same frame.

### method `ReDefinition.Flight.StageInfoColumns.LateUpdate`

[line 258](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L258)

After every Update, KSP's slide and its lines' updates included, and
before the canvases are laid out, so that everything set here is laid out
in the same frame.

### method `ReDefinition.Flight.StageInfoColumns.Arrange`

[line 265](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L265)

Every stage's details and icons for the frame, the stack's width and its hover area; a failure leaves them as they are.

### method `ReDefinition.Flight.StageInfoColumns.Arrange(StageGroup,float)`

[line 290](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L290)

One stage: its icons blended with its slide, and its details in one column or two, the panel KSP slides taking the
new width.

### method `ReDefinition.Flight.StageInfoColumns.Grid(GameObject,List<StageGroupInfoItem>,float,int,LayoutElement)`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L322)

The panel's lines in a grid of two columns filled top to bottom, the cells as wide as the panel is now; its own
layout kept to be put back.

### method `ReDefinition.Flight.StageInfoColumns.List(GameObject,List<StageGroupInfoItem>,float)`

[line 363](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L363)

The panel's own layout back, its lines sized for one column.

### field `ReDefinition.Flight.StageInfoColumns.nextPrune`

[line 375](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L375)

The layouts kept for stages KSP has since destroyed, let go of once a second.

### field `ReDefinition.Flight.StageInfoColumns.dead`

[line 376](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L376)

(with the comment of the run above)

### method `ReDefinition.Flight.StageInfoColumns.Prune`

[line 379](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L379)

Once a second, the layouts kept for destroyed stages are let go of.

### method `ReDefinition.Flight.StageInfoColumns.RemoveDead(Dictionary<GameObject,T>)`

[line 388](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L388)

Removes the entries whose object is destroyed.

### method `ReDefinition.Flight.StageInfoColumns.LineHeight(List<StageGroupInfoItem>)`

[line 398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L398)

As tall as KSP's layout made a line.

### method `ReDefinition.Flight.StageInfoColumns.Size(List<StageGroupInfoItem>,float)`

[line 414](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L414)

Each line's name and value in the width of its column, in the shares KSP
gives them (GameSettings.STAGE\_GROUP\_INFO\_NAME\_PERCENTAGE).

### method `ReDefinition.Flight.StageInfoColumns.IconsWidth(StageGroup)`

[line 428](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L428)

The width of a stage's icons column now, KSP's or two icons wide.

### method `ReDefinition.Flight.StageInfoColumns.ColumnOf(StageGroup)`

[line 435](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L435)

The stage's icons column: the layout element two levels above its icon list; null where it has none.

### method `ReDefinition.Flight.StageInfoColumns.Icons(StageGroup,float)`

[line 444](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L444)

The part icons blended between KSP's one column (0) and two (1); KSP's own
vertical layout back once at one column.

### method `ReDefinition.Flight.StageInfoColumns.Widen(IconColumn,IconColumnsLayout,float,LayoutElement,LayoutElement)`

[line 492](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L492)

The list and its column from KSP's width to two icons wide, with the blend.

### method `ReDefinition.Flight.StageInfoColumns.IconSize(RectTransform)`

[line 501](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L501)

As large as KSP's layout made an icon.

### method `ReDefinition.Flight.StageInfoColumns.KeepStackWide(StageManager)`

[line 515](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/StageInfoColumns.cs#L515)

The stack at least as wide as its widest stage with its details out, so that
the list's mask clips nothing of it; KSP's own width otherwise.

