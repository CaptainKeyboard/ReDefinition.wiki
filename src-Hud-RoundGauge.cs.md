# src/Hud/RoundGauge.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs)

## enum `ReDefinition.Hud.GaugeMode`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L18)

What the round gauge shows (docs/player/navball.md). Auto takes the one for
the situation the flight panel works out (FlightProfiles.Held).

### enum member `ReDefinition.Hud.GaugeMode.Auto`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L22)

Auto: the situation's figure; the stage's burn time; the manoeuvre's burn; the time to impact; the closing speed
to the target; the angle of attack.

### enum member `ReDefinition.Hud.GaugeMode.Stage`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L23)

(with the comment of the run above)

### enum member `ReDefinition.Hud.GaugeMode.Burn`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L24)

(with the comment of the run above)

### enum member `ReDefinition.Hud.GaugeMode.Impact`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L25)

(with the comment of the run above)

### enum member `ReDefinition.Hud.GaugeMode.Closing`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L26)

(with the comment of the run above)

### enum member `ReDefinition.Hud.GaugeMode.Attack`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L27)

(with the comment of the run above)

## class `ReDefinition.Hud.RoundGauge`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L47)

KSP's vertical speed gauge made a digital gauge: the vertical speed stands
at the navball (NavballSpeeds). The gauge is GaugeVerticalSpeed under the top
frame's altimeter, 83 by 85. Its picture has the dial's face, scale and
bezel, a needle, a knob, the label "VERT SPD" and the sink rate light
(sharedassets7). The gauge keeps its bezel and its light. On the face are a lit arc of three quarters of a circle, open at the bottom,
filled from its left end as far as the value goes, with a dot at its tip,
over a dim track. On the face are also the mode's name, the value, and "AUTO"
while the gauge follows the situation. GaugeReading describes the arc's scale
and its limits.

A click on the gauge goes to the next mode, a right-click to the one
before. The face lights up under the mouse. The mode is kept
(PluginData/gauge.cfg). The gauge is a Button (see Start).

The figures are worked out from plain numbers in GaugeReadings, which is
tested. Here they are read from the game. The gauge watches itself in
flight (Watch).

### constant `ReDefinition.Hud.RoundGauge.Interval`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L51)

How often, in seconds, the figure is read again; the arc moves every frame.

### constant `ReDefinition.Hud.RoundGauge.Face`

[line 55](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L55)

How far out the face reaches, as a share of the bezel's outer radius:
ZTheme's bezel starts just beyond, KSP's a little further out (read
from both pictures).

### constant `ReDefinition.Hud.RoundGauge.Sweep`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L57)

The arc: three quarters of a circle, 3 wide, 1.5 inside the face's edge.

### constant `ReDefinition.Hud.RoundGauge.ArcWidth`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L58)

(with the comment of the run above)

### constant `ReDefinition.Hud.RoundGauge.ArcInset`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L59)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.Fine`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L62)

The arc's colours: fine, close to a limit (amber), past it (red).

### field `ReDefinition.Hud.RoundGauge.Close`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L63)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.Past`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L64)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.Track`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L67)

The track at its brightest, pressed; the Button's tint shows a third of
it at rest and two thirds under the mouse.

### field `ReDefinition.Hud.RoundGauge.CautionBand`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.WarningBand`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.title`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L74)

On the face are the mode's name, the value and AUTO. Next are the track, the caution and warning bands and the arc,
the limit's tick and the arc's tip, and the arc's radius and the dial's middle on the gauge. Then come the
label's dim colour, when the figure is read next, and the arc's fill as shown and as wanted, and its colour.

### field `ReDefinition.Hud.RoundGauge.value`

[line 75](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L75)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.auto`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L76)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.track`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L77)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.caution`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.warning`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L79)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.arc`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L80)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.mark`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L81)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.markImage`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L82)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.tip`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L83)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.tipImage`

[line 84](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L84)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.radius`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L85)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.middle`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L86)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.dim`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L87)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.next`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L88)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.shownFill, wantedFill`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L89)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.wantedColour`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L90)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.mode`

[line 93](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L93)

What the gauge shows, kept across flights in gauge.cfg.

### method `ReDefinition.Hud.RoundGauge.Start`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L99)

Waits for KSP's vertical speed gauge, paints its face over and builds the digital gauge on it. KSP's gauge stays
as it is where its label or picture is not found, or the navball does not show the vertical speed.
The picture is read as it stands, the theme's where one replaces it, and its face painted over in the
face's own colour up to the bezel. Needle, knob and label are switched off.

