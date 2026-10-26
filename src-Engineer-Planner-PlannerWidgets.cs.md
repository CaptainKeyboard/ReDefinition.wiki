# src/Engineer/Planner/PlannerWidgets.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs)

## class `ReDefinition.Engineer.PlannerIcons`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L13)

The planner's symbols (GameData/ReDefinition/Icons/Planner\_\*.png, drawn by
tools/make\_icon.py) are white on clear. They are laid over a button of KSP's skin, so
that the button's own states and a UI theme stay as they are.

### constant `ReDefinition.Engineer.PlannerIcons.Path`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L16)

Where the symbols lie, without the symbol's name.

### method `ReDefinition.Engineer.PlannerIcons.Get(string)`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L19)

The symbol of that name; null where it is not loaded.

## class `ReDefinition.Engineer.PlannerColors`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L28)

The colours the planner draws with: one per stage, in firing order, and the
red of a leg no stage pays for. Picked apart from green, which marks the
parts on the vessel, and from each other.

### field `ReDefinition.Engineer.PlannerColors.Stages`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L31)

The stages' colours, by their place in firing order, repeated past the eighth.

### field `ReDefinition.Engineer.PlannerColors.Short`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L39)

What no stage covers; the timeline and dividers; what is left over.

### field `ReDefinition.Engineer.PlannerColors.Line`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerColors.Spare`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Engineer.PlannerColors.StepBackground`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L43)

Behind a step: a little lighter than the panel, whatever theme it has.

### method `ReDefinition.Engineer.PlannerColors.Stage(int)`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L46)

The colour of the stage at that place in firing order.

### method `ReDefinition.Engineer.PlannerColors.Hex(Color)`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L52)

The colour as rich text takes it: "#5c9cff".

## class `ReDefinition.Engineer.Tint`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L61)

A background behind an element's rows, from `left` to `right`, once it is
created: an image under its children that takes no part in the layout. Of a
fixed width, since the scroll list stretches its rows under its bar.

### method `ReDefinition.Engineer.Tint.Behind(DialogGUIBase,Color,float,float,AfterCreate,bool,Sprite)`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L66)

`clickable`: the background answers the pointer, so that a click anywhere on
the element reaches its handler. `sprite`: a shape stretched over it, such
as rounded corners (Rounded). The image once created, to change its shape.

## class `ReDefinition.Engineer.TintImage`

[line 97](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L97)

The image Tint.Behind made, once the element is created.

### field `ReDefinition.Engineer.TintImage.Image`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L100)

Null until the element is created.

### method `ReDefinition.Engineer.TintImage.Shape(Sprite)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L103)

Its shape, set only when it changes.

## class `ReDefinition.Engineer.Rounded`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L113)

A white shape with slightly rounded corners, top, bottom or both, as KSP's crew
panel rounds its lists: 9-sliced, tinted by the image's colour.

### constant `ReDefinition.Engineer.Rounded.Size`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L116)

The texture's size and the corners' radius, in pixels; each of the four shapes, made once.

### constant `ReDefinition.Engineer.Rounded.Radius`

[line 117](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L117)

(with the comment of the run above)

### field `ReDefinition.Engineer.Rounded.made`

[line 118](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L118)

(with the comment of the run above)

### method `ReDefinition.Engineer.Rounded.Get(bool,bool)`

[line 121](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L121)

The shape with its top corners, its bottom corners, both or neither rounded.

### method `ReDefinition.Engineer.Rounded.Make(bool,bool)`

[line 129](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L129)

Draws the shape into a texture of its own, its edges smoothed, sliced one pixel inside the corners.

## class `ReDefinition.Engineer.AfterCreate`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L160)

What has to happen once the dialog elements are created: symbols laid on buttons, bars reached for their images.
Run once; an action that fails is logged and the others still run.

### field `ReDefinition.Engineer.AfterCreate.actions`

[line 163](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L163)

The actions, in the order they were added.

### method `ReDefinition.Engineer.AfterCreate.Add(Action)`

