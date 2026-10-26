# tests/ReDefinition.Tests/SettingsEditTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs)

### class `ReDefinition.Tests.SettingsEditTests`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L10)

What the settings window edits (SettingsEdit): rows, where their values came
from, the status line, and Apply's steps.

### method `ReDefinition.Tests.SettingsEditTests.Setting(string)`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L14)

A bundled setting with the key as its title too.

### method `ReDefinition.Tests.SettingsEditTests.Row(string,string)`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L20)

A row's key with the value it was read with.

### method `ReDefinition.Tests.SettingsEditTests.Opened(KeyValuePair<string,string>[])`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L26)

A window opened with bundling on, no profile, and the rows given.

### method `ReDefinition.Tests.SettingsEditTests.Pending(SettingsEdit,string)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L34)

The value waiting for Apply in a row, or null where it has none.

### method `ReDefinition.Tests.SettingsEditTests.Profile(SettingsEdit,string,Dictionary<BundledSetting,string>,BundledSetting[])`

[line 41](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L41)

One profile's values, as ProfileApplier works them out.

### method `ReDefinition.Tests.SettingsEditTests.OpeningTakesTheValuesThatCanBeRead`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L50)

Opening takes each row whose value could be read; one nobody could read cannot be edited, and nothing
waits for Apply yet.

### method `ReDefinition.Tests.SettingsEditTests.AChangeWaitsForApplyUntilTheRowHoldsItsValueAgain`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L61)

A changed row waits for Apply only while it differs from what it was opened with.

### method `ReDefinition.Tests.SettingsEditTests.ARowIsTheProfilesWhileItHoldsTheProfilesValue`

[line 74](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L74)

A row the chosen profile filled is the profile's while it holds the profile's value, and again once
changed back to it.

### method `ReDefinition.Tests.SettingsEditTests.AHandEditEndsAHandBackForGood`

[line 95](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L95)

A row a profile hands back stops being handed back once edited by hand, even when edited back to the
same value.

### method `ReDefinition.Tests.SettingsEditTests.AProfileChosenAfterTheResetLeavesItsOtherRowsToTheReset`

[line 114](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L114)

After the reset a profile fills its own rows, and the reset's defaults stay in the others, as the
status line says.

### method `ReDefinition.Tests.SettingsEditTests.ARowAnEarlierProfileFilledGoesBackToTheResetsDefault`

[line 135](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L135)

Choosing another profile after the reset gives a row the earlier profile filled the reset's default,
not that profile's value.

### method `ReDefinition.Tests.SettingsEditTests.ASyncTakesTheModsValueOnlyForARowNotChangedHere`

[line 158](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L158)

A sync takes the mod's new value only for a row nobody changed here: the player's change and the
profile's row stay, and a value already taken is no news.

### method `ReDefinition.Tests.SettingsEditTests.AProfileChosenWithTheBundlingOffFillsOnlyTheRowsItReaches`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L182)

With the bundling off a profile fills only the rows that need none --
ReDefinition's own and those set straight into their mods -- and leaves
the switch as the player has it; switched on, the others follow.

### method `ReDefinition.Tests.SettingsEditTests.TheResetLeavesADirectRowWithoutAValueAlone`

[line 207](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L207)

A setting set straight into its mod cannot wait for the mod: where its
row has no value in this scene, the reset leaves it alone. One that goes
through the bundling is reset all the same, and waits in the store.

### method `ReDefinition.Tests.SettingsEditTests.ARowReadAgainKeepsWhatItHolds`

[line 224](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L224)

KSP's own reset changes KSP's values under the rows as Apply runs: each
row keeps what it holds and is compared with KSP's value after it.

### method `ReDefinition.Tests.SettingsEditTests.ApplyTakesEachRowAsItsValueCameIntoIt`

[line 241](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L241)

Apply's steps follow where each row's value came from: the player's change is set, a handed back row
released, a profile's value set where the mod holding it is not enough, and an unchanged row left out.

### method `ReDefinition.Tests.SettingsEditTests.AResetSetsEveryRowOfItsProfileAndHandsNothingBack`

[line 274](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L274)

The reset chooses High over the defaults: every row High fills is set,
even one that held High's value as the window opened -- KSP's own reset
runs first and puts KSP's defaults there -- and nothing is handed back.

### method `ReDefinition.Tests.SettingsEditTests.AfterTheResetTheStatusLineIsHighsOwn`

[line 308](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L308)

What the reset leaves where High hands back counts as High's: the status
line names High, not Custom.

### method `ReDefinition.Tests.SettingsEditTests.TheStatusLineSaysWhatTheRowsHold`

[line 323](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L323)

The status line names no profile with High to start with, a chosen profile, Custom with the number of
settings changed from it, a profile no longer installed, and adds "Accept sets it" while a change waits.

### method `ReDefinition.Tests.SettingsEditTests.AToolbarChoiceWaitsForApplyAsARowDoes`

[line 347](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/SettingsEditTests.cs#L347)

A toolbar button's hide choice is the window's until Apply, as a row's value is: Apply and Cancel see
it, going back to the opened choice clears it, and a mod without a button is not held.

