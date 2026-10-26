# tests/ReDefinition.Tests/DebugOptionsTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs)

## class `ReDefinition.Tests.DebugOptionsTests`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L11)

The diagnostics window's options as data (DebugOption, DebugOptionSet, DebugPins): what
the search and the "Changed" filter let through, what the reset puts back, which rows are
greyed out, and the pinned ids and frame times the strip keeps.

### field `ReDefinition.Tests.DebugOptionsTests.jitter`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L15)

The values the options below read and set; writes counts the jitter's setter and the action's runs.

### field `ReDefinition.Tests.DebugOptionsTests.exposure`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L16)

(with the comment of the run above)

### field `ReDefinition.Tests.DebugOptionsTests.mask`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L17)

(with the comment of the run above)

### field `ReDefinition.Tests.DebugOptionsTests.shadow`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L18)

(with the comment of the run above)

### field `ReDefinition.Tests.DebugOptionsTests.upscaler`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L19)

(with the comment of the run above)

### field `ReDefinition.Tests.DebugOptionsTests.hook`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L20)

(with the comment of the run above)

### field `ReDefinition.Tests.DebugOptionsTests.hasMasks`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L21)

(with the comment of the run above)

### field `ReDefinition.Tests.DebugOptionsTests.writes`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L22)

(with the comment of the run above)

### method `ReDefinition.Tests.DebugOptionsTests.Build`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L26)

A set of the options a diagnostics page has: a main switch, switches and choices with defaults and
reasons, one shown on a second page, and an action, all over the fields above.

### method `ReDefinition.Tests.DebugOptionsTests.Ids(IEnumerable<DebugOption>)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L83)

The ids of the options, in their order.

### method `ReDefinition.Tests.DebugOptionsTests.ASearchFindsALabelPartInAnyCase`

[line 91](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L91)

A search finds a part of a label in any letter case, and nothing where no label has it.

### method `ReDefinition.Tests.DebugOptionsTests.ASearchAlsoFindsKeywordsGroupsChoicesAndPages`

[line 101](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L101)

A search also finds an option by its keywords, its group, its choices and its page's title.

### method `ReDefinition.Tests.DebugOptionsTests.AnEmptyOrBlankSearchLetsEverythingThrough`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L112)

An empty, blank or missing search lets every option through.

### method `ReDefinition.Tests.DebugOptionsTests.TheChangedFilterKeepsOnlyOptionsAwayFromTheirDefault`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L123)

The Changed filter keeps only the options away from their default, and together with a search both
have to hold.

### method `ReDefinition.Tests.DebugOptionsTests.TheMainSwitchesAndActionsAreNeverChanged`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L138)

The main switches and the actions never count as changed: they are no diagnostics to put back.

### method `ReDefinition.Tests.DebugOptionsTests.APageHoldsItsOwnOptionsAndThoseShownThereToo`

[line 149](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L149)

A page holds its own options and those shown on it too, and its count follows the search.

### method `ReDefinition.Tests.DebugOptionsTests.AnOptionShownOnTwoPagesIsInTheResultsOnce`

[line 162](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L162)

An option shown on a second page is found by a search once.

### method `ReDefinition.Tests.DebugOptionsTests.TheResetPutsBackOnlyWhatChangedThroughItsSetter`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L172)

The reset puts back only the options away from their default, each through its own setter, leaves the
main switches alone, and says how many it put back.

### method `ReDefinition.Tests.DebugOptionsTests.ARowThatDoesNotApplyIsGreyedOutWithItsReason`

[line 190](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L190)

A row that does not apply is greyed out with its reason, and usable again once it applies.

### method `ReDefinition.Tests.DebugOptionsTests.ARowAwayFromItsDefaultStaysUsableSoItCanBePutBack`

[line 206](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L206)

A row greyed out by its reason stays usable while away from its default, so it can be put back, unless
the option says it cannot be.

### method `ReDefinition.Tests.DebugOptionsTests.AnActionIsBlockedByItsReasonAlone`

[line 223](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L223)

An action is greyed out by its reason alone, having no default to be away from.

### method `ReDefinition.Tests.DebugOptionsTests.ADynamicLabelReadsNow`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L234)

A dynamic label reads its text at the moment it is shown, so a count-down can change it.

### method `ReDefinition.Tests.DebugOptionsTests.TwoOptionsWithTheSameIdAreRefused`

[line 248](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L248)

A second option with an id already in the set is refused.

### method `ReDefinition.Tests.DebugOptionsTests.EveryPageHasATitleAndTheTitlesDiffer`

[line 257](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L257)

Every page of the window has a title of its own.

### method `ReDefinition.Tests.DebugOptionsTests.PinsKeepTheirOrderAndLoadOnlyKnownIds`

[line 271](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L271)

Pins keep the order they were made in, load only known ids, each once, toggle on and off, and read
back as the text they are saved as.

### method `ReDefinition.Tests.DebugOptionsTests.TheFrameTimeRingKeepsTheNewestAndOrdersThemOldestFirst`

[line 295](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L295)

The ring keeps only its newest frame times, oldest first, with their maximum; an index past them throws.

### method `ReDefinition.Tests.DebugOptionsTests.ThePercentilesOfTheFrameTimes`

[line 318](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DebugOptionsTests.cs#L318)

A percentile is the frame time below which that share of the frames lies; shares beyond 0 and 1 give
the longest and the shortest.

