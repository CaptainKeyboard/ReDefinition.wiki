# tests/ReDefinition.Tests/DebugOptionsTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs)

### class `ReDefinition.Tests.DebugOptionsTests`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L10)

The diagnostics window's options as data (DebugOption, DebugOptionSet, DebugPins): what
the search and the "Changed" filter let through, what the reset puts back, which rows are
greyed out, and the pinned ids and frame times the strip keeps.

### field `ReDefinition.Tests.DebugOptionsTests.jitter`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L14)

The values the options below read and set; writes counts the jitter's setter and the action's runs.

### field `ReDefinition.Tests.DebugOptionsTests.exposure`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L15)

(with the comment of the run above)

### field `ReDefinition.Tests.DebugOptionsTests.mask`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L16)

(with the comment of the run above)

### field `ReDefinition.Tests.DebugOptionsTests.shadow`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Tests.DebugOptionsTests.upscaler`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Tests.DebugOptionsTests.hook`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Tests.DebugOptionsTests.hasMasks`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Tests.DebugOptionsTests.writes`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L21)

(with the comment of the run above)

### method `ReDefinition.Tests.DebugOptionsTests.Build`

[line 25](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L25)

A set of the options a diagnostics page has: a main switch, switches and choices with defaults and
reasons, one shown on a second page, and an action, all over the fields above.

### method `ReDefinition.Tests.DebugOptionsTests.Ids(IEnumerable<DebugOption>)`

[line 82](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L82)

The ids of the options, in their order.

### method `ReDefinition.Tests.DebugOptionsTests.ASearchFindsALabelPartInAnyCase`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L90)

A search finds a part of a label in any letter case, and nothing where no label has it.

### method `ReDefinition.Tests.DebugOptionsTests.ASearchAlsoFindsKeywordsGroupsChoicesAndPages`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L100)

A search also finds an option by its keywords, its group, its choices and its page's title.

### method `ReDefinition.Tests.DebugOptionsTests.AnEmptyOrBlankSearchLetsEverythingThrough`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L111)

An empty, blank or missing search lets every option through.

### method `ReDefinition.Tests.DebugOptionsTests.TheChangedFilterKeepsOnlyOptionsAwayFromTheirDefault`

[line 122](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L122)

The Changed filter keeps only the options away from their default, and together with a search both
have to hold.

### method `ReDefinition.Tests.DebugOptionsTests.TheMainSwitchesAndActionsAreNeverChanged`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L137)

The main switches and the actions never count as changed: they are no diagnostics to put back.

### method `ReDefinition.Tests.DebugOptionsTests.APageHoldsItsOwnOptionsAndThoseShownThereToo`

[line 148](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L148)

A page holds its own options and those shown on it too, and its count follows the search.

### method `ReDefinition.Tests.DebugOptionsTests.AnOptionShownOnTwoPagesIsInTheResultsOnce`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L161)

An option shown on a second page is found by a search once.

### method `ReDefinition.Tests.DebugOptionsTests.TheResetPutsBackOnlyWhatChangedThroughItsSetter`

[line 171](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L171)

The reset puts back only the options away from their default, each through its own setter, leaves the
main switches alone, and says how many it put back.

### method `ReDefinition.Tests.DebugOptionsTests.ARowThatDoesNotApplyIsGreyedOutWithItsReason`

[line 189](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L189)

A row that does not apply is greyed out with its reason, and usable again once it applies.

### method `ReDefinition.Tests.DebugOptionsTests.ARowAwayFromItsDefaultStaysUsableSoItCanBePutBack`

[line 205](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L205)

A row greyed out by its reason stays usable while away from its default, so it can be put back, unless
the option says it cannot be.

### method `ReDefinition.Tests.DebugOptionsTests.AnActionIsBlockedByItsReasonAlone`

[line 222](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L222)

An action is greyed out by its reason alone, having no default to be away from.

### method `ReDefinition.Tests.DebugOptionsTests.ADynamicLabelReadsNow`

[line 233](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L233)

A dynamic label reads its text at the moment it is shown, so a count-down can change it.

### method `ReDefinition.Tests.DebugOptionsTests.TwoOptionsWithTheSameIdAreRefused`

[line 247](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L247)

A second option with an id already in the set is refused.

### method `ReDefinition.Tests.DebugOptionsTests.EveryPageHasATitleAndTheTitlesDiffer`

[line 256](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L256)

Every page of the window has a title of its own.

### method `ReDefinition.Tests.DebugOptionsTests.PinsKeepTheirOrderAndLoadOnlyKnownIds`

[line 270](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L270)

Pins keep the order they were made in, load only known ids, each once, toggle on and off, and read
back as the text they are saved as.

### method `ReDefinition.Tests.DebugOptionsTests.TheFrameTimeRingKeepsTheNewestAndOrdersThemOldestFirst`

[line 294](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L294)

The ring keeps only its newest frame times, oldest first, with their maximum; an index past them throws.

### method `ReDefinition.Tests.DebugOptionsTests.ThePercentilesOfTheFrameTimes`

[line 317](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L317)

A percentile is the frame time below which that share of the frames lies; shares beyond 0 and 1 give
the longest and the shortest.

