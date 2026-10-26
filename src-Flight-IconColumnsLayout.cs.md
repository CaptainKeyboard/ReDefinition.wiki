# src/Flight/IconColumnsLayout.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs)

### class `ReDefinition.Flight.IconColumnsLayout`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs#L21)

A stage's part icons between KSP's one column and two columns, blended by
`Blend` from 0 (one column, as KSP's vertical layout lays them) to 1 (two
columns, filled left to right): each icon moves on a straight line between its
two places, and the list's width and height follow, so that the icons close up
as the stage's details slide in (StageInfoColumns). Every icon keeps `Cell`,
its size in KSP's column.

KSP makes room for an icon moved in or out with a placeholder that grows or
shrinks in height (TweeningController.SpawnResizingLayoutElement, a
ResizingLayoutElement among the icons). A placeholder here takes the share of a
place its height is of an icon's, and the icons after it move on by as much:
along the column, and in two columns from one place to the next, so that they
glide into the gap rather than jump.

### field `ReDefinition.Flight.IconColumnsLayout.Cell`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs#L24)

An icon's size in KSP's column; the gap between rows; and the blend, 0 for one column, 1 for two.

### field `ReDefinition.Flight.IconColumnsLayout.Spacing`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs#L25)

(with the comment of the run above)

### field `ReDefinition.Flight.IconColumnsLayout.Blend`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs#L26)

(with the comment of the run above)

### field `ReDefinition.Flight.IconColumnsLayout.slots`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs#L29)

Per child, the place it starts at, counted from the first (CountSlots).

### method `ReDefinition.Flight.IconColumnsLayout.CalculateLayoutInputHorizontal`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs#L32)

As wide as one column, or two, or between them by the blend.

### method `ReDefinition.Flight.IconColumnsLayout.CountSlots`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs#L42)

Where each child starts, in places counted from the first. Unity lays out the
horizontal axis before it asks for the vertical inputs, so both passes count.

### method `ReDefinition.Flight.IconColumnsLayout.CalculateLayoutInputVertical`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs#L54)

How far the lowest child reaches.

### method `ReDefinition.Flight.IconColumnsLayout.Share(RectTransform)`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs#L71)

A part icon takes a whole place; anything else, KSP's placeholder, the share
its height is of an icon's.

### method `ReDefinition.Flight.IconColumnsLayout.Single(float)`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs#L79)

In one column: straight down. In two: from place to place, left then right,
a fraction of a place on the straight line to the next.

### method `ReDefinition.Flight.IconColumnsLayout.Pair(float)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs#L85)

In two columns, a place on the straight line from one place to the next.

### method `ReDefinition.Flight.IconColumnsLayout.Place(int)`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs#L93)

In two columns: left and right in turn, a row down after each pair.

### method `ReDefinition.Flight.IconColumnsLayout.SetLayoutHorizontal`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs#L99)

Each child's x: centred in one column, or in two, blended between.

### method `ReDefinition.Flight.IconColumnsLayout.SetLayoutVertical`

[line 109](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs#L109)

Each child's y and height, blended between one column and two.

### method `ReDefinition.Flight.IconColumnsLayout.SetBlend(float)`

[line 119](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/IconColumnsLayout.cs#L119)

A new blend: the layout worked out again.