### field `ReDefinition.Hud.RoundGauge.blankFrom`

[line 209](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L209)

The painted picture, kept for the next flight scene: the gauge's own
picture is the same there.

### field `ReDefinition.Hud.RoundGauge.blankSprite`

[line 210](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L210)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.blankCentre`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L211)

(with the comment of the run above)

### field `ReDefinition.Hud.RoundGauge.blankReach`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L212)

(with the comment of the run above)

### method `ReDefinition.Hud.RoundGauge.BlankKnown(Sprite)`

[line 216](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L216)

Whether the painted picture is at hand for this sprite: the gauge's own
picture it was painted from, or the painted one already on the gauge.

### method `ReDefinition.Hud.RoundGauge.Blank(Image,Color32[],int,int,Vector2,float)`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L225)

Paints the face of the gauge's picture over. It gives where the dial's middle
lies off the picture's, as a share of its size, and how far the face
reaches, as a share of its width. It returns false where the picture cannot be
read. The dial is the picture's opaque part: its middle is that part's.

### method `ReDefinition.Hud.RoundGauge.Ring(Transform,string,Vector2)`

[line 282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L282)

A ring on the face, filled clockwise from its lower left (Image's radial
fill starts at the bottom; the ring is turned by an eighth).

### method `ReDefinition.Hud.RoundGauge.Band(Image,double[])`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L302)

A band of the scale on the track, from one share of it to another; none
for null.

### method `ReDefinition.Hud.RoundGauge.Tick(Transform)`

[line 315](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L315)

A limit's tick across the arc.

### method `ReDefinition.Hud.RoundGauge.On(float,float)`

[line 329](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L329)

Where a share of the scale lies on the arc's middle line, and at which
angle, clockwise from the top.

### method `ReDefinition.Hud.RoundGauge.Dot(Transform)`

[line 337](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L337)

The dot at the arc's tip.

### field `ReDefinition.Hud.RoundGauge.annuli`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L350)

The rings made, by their inner edge.

### method `ReDefinition.Hud.RoundGauge.Annulus(float)`

[line 354](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L354)

A white ring, its inner edge at `inner` of its radius (0 for a disc),
its edges smoothed over a texel; made once per `inner`.

### method `ReDefinition.Hud.RoundGauge.MakeAnnulus(float)`

[line 364](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L364)

Draws the ring into a texture of 128 texels square.

### method `ReDefinition.Hud.RoundGauge.Copy(TextMeshProUGUI,string,Vector2,float,float,Color)`

[line 385](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L385)

A copy of the gauge's label, `width` wide, centred on `at` from the
gauge's middle.

### method `ReDefinition.Hud.RoundGauge.Step(int)`

[line 409](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L409)

To the mode `by` steps on, round the list, kept at once.

### method `ReDefinition.Hud.RoundGauge.Update`

[line 420](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L420)

Every frame the arc moves towards the value; every Interval the figure is read again for the mode shown, with its
bands, tick, colour and texts.

### field `ReDefinition.Hud.RoundGauge.tooltip`

[line 469](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L469)

The tooltip over the gauge, naming what it shows.

### method `ReDefinition.Hud.RoundGauge.Name(GaugeMode)`

[line 472](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L472)

The figure's name for the tooltip.

### method `ReDefinition.Hud.RoundGauge.Title(GaugeMode)`

[line 486](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L486)

The mode's name on the face, in capitals.

### property `ReDefinition.Hud.RoundGauge.Path`

[line 502](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L502)

Where the mode is kept.

### method `ReDefinition.Hud.RoundGauge.Load`

[line 508](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L508)

The mode kept; Auto where none is, or it cannot be read.

### method `ReDefinition.Hud.RoundGauge.Save`

[line 523](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L523)

Keeps the mode in the file.

## class `ReDefinition.Hud.GaugeRightClick`

[line 535](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L535)

The right mouse button on the round gauge's Button, which itself answers
the left one only.

### field `ReDefinition.Hud.GaugeRightClick.Pressed`

[line 538](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L538)

Told on a right-click.

### method `ReDefinition.Hud.GaugeRightClick.OnPointerClick(PointerEventData)`

[line 541](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Hud/RoundGauge.cs#L541)

A right-click on the gauge tells Pressed.