[line 166](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L166)

Adds an action for once the elements are created.

### method `ReDefinition.Engineer.AfterCreate.Run`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L172)

Runs every action, once.

## class `ReDefinition.Engineer.PlannerWidgets`

[line 191](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L191)

The planner's own dialog elements: buttons with symbols, rows that answer a click, scroll lists as KSP's panels
show them, symbols and blocks in a row.

### method `ReDefinition.Engineer.PlannerWidgets.IconButton(string,Callback,float,string,AfterCreate)`

[line 194](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L194)

A button of KSP's skin with a symbol on it.

### method `ReDefinition.Engineer.PlannerWidgets.IconButton(string,Callback,float,float,float,string,AfterCreate)`

[line 200](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L200)

A button of `width` by `height` with a symbol of `symbol` units on it.

### method `ReDefinition.Engineer.PlannerWidgets.Clickable(DialogGUIBase,Callback,AfterCreate)`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L212)

Makes a row answer a click anywhere on its pictures: the click passes
up from the image hit to the first handler above it (Unity's
ExecuteEvents).

### method `ReDefinition.Engineer.PlannerWidgets.Settle(DialogGUIScrollList)`

[line 232](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L232)

A scroll list as KSP's own panels show one. Its content is held at
the top edge and always as tall as its rows. KSP's DialogGUIContentSizer
(decompiled) sizes it only while it is taller than the view and then
leaves it at its last height. So a list grown short stays scrollable
into empty room below its rows (as TabScrollList). Its background, a
lighter box of KSP's scroll view prefab, is cleared, so that the panel
it stands in shows one background.

### method `ReDefinition.Engineer.PlannerWidgets.RowRoom(float)`

[line 254](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L254)

What a row may fill of a list this wide. KSP's scroll view insets its content 4 units
at each side, and its vertical bar, 16 wide, stands 3 units in from the right edge
(the prefab, read with UnityPy).

### method `ReDefinition.Engineer.PlannerWidgets.Icon(string,float,Color)`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L260)

A symbol alone, tinted, as a mark in a row.

### method `ReDefinition.Engineer.PlannerWidgets.Block(float,float,Color)`

[line 268](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L268)

A plain rectangle of one colour.

### method `ReDefinition.Engineer.PlannerWidgets.AddIcon(GameObject,string,float,Color)`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L274)

Lays the symbol over the item, centred, a little smaller than it, not taking the pointer.

## class `ReDefinition.Engineer.Sizer`

[line 297](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L297)

Elements whose width is set after they are created: the room after each
step's bar, so that the figures beside the bars stand in one column.

### field `ReDefinition.Engineer.Sizer.elements`

[line 300](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L300)

The elements it sizes, and the width set last; -1 until set.

### field `ReDefinition.Engineer.Sizer.width`

[line 301](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L301)

(with the comment of the run above)

### constructor `ReDefinition.Engineer.Sizer.Sizer(AfterCreate)`

[line 304](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L304)

The width set before the elements were created is applied once they are.

### method `ReDefinition.Engineer.Sizer.Add(T)`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L315)

Adds an element to size, and hands it back.

### method `ReDefinition.Engineer.Sizer.Set(float)`

[line 322](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L322)

Sets every element's width, where it changed by half a unit or more.

## class `ReDefinition.Engineer.SegmentBar`

[line 344](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L344)

A bar of coloured pieces side by side, each as wide as it is given: a
leg's stages, or the whole route's. A fixed number of pieces, the unused
ones hidden.

### field `ReDefinition.Engineer.SegmentBar.pieces`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L347)

Each piece's image, width and colour; their images and layout elements once created; the bar's height.

### field `ReDefinition.Engineer.SegmentBar.widths`

[line 348](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L348)

(with the comment of the run above)

### field `ReDefinition.Engineer.SegmentBar.colors`

[line 349](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L349)

(with the comment of the run above)

### field `ReDefinition.Engineer.SegmentBar.images`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L350)

(with the comment of the run above)

