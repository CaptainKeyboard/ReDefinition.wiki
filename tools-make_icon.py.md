# tools/make_icon.py

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py)

### module `tools/make_icon.py`

[line 1](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L1)

Draws the mod's pictures: the toolbar icon, the planner's button, the
planner's symbols, and the planet for a forum post.

    python tools/make\_icon.py

\*\*The toolbar icon\*\* is a bank of sliders, in the stock toolbar's own colours: the
button's grey is #3e3d44, the glyphs are #e5e5e8, both read from a screenshot of KSP's
launcher. It says what the button opens -- every graphics mod's settings on one panel.
KSP draws the button in a square box, so the icon fills its square. It goes to
GameData/ReDefinition/Icons/ReDefinitionIcon.png at 128x128, the size Kopernicus ships
and hands to AddModApplication.

\*\*The flight panel's tabs\*\* are glyphs in the style of KSP's maneuver panel tabs, 45x40,
light with a glow while on and black while off: GameData/ReDefinition/Icons/FlightPanel\_\*.png.

\*\*The planner's symbols\*\* are white on clear, 64x64, for KSP's buttons to show them over
their own background: GameData/ReDefinition/Icons/Planner\_\*.png.

\*\*The picture for a page\*\* is "Re:" on a planet's night side, the atmosphere lit at the
lower right. It is too fine for a toolbar button but carries a forum post or a mod site,
where it stands large. It goes to .local/icon.

Everything is drawn at 1024 and scaled down, so the edges are smooth. In the planet the
light comes from the lower right: its rim, the wash across the letters, their shadow and
the bright edge on the side facing the sun all follow that one direction.

Needs Pillow (`pip install pillow`).

### function `font`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L60)

The first of Bahnschrift, Segoe UI Bold and Arial Bold found in Windows' fonts, at that size; exits if none is.

### function `direction_ramp`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L69)

A ramp along the light's direction, bright towards the sun.

### function `disc_mask`

[line 88](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L88)

The planet's disc as a mask, white inside, at the big size.

### function `atmosphere`

[line 96](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L96)

The lit edge, grown outwards from the disc in bands from deep blue to white.

### function `body`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L112)

The night side, a shade above the background and lighter towards the terminator.

### function `stars`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L122)

A few stars on clear, kept off the planet's disc.

### function `label_mask`

[line 132](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L132)

The label "Re:" as a mask, white, centred on the disc.

### function `label_wash`

[line 139](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L139)

Dim where the night is, near white towards the sun.

### function `label_shadow`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L158)

Cast away from the light, so the letters lie on the planet.

### function `label_rim`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L167)

The edges facing the sun: the glyph minus itself, moved away from it.

### function `draw_sliders`

[line 177](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L177)

Three sliders, the middle one's knob in the accent colour.

    Each knob keeps a gap of background around it, or the knob and its track merge
    into one stroke once the icon is drawn at the size of a toolbar button.

### function `ramp_at`

[line 236](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L236)

The colour or grey at height y, interpolated linearly between the (y, value) stops, held beyond their ends.

### function `draw_glyph_mask`

[line 255](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L255)

The "Δv" glyph alone, white on clear, 128x128, placed as on the tile; border widens its strokes.

### function `draw_engineer_tile`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L271)

One state of the planner's button tile at eight times its size: grey tabs, the teal face in face\_stops, and
    "Δv" in the glyph colour with a rim.

### function `planner_canvas`

[line 321](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L321)

A clear square for a planner symbol and its drawing context.

### function `draw_surface`

[line 327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L327)

A flag on the ground.

### function `draw_orbit`

[line 336](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L336)

A body with a ring around it and a craft on the ring.

### function `draw_chute`

[line 345](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L345)

A parachute's canopy, its lines and the capsule under it.

### function `draw_aerobrake`

[line 355](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L355)

A path that dips into a body's air and leaves it again.

### function `lander`

[line 367](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L367)

Draws a lander, body and two legs, centred at cx with its top at top.

### function `rocket`

[line 376](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L376)

Draws a rocket stage, body and engine bell, centred at cx between top and bottom.

### function `draw_whole`

[line 383](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L383)

The whole vessel: the lander on top of the rest.

### function `draw_lander`

[line 391](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L391)

The lander alone, large: the part that lands.

### function `draw_rest`

[line 398](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L398)

The rest, its top open where the lander sat.

### function `draw_dot`

[line 406](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L406)

A filled circle, the planner's plain marker.

### function `draw_remove`

[line 413](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L413)

A cross, for removing an entry.

### function `draw_planet`

[line 428](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L428)

The picture for a page: stars, the lit atmosphere, the night side and the lit label "Re:" on it.

### function `panel_canvas`

[line 459](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L459)

A black mask at ten times a flight panel tab's size and its drawing context.

### function `draw_panel_ascent`

[line 465](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L465)

A rocket climbing along a curve from the ground.

### function `draw_panel_landing`

[line 474](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L474)

An arrow down onto the ground, legs spread.

### function `draw_panel_docking`

[line 483](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L483)

Two docking ports facing each other.

### function `draw_panel_air`

[line 495](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L495)

A plane from above: fuselage, wings and tail.

### function `draw_panel_edit`

[line 504](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L504)

A pencil, the Edit tab's glyph.

### function `panel_icon`

[line 522](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L522)

A tab glyph at 45x40 from its mask: light with a soft glow while on, black while off.

### function `draw_navball_docking`

[line 544](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L544)

The navball's docking marker at 512: an orange ring, four ticks and a centre dot on clear.

### function `main`

[line 556](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tools/make_icon.py#L556)

Draw every picture and save it: the toolbar icon, the glyph mask, the button tiles, the planner symbols, the
    flight panel tabs, the docking marker and the planet for a page.

