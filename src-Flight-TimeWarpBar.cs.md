# src/Flight/TimeWarpBar.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs)

### class `ReDefinition.Flight.TimeWarpBarFlight`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L14)

Better Time Warp's button in the flight's time panel.

### class `ReDefinition.Flight.TimeWarpBarSpaceCentre`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L20)

Better Time Warp's button in the space centre's time panel.

### class `ReDefinition.Flight.TimeWarpBar`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L26)

The copy of the MET button at the end of the warp row (TimeWarpButton).

### constant `ReDefinition.Flight.TimeWarpBar.ArrowSize`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L30)

The arrow's size on the button, in KSP's UI units: about the MET
button's text height (16 points).

### constant `ReDefinition.Flight.TimeWarpBar.Rounding`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L33)

How far a button picture's corners are rounded beyond its see-through
margins, in its pixels (ZTheme's METButton.png: three).

### field `ReDefinition.Flight.TimeWarpBar.ContentField`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L34)

(with the comment of the run above)

### field `ReDefinition.Flight.TimeWarpBar.readContent`

[line 39](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L39)

The arrow the mod shows, read every frame through a compiled getter; by the
FieldInfo where the runtime refuses the compiled read of a private field.

### field `ReDefinition.Flight.TimeWarpBar.ReflectContent`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L40)

(with the comment of the run above)

### field `ReDefinition.Flight.TimeWarpBar.bar`

[line 43](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L43)

The copy of the MET button, once built.

### field `ReDefinition.Flight.TimeWarpBar.joins`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L46)

What Build adds to the sunrise extension to join it to the area, shown and
hidden with it.

### field `ReDefinition.Flight.TimeWarpBar.sunrise`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L47)

(with the comment of the run above)

### field `ReDefinition.Flight.TimeWarpBar.found`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L50)

The time panel and the mod were found: the copy follows the mod's own switches
from then on (Follow), checked once a second.

### field `ReDefinition.Flight.TimeWarpBar.built`

[line 52](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L52)

Whether the copy is built, and whether building it failed; when Follow looks next.

### field `ReDefinition.Flight.TimeWarpBar.failed`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L53)

(with the comment of the run above)

### field `ReDefinition.Flight.TimeWarpBar.followAt`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Flight.TimeWarpBar.barRect`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L56)

The copy's transform, and KSP's slide that folds the time panel away.

### field `ReDefinition.Flight.TimeWarpBar.slide`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L57)

(with the comment of the run above)

### field `ReDefinition.Flight.TimeWarpBar.unfolded`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L59)

The button's place in the panel while the panel is unfolded.

### field `ReDefinition.Flight.TimeWarpBar.icon`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L61)

The copy's arrow, the MET button's label, the mod's component, and the mod's arrow shown now.

### field `ReDefinition.Flight.TimeWarpBar.label`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L62)

(with the comment of the run above)

### field `ReDefinition.Flight.TimeWarpBar.mod`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Flight.TimeWarpBar.shown`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Flight.TimeWarpBar.made`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L66)

The sprites made here, destroyed with the bar; the mod's icons by texture.

### field `ReDefinition.Flight.TimeWarpBar.icons`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L67)

(with the comment of the run above)

### method `ReDefinition.Flight.TimeWarpBar.Start`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L70)

Waits for the MET button's label, the sunrise extension and Better Time Warp, then follows the mod's switches.

### method `ReDefinition.Flight.TimeWarpBar.Follow`

[line 106](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L106)

The copy where the mod draws its button (TimeWarpButton.ModDrawsButton), made
the first time it does; hidden, with what joins the sunrise extension to it,
where the player has switched the mod or its button off in its settings, so
that the time panel shows no button that would open nothing the mod shows.

### method `ReDefinition.Flight.TimeWarpBar.TryBuild`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L126)

Builds the copy; where that fails, nothing of it stays and the mod's own button counts again.

### method `ReDefinition.Flight.TimeWarpBar.Find`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L148)

The first loaded component of that type in a scene; null for none.

### method `ReDefinition.Flight.TimeWarpBar.Build(UIWarpToNextMorning)`

[line 156](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L156)

The copy of the MET button at the end of the warp row, joined to the sunrise extension.

### method `ReDefinition.Flight.TimeWarpBar.Sliced(Sprite,Vector4)`

[line 330](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L330)

A sprite with a border for slicing, in pixels as the sprite's own rect
counts them (left, bottom, right, top); null stays null.

### method `ReDefinition.Flight.TimeWarpBar.Edge(Sprite,float)`

[line 344](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L344)

How opaque a sprite's soft lower edge is: its lowest row that is neither
see-through nor full, in the column at `x` (a fraction of it), under the
part that is not see-through; half where there is none or it cannot be
read.

### method `ReDefinition.Flight.TimeWarpBar.Colour(Sprite,Vector2,Color)`

[line 360](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L360)

The colour of a sprite at a point given in fractions of it.

### method `ReDefinition.Flight.TimeWarpBar.Square(RectTransform,Image,Color)`

[line 378](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L378)

The sunrise extension's rounded top right corner filled square in the
bar's colour, so that it joins the bar above it: a patch in the
extension, under its button, as large as the corner's rounding, which is
how far the sprite's top row stops short of its right edge. Returns that
size in the extension's units, 0 where there is nothing to square.

### method `ReDefinition.Flight.TimeWarpBar.Opaque(Sprite)`

[line 406](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L406)

The part of a sprite that is not see-through, as fractions of it: all of
it where it cannot be read.

### method `ReDefinition.Flight.TimeWarpBar.Hold`

[line 429](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L429)

At one place on the screen: moved against the panel by as far as the
panel stands from where it stands unfolded (UIHoverSlidePanel moves the
panel's anchoredPosition between positionNormal and positionHovered).

### method `ReDefinition.Flight.TimeWarpBar.Strip(RectTransform,Rect,float,Color)`

[line 438](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L438)

A strip in the extension's bar colour from the top of its bar picture up
by `gap`, over the picture's drawn width.

### method `ReDefinition.Flight.TimeWarpBar.LateUpdate`

[line 457](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L457)

Every frame: the mod's switches followed once a second, the copy kept in its place, and its arrow the mod's.

### method `ReDefinition.Flight.TimeWarpBar.Content`

[line 481](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L481)

The mod's button content, read through the compiled getter, or by reflection where the runtime refuses it.

### method `ReDefinition.Flight.TimeWarpBar.OnDestroy`

[line 497](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L497)

KSP destroys the scene's UI before its addons, so the area is gone
already: the mod's own button counts again whatever is left of it.

### method `ReDefinition.Flight.TimeWarpBar.Press`

[line 508](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Flight/TimeWarpBar.cs#L508)

As a click on the mod's own button: its window opens or closes.