### field `ReDefinition.Engineer.SegmentBar.layouts`

[line 351](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L351)

(with the comment of the run above)

### field `ReDefinition.Engineer.SegmentBar.height`

[line 352](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L352)

(with the comment of the run above)

### field `ReDefinition.Engineer.SegmentBar.Layout`

[line 355](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L355)

The row of pieces, to put into the dialog.

### constructor `ReDefinition.Engineer.SegmentBar.SegmentBar(int,float,AfterCreate)`

[line 358](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L358)

`count` pieces, each `height` high.

### method `ReDefinition.Engineer.SegmentBar.Reach`

[line 377](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L377)

Once created: reaches every piece's image and layout element, and sets them.

### method `ReDefinition.Engineer.SegmentBar.Set(IList<KeyValuePair<float,Color>>)`

[line 389](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L389)

Pieces as (width, colour); the rest are hidden.

### method `ReDefinition.Engineer.SegmentBar.Apply(int)`

[line 403](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L403)

One piece's colour and width, a unit at least, on its image and layout.

## class `ReDefinition.Engineer.Choice`

[line 419](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L419)

One entry of a Dropdown.

### field `ReDefinition.Engineer.Choice.Label`

[line 422](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L422)

The entry's text, its tooltip, whether it is the current choice, and what picking it does.

### field `ReDefinition.Engineer.Choice.Tooltip`

[line 423](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L423)

(with the comment of the run above)

### field `ReDefinition.Engineer.Choice.Current`

[line 424](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L424)

(with the comment of the run above)

### field `ReDefinition.Engineer.Choice.Pick`

[line 425](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L425)

(with the comment of the run above)

### field `ReDefinition.Engineer.Choice.Indent`

[line 427](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L427)

Room left of it, for a list with levels: a moon under its planet.

### field `ReDefinition.Engineer.Choice.Hover`

[line 429](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L429)

Told when the pointer comes onto the entry and leaves it, or the list closes.

## class `ReDefinition.Engineer.Dropdown`

[line 436](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L436)

A list that folds out under a button, to pick one of a few choices; the
current one in bold. Built from KSP's dialog elements on the button's own
canvas, over everything else there, with a clear layer behind it that closes it
on a click anywhere else, so that the click does not reach the editor.

### constant `ReDefinition.Engineer.Dropdown.RowHeight`

[line 439](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L439)

An entry's height, in units.

### constant `ReDefinition.Engineer.Dropdown.Margin`

[line 441](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L441)

Kept free between the list and the screen's edges.

### field `ReDefinition.Engineer.Dropdown.Background`

[line 442](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L442)

(with the comment of the run above)

### field `ReDefinition.Engineer.Dropdown.blocker`

[line 443](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L443)

(with the comment of the run above)

### field `ReDefinition.Engineer.Dropdown.list`

[line 444](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L444)

(with the comment of the run above)

### field `ReDefinition.Engineer.Dropdown.owner`

[line 445](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L445)

(with the comment of the run above)

### field `ReDefinition.Engineer.Dropdown.hovered`

[line 447](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L447)

The entry the pointer is on, told when the list closes.

### property `ReDefinition.Engineer.Dropdown.Open`

[line 450](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L450)

Whether a list is folded out.

### method `ReDefinition.Engineer.Dropdown.Show(object,DialogGUIBase,List<Choice>,float)`

[line 457](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L457)

Folds the list out under `anchor`, in place of one open: `by` is its owner, for Close(object); `width` the
entries' width. Nothing where there are no choices.

### method `ReDefinition.Engineer.Dropdown.Hovering(DialogGUIButton,Choice)`

[line 562](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L562)

The entry's Hover, from the pointer entering and leaving its button.

### method `ReDefinition.Engineer.Dropdown.Close`

[line 583](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L583)

Closes the list, telling the entry the pointer is on that it left.

### method `ReDefinition.Engineer.Dropdown.Close(object)`

[line 599](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/Planner/PlannerWidgets.cs#L599)

Closes the list only if `by` opened it.

