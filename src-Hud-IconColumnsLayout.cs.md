# src/Hud/IconColumnsLayout.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs)

## class `ReDefinition.Hud.IconColumnsLayout`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs#L21)

A layout of a stage's part icons between KSP's one column and two columns, blended by
`Blend` from 0 (one column, as KSP's vertical layout lays them) to 1 (two
columns, filled left to right). Each icon moves on a straight line between its
two places. The list's width and height follow, so that the icons close up
as the stage's details slide in (StageInfoColumns). Every icon keeps `Cell`,
its size in KSP's column.

KSP makes room for an icon moved in or out with a placeholder that grows or
shrinks in height (TweeningController.SpawnResizingLayoutElement, a
ResizingLayoutElement among the icons). A placeholder here takes the share of a
place its height is of an icon's, and the icons after it move on by as much.
They move along the column, and in two columns from one place to the next, so
that they glide into the gap rather than jump.

### field `ReDefinition.Hud.IconColumnsLayout.Cell`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs#L24)

An icon's size in KSP's column; the gap between rows; and the blend, 0 for one column, 1 for two.

### field `ReDefinition.Hud.IconColumnsLayout.Spacing`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Hud.IconColumnsLayout.Blend`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Hud.IconColumnsLayout.slots`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs#L29)

Per child, the place it starts at, counted from the first (CountSlots).

### method `ReDefinition.Hud.IconColumnsLayout.CalculateLayoutInputHorizontal`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs#L32)

As wide as one column, or two, or between them by the blend.

### method `ReDefinition.Hud.IconColumnsLayout.CountSlots`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs#L42)

Where each child starts, in places counted from the first. Unity lays out the
horizontal axis before it asks for the vertical inputs, so both passes count.

### method `ReDefinition.Hud.IconColumnsLayout.CalculateLayoutInputVertical`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs#L54)

How far the lowest child reaches.

### method `ReDefinition.Hud.IconColumnsLayout.Share(RectTransform)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs#L71)

A part icon takes a whole place; anything else, KSP's placeholder, the share
its height is of an icon's.

### method `ReDefinition.Hud.IconColumnsLayout.Single(float)`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs#L79)

In one column: straight down. In two: from place to place, left then right,
a fraction of a place on the straight line to the next.

### method `ReDefinition.Hud.IconColumnsLayout.Pair(float)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs#L85)

In two columns, a place on the straight line from one place to the next.

### method `ReDefinition.Hud.IconColumnsLayout.Place(int)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs#L93)

In two columns: left and right in turn, a row down after each pair.

### method `ReDefinition.Hud.IconColumnsLayout.SetLayoutHorizontal`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs#L99)

Each child's x: centred in one column, or in two, blended between.

### method `ReDefinition.Hud.IconColumnsLayout.SetLayoutVertical`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs#L109)

Each child's y and height, blended between one column and two.

### method `ReDefinition.Hud.IconColumnsLayout.SetBlend(float)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/IconColumnsLayout.cs#L119)

A new blend: the layout worked out again.

