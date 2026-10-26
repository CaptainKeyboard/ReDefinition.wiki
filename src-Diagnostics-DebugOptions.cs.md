# src/Diagnostics/DebugOptions.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs)

## enum `ReDefinition.Diagnostics.DebugCategory`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L9)

The diagnostics window's pages. Overview, Previews and Other mods are drawn by the
window itself; Overview also holds options (the upscaler and frame generation
switches).

### enum member `ReDefinition.Diagnostics.DebugCategory.Overview`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L12)

In the order the window lists them (DebugOptionSet.Title names them).

### enum member `ReDefinition.Diagnostics.DebugCategory.UpscalerInputs`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L13)

(with the comment of the run above)

### enum member `ReDefinition.Diagnostics.DebugCategory.FrameGeneration`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L14)

(with the comment of the run above)

### enum member `ReDefinition.Diagnostics.DebugCategory.GameSettings`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L15)

(with the comment of the run above)

### enum member `ReDefinition.Diagnostics.DebugCategory.Capture`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L16)

(with the comment of the run above)

### enum member `ReDefinition.Diagnostics.DebugCategory.Previews`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L17)

(with the comment of the run above)

### enum member `ReDefinition.Diagnostics.DebugCategory.OtherMods`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L18)

(with the comment of the run above)

## enum `ReDefinition.Diagnostics.DebugKind`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L22)

How an option is drawn and used.

### enum member `ReDefinition.Diagnostics.DebugKind.Switch`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L25)

On or off, as two segments.

### enum member `ReDefinition.Diagnostics.DebugKind.Choice`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L27)

One of a few named states, shown as segments.

### enum member `ReDefinition.Diagnostics.DebugKind.Action`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L29)

Does something once when pressed.

## enum `ReDefinition.Diagnostics.DebugPersistence`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L33)

Whether what an option is set to survives, and for how long.

### enum member `ReDefinition.Diagnostics.DebugPersistence.Saved`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L36)

Kept in the settings file; for this session only; taking effect after KSP starts again.

### enum member `ReDefinition.Diagnostics.DebugPersistence.SessionOnly`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L37)

(with the comment of the run above)

### enum member `ReDefinition.Diagnostics.DebugPersistence.NeedsRestart`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L38)

(with the comment of the run above)

## class `ReDefinition.Diagnostics.DebugOption`

[line 44](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L44)

One switch, choice or button of the diagnostics window, as data: the window
draws it by its kind, the table (DebugOptionSet) filters, resets and pins it.
Free of Unity, so that those decisions are tested outside the game.

### field `ReDefinition.Diagnostics.DebugOption.Id`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L47)

Fixed at creation: the id the pins and the probe name it by, its page, its label, its kind and its persistence.

### field `ReDefinition.Diagnostics.DebugOption.Category`

[line 48](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L48)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DebugOption.Label`

[line 49](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L49)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DebugOption.Kind`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L50)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DebugOption.Persistence`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L51)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DebugOption.Also`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L54)

Where else the option is shown, besides its own page.

### field `ReDefinition.Diagnostics.DebugOption.Group`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L56)

A heading within the page the option stands under.

### field `ReDefinition.Diagnostics.DebugOption.Tooltip`

[line 58](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L58)

Words in Title Case for the pointer, like KSP's own tooltips; never a sentence.

### field `ReDefinition.Diagnostics.DebugOption.Keywords`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L60)

Further words the search finds it by.

### field `ReDefinition.Diagnostics.DebugOption.Choices`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L63)

The states of a Switch (off, on) or a Choice, lowest first.

### field `ReDefinition.Diagnostics.DebugOption.ActionText`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L65)

What an Action's button says.

### field `ReDefinition.Diagnostics.DebugOption.DynamicLabel`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L67)

The label as it reads now, for one that counts down.

### field `ReDefinition.Diagnostics.DebugOption.Get`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L70)

The value as an index (a switch's 0 or 1, a choice's index), its setter, an action's work, and the default value.

### field `ReDefinition.Diagnostics.DebugOption.Set`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DebugOption.Run`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DebugOption.Default`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L73)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.DebugOption.Resettable`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L77)

Whether the option takes part in "Changed" and the reset. The upscaler and frame
generation switches are the player's settings, not debug switches.

### field `ReDefinition.Diagnostics.DebugOption.Blocked`

[line 81](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L81)

Where it does not apply: the reason, null where it does. The row is greyed out and
says it -- unless it is away from its default and may have to be put back (PutBack).

### field `ReDefinition.Diagnostics.DebugOption.PutBack`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L82)

(with the comment of the run above)

### constructor `ReDefinition.Diagnostics.DebugOption.DebugOption(string,DebugCategory,string,DebugKind,DebugPersistence)`

[line 85](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L85)

An option with its fixed parts; the rest is set by the initializer that makes it.

### property `ReDefinition.Diagnostics.DebugOption.CurrentLabel`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L95)

The label shown now: the dynamic one where there is one.

### property `ReDefinition.Diagnostics.DebugOption.Changed`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L101)

Away from its default. An Action has none.

### method `ReDefinition.Diagnostics.DebugOption.Unavailable`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L107)

