# src/Engineer/ModeButtonTiles.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/ModeButtonTiles.cs)

## class `ReDefinition.Engineer.ModeButtonTiles`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/ModeButtonTiles.cs#L16)

The planner button's tiles, made in the game from the cargo button's
tiles as they are: KSP's own, or a UI theme's such as ZTheme's, which
replaces them with flat ones. For each state the button takes, a tile is
the same sprite. The cargo glyph is painted over in the face's colours row by
row, and "Δv" is laid on in the glyph's own colour
(GameData/ReDefinition/Icons/EngineerGlyph\_Fill.png, drawn by
tools/make\_icon.py). So the button has the form, size and colours of its
neighbours. Textures are not readable from the CPU, so each is copied
through a render texture first.

### constant `ReDefinition.Engineer.ModeButtonTiles.GlyphPath`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/ModeButtonTiles.cs#L19)

Where the glyph's textures lie, without the part's name (Fill).

### constant `ReDefinition.Engineer.ModeButtonTiles.GlyphShare`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/ModeButtonTiles.cs#L23)

The glyph's height as a share of the face's, as KSP's and ZTheme's
cargo glyphs fill it.

### method `ReDefinition.Engineer.ModeButtonTiles.From(Sprite)`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/ModeButtonTiles.cs#L27)

Null where the source or the glyph cannot be read, or the source has
no face; the caller keeps its drawn tile then.

### method `ReDefinition.Engineer.ModeButtonTiles.FaceOf(Color32[],int,int,RectInt)`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/ModeButtonTiles.cs#L62)

The box of the tile's face pixels.

### method `ReDefinition.Engineer.ModeButtonTiles.LayGlyph(Color32[],int,RectInt,Texture2D,Color32)`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/ModeButtonTiles.cs#L80)

The glyph in the middle of the face, as high as KSP's own glyphs are
there, sampled from the mask wherever its strokes are.

### method `ReDefinition.Engineer.ModeButtonTiles.ReadSprite(Sprite,int,int)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/ModeButtonTiles.cs#L116)

The sprite's full rectangle: its packed part copied to where it sits
(textureRect at textureRectOffset), the rest clear.

### method `ReDefinition.Engineer.ModeButtonTiles.EraseGlyph(Color32[],int,int)`

[line 145](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/ModeButtonTiles.cs#L145)

Each row of the face, from six pixels inside its left edge to six
inside its right, blended between the colours there: the face's own
shading, without the glyph. A face pixel is opaque and teal, which
KSP's grey tabs are not. Returns the glyph's colour: the pixel that
stood out most from the face.

### method `ReDefinition.Engineer.ModeButtonTiles.Face(Color32)`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Engineer/ModeButtonTiles.cs#L182)

A pixel of the button's face: nearly opaque, and bluer or greener than red by more than 28, as the teal face is.

