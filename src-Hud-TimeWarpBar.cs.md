# src/Hud/TimeWarpBar.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs)

## class `ReDefinition.Hud.TimeWarpBarFlight`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L15)

Better Time Warp's button in the flight's time panel.

## class `ReDefinition.Hud.TimeWarpBarSpaceCentre`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L21)

Better Time Warp's button in the space centre's time panel.

## class `ReDefinition.Hud.TimeWarpBar`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L27)

The copy of the MET button at the end of the warp row (TimeWarpButton).

### constant `ReDefinition.Hud.TimeWarpBar.ArrowSize`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L31)

The arrow's size on the button, in KSP's UI units: about the MET
button's text height (16 points).

### constant `ReDefinition.Hud.TimeWarpBar.Rounding`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L34)

How far a button picture's corners are rounded beyond its see-through
margins, in its pixels (ZTheme's METButton.png: three).

### field `ReDefinition.Hud.TimeWarpBar.ContentField`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L35)

(with the comment of the run above)

### field `ReDefinition.Hud.TimeWarpBar.readContent`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L40)

The arrow the mod shows, read every frame through a compiled getter; by the
FieldInfo where the runtime refuses the compiled read of a private field.

### field `ReDefinition.Hud.TimeWarpBar.ReflectContent`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L41)

(with the comment of the run above)

### field `ReDefinition.Hud.TimeWarpBar.bar`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L44)

The copy of the MET button, once built.

### field `ReDefinition.Hud.TimeWarpBar.joins`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L47)

What Build adds to the sunrise extension to join it to the area, shown and
hidden with it.

### field `ReDefinition.Hud.TimeWarpBar.sunrise`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Hud.TimeWarpBar.found`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L51)

The time panel and the mod were found: the copy follows the mod's own switches
from then on (Follow), checked once a second.

### field `ReDefinition.Hud.TimeWarpBar.built`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L53)

Whether the copy is built, and whether building it failed; when Follow looks next.

### field `ReDefinition.Hud.TimeWarpBar.failed`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Hud.TimeWarpBar.followAt`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L55)

(with the comment of the run above)

### field `ReDefinition.Hud.TimeWarpBar.barRect`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L57)

The copy's transform, and KSP's slide that folds the time panel away.

### field `ReDefinition.Hud.TimeWarpBar.slide`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L58)

(with the comment of the run above)

### field `ReDefinition.Hud.TimeWarpBar.unfolded`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L60)

The button's place in the panel while the panel is unfolded.

### field `ReDefinition.Hud.TimeWarpBar.icon`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L62)

The copy's arrow, the MET button's label, the mod's component, and the mod's arrow shown now.

### field `ReDefinition.Hud.TimeWarpBar.label`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Hud.TimeWarpBar.mod`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Hud.TimeWarpBar.shown`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L65)

(with the comment of the run above)

### field `ReDefinition.Hud.TimeWarpBar.made`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L67)

The sprites made here, destroyed with the bar; the mod's icons by texture.

### field `ReDefinition.Hud.TimeWarpBar.icons`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L68)

(with the comment of the run above)

### method `ReDefinition.Hud.TimeWarpBar.Start`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L71)

Waits for the MET button's label, the sunrise extension and Better Time Warp, then follows the mod's switches.

### method `ReDefinition.Hud.TimeWarpBar.Follow`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L107)

Makes the copy where the mod draws its button (TimeWarpButton.ModDrawsButton) the
first time it does. It hides the copy, with what joins the sunrise extension to it,
where the player has switched the mod or its button off in its settings. So the
time panel shows no button that would open nothing the mod shows.

### method `ReDefinition.Hud.TimeWarpBar.TryBuild`

[line 127](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L127)

Builds the copy; where that fails, nothing of it stays and the mod's own button counts again.

### method `ReDefinition.Hud.TimeWarpBar.Find`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L149)

The first loaded component of that type in a scene; null for none.

### method `ReDefinition.Hud.TimeWarpBar.Build(UIWarpToNextMorning)`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L161)

The copy of the MET button at the end of the warp row, joined to the sunrise extension.
It keeps one place on the screen: at the end of the warp row while the panel is
unfolded, at the end of the MET row while it is folded. So the sunrise
extension, which shows only while the panel is unfolded, slides out from under it.
The extension's top right corner is squared to join it (Square).

### method `ReDefinition.Hud.TimeWarpBar.Sliced(Sprite,Vector4)`

[line 335](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L335)

A sprite with a border for slicing, in pixels as the sprite's own rect
counts them (left, bottom, right, top); null stays null.

### method `ReDefinition.Hud.TimeWarpBar.Edge(Sprite,float)`

[line 349](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L349)

How opaque a sprite's soft lower edge is. It is the opacity of the lowest row that
is neither see-through nor full, in the column at `x` (a fraction of it), under the
part that is not see-through. It is half where there is none or it cannot be
read.

### method `ReDefinition.Hud.TimeWarpBar.Colour(Sprite,Vector2,Color)`

[line 365](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L365)

The colour of a sprite at a point given in fractions of it.

### method `ReDefinition.Hud.TimeWarpBar.Square(RectTransform,Image,Color)`

[line 383](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L383)

Fills the sunrise extension's rounded top right corner square in the
bar's colour, so that it joins the bar above it. The fill is a patch in the
extension, under its button, as large as the corner's rounding, which is
how far the sprite's top row stops short of its right edge. It returns that
size in the extension's units, 0 where there is nothing to square.

### method `ReDefinition.Hud.TimeWarpBar.Opaque(Sprite)`

[line 411](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L411)

The part of a sprite that is not see-through, as fractions of it: all of
it where it cannot be read.

### method `ReDefinition.Hud.TimeWarpBar.Hold`

[line 434](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L434)

At one place on the screen: moved against the panel by as far as the
panel stands from where it stands unfolded (UIHoverSlidePanel moves the
panel's anchoredPosition between positionNormal and positionHovered).

### method `ReDefinition.Hud.TimeWarpBar.Strip(RectTransform,Rect,float,Color)`

[line 443](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L443)

A strip in the extension's bar colour from the top of its bar picture up
by `gap`, over the picture's drawn width.

### method `ReDefinition.Hud.TimeWarpBar.LateUpdate`

[line 462](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L462)

Every frame: the mod's switches followed once a second, the copy kept in its place, and its arrow the mod's.

### method `ReDefinition.Hud.TimeWarpBar.Content`

[line 486](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L486)

The mod's button content, read through the compiled getter, or by reflection where the runtime refuses it.

### method `ReDefinition.Hud.TimeWarpBar.OnDestroy`

[line 502](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L502)

KSP destroys the scene's UI before its addons, so the area is gone
already: the mod's own button counts again whatever is left of it.

### method `ReDefinition.Hud.TimeWarpBar.Press`

[line 513](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/TimeWarpBar.cs#L513)

As a click on the mod's own button: its window opens or closes.