Why the row is greyed out; null where it can be used.

### method `ReDefinition.Diagnostics.DebugOption.Matches(string)`

[line 116](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L116)

Whether the search finds it: a part of its words, whatever the case.

### method `ReDefinition.Diagnostics.DebugOption.Contains(string,string)`

[line 133](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L133)

Whether the text contains the part, case aside; false for no text.

## class `ReDefinition.Diagnostics.DebugOptionSet`

[line 140](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L140)

The window's options in the order they are shown, with the decisions on them.

### field `ReDefinition.Diagnostics.DebugOptionSet.options`

[line 143](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L143)

The options in the order they were added, which is the order they are shown.

### property `ReDefinition.Diagnostics.DebugOptionSet.All`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L146)

Every option, in that order.

### method `ReDefinition.Diagnostics.DebugOptionSet.Add(DebugOption)`

[line 152](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L152)

Adds an option at the end; two of the same id are a mistake and throw.

### method `ReDefinition.Diagnostics.DebugOptionSet.ById(string)`

[line 160](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L160)

The option of that id; null where there is none.

### method `ReDefinition.Diagnostics.DebugOptionSet.Title(DebugCategory)`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L168)

A page's name in the list and as the heading of found options.

### method `ReDefinition.Diagnostics.DebugOptionSet.Of(DebugCategory)`

[line 183](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L183)

The options a page shows: its own, and those shown there as well.

### method `ReDefinition.Diagnostics.DebugOptionSet.Filter(string,bool)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L193)

The options the search and the "Changed" filter let through, each once, in the order
of the table.

### method `ReDefinition.Diagnostics.DebugOptionSet.Filter(DebugCategory,string,bool)`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L202)

The same for a page: its options that pass.

### method `ReDefinition.Diagnostics.DebugOptionSet.Passes(DebugOption,string,bool)`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L211)

Whether the option matches the search, and is away from its default where only those are wanted.

### method `ReDefinition.Diagnostics.DebugOptionSet.Count(DebugCategory,string,bool)`

[line 217](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L217)

How many options of a page pass, for the category list.

### method `ReDefinition.Diagnostics.DebugOptionSet.Reset`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L224)

Every option of the window that is away from its default, put back to it. Through
the options' own setters, so that each does what a click does. Returns how many.

## class `ReDefinition.Diagnostics.DebugPins`

[line 239](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L239)

The options pinned to the strip at the window's foot: ids, in the order they were
pinned, kept as one text in the settings.

### field `ReDefinition.Diagnostics.DebugPins.ids`

[line 242](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L242)

The pinned ids, in pin order.

### property `ReDefinition.Diagnostics.DebugPins.Ids`

[line 245](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L245)

The pinned ids, in pin order, as the window reads them.

### method `ReDefinition.Diagnostics.DebugPins.Has(string)`

[line 251](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L251)

Whether the option of that id is pinned.

### method `ReDefinition.Diagnostics.DebugPins.Toggle(string)`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L257)

Pins an option that is not pinned, unpins one that is.

### property `ReDefinition.Diagnostics.DebugPins.Text`

[line 263](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L263)

The ids as the settings keep them, separated by commas.

### method `ReDefinition.Diagnostics.DebugPins.Load(string,DebugOptionSet)`

[line 269](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L269)

From the settings' text; ids no option has are dropped, doubles kept once.

### method `ReDefinition.Diagnostics.DebugPins.Options(DebugOptionSet)`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L281)

The pinned options, in pin order.

## class `ReDefinition.Diagnostics.FrameTimeRing`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L294)

The last frame times, newest last: what the window's strip draws.

### field `ReDefinition.Diagnostics.FrameTimeRing.times`

[line 297](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L297)

The ring's storage, the slot the next time goes into, and how many are kept so far.

### field `ReDefinition.Diagnostics.FrameTimeRing.next`

[line 298](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L298)

(with the comment of the run above)

### field `ReDefinition.Diagnostics.FrameTimeRing.count`

[line 299](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L299)

(with the comment of the run above)

### constructor `ReDefinition.Diagnostics.FrameTimeRing.FrameTimeRing(int)`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L302)

A ring that keeps the last `capacity` frame times.

### property `ReDefinition.Diagnostics.FrameTimeRing.Count`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L308)

How many frame times are kept, up to the capacity.

### property `ReDefinition.Diagnostics.FrameTimeRing.Capacity`

[line 314](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L314)

How many frame times the ring keeps at most.

### method `ReDefinition.Diagnostics.FrameTimeRing.Add(float)`

[line 320](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L320)

Adds a frame time in milliseconds, over the oldest once the ring is full.

### indexer `ReDefinition.Diagnostics.FrameTimeRing.this[](int)`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L328)

0 is the oldest of those kept.

### property `ReDefinition.Diagnostics.FrameTimeRing.Max`

[line 339](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L339)

The longest frame time kept; 0 while there is none.

### method `ReDefinition.Diagnostics.FrameTimeRing.Percentile(float)`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/DebugOptions.cs#L350)

The frame time that this share of the frames stays under (0.5 the median).

