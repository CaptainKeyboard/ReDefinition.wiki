# tests/ReDefinition.Tests/RegistrationTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs)

### class `ReDefinition.Tests.ReadyFake`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L9)

A mod's settings that are not there until the mod loads them: what `ready`
names, and a setting beside it.

### field `ReDefinition.Tests.ReadyFake.Loaded`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L12)

What the ready member names, null until the mod has loaded, and a setting beside it.

### field `ReDefinition.Tests.ReadyFake.Depth`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L13)

(with the comment of the run above)

### class `ReDefinition.Tests.DefaultsFake`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L18)

A mod whose defaults come from its settings and a block. Its fields are only
reached through member paths.

### field `ReDefinition.Tests.DefaultsFake.Depth`

[line 21](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L21)

The settings the registrations' member paths name.

### field `ReDefinition.Tests.DefaultsFake.Width`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L22)

(with the comment of the run above)

### class `ReDefinition.Tests.IndexerFake`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L27)

A mod that keeps its settings behind an indexer, as a member path may name it
(docs/modders/registration-reference.md): MyMod.ModSettings.I[strength].

### field `ReDefinition.Tests.IndexerFake.I`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L30)

The instance a member path reaches the indexer through.

### field `ReDefinition.Tests.IndexerFake.values`

[line 33](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L33)

The settings behind the indexer.

### indexer `ReDefinition.Tests.IndexerFake.this[](string)`

[line 36](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L36)

The settings by their names, as an indexer gives and takes them.

### class `ReDefinition.Tests.RegistrationTests`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L46)

What registrations build (RegisteredMod, ModRegistry), the defaults they give
(ModDefaults) and a profile's MODULE node (ProfileApplier), with types of the
tests' own standing in for a mod.

### method `ReDefinition.Tests.RegistrationTests.Node(string,string)`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L50)

The config node of that name in the text.

### method `ReDefinition.Tests.RegistrationTests.Build(string,List<string>)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L56)

The registered mod a MOD\_SETTINGS text makes, its problems added to `problems`.

### method `ReDefinition.Tests.RegistrationTests.UntilItsReadyMemberHoldsSomethingAModIsNeitherReadNorSet`

[line 63](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L63)

Until the ready member holds something other than null or false, the mod's settings read nothing and
do not apply: a 0 before the mod has loaded is not its value.

### method `ReDefinition.Tests.RegistrationTests.AReadyMemberThatIsNotThereLeavesTheModOut`

[line 89](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L89)

A ready member the mod does not have leaves the mod out as not installed, naming it among the dropped.

### method `ReDefinition.Tests.RegistrationTests.Source(string,bool)`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L102)

A registration titled as given, from ReDefinition's own folder or from another.

### method `ReDefinition.Tests.RegistrationTests.OnlyReDefinitionsOwnFolderCountsAsOwn`

[line 111](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L111)

KSP's GameDatabase names a file's place without GameData and with slashes.

### method `ReDefinition.Tests.RegistrationTests.ARegistrationFromOutsideReDefinitionCountsOverItsOwn`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L123)

Theirs -- the mod's own folder, a pack -- over ReDefinition's, whichever KSP
read first; of two alike the later, said.

### method `ReDefinition.Tests.RegistrationTests.OnlyAnAssemblyFromGameDataTellsAModsBuildWithoutItsDetectType`

[line 150](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L150)

A mod's assembly counts only from GameData: the tests' own, named as the
detect type's namespace, lies elsewhere, as KSP's and Unity's do. With no
assembly of the mod it is simply not installed.

### method `ReDefinition.Tests.RegistrationTests.AButtonWithoutAWindowIsReported`

[line 168](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L168)

Its button would hide a window nothing here opens.

### method `ReDefinition.Tests.RegistrationTests.ModsStandByTitleWhereverTheirFilesAre`

[line 181](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L181)

The mods stand in the window by their titles in any letter case, not by their names or files.

### method `ReDefinition.Tests.RegistrationTests.AVersionIsReportedOnlyWhereAValueUsedWasReadFromIt`

[line 198](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L198)

The registration's version is reported only where a default used came from it: values from the
DEFAULTS block of the installed version, or for a setting this build lacks, are not.

### method `ReDefinition.Tests.RegistrationTests.AnIndexerCountsForNeedsAndForABuildAsItDoesForAMember`

[line 229](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L229)

A member path through an indexer counts for needs and for a BUILD's has as a plain member does.

### method `ReDefinition.Tests.RegistrationTests.AProfileTakesTheBlocksOfItsNameThatFitTheBuild`

[line 249](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L249)

A profile takes the blocks of its name for every build and for the installed one, not for another build;
a profile with no block leaves the defaults, and a block for a profile not installed is reported.

### method `ReDefinition.Tests.RegistrationTests.ABlockForTheBuildCountsOverOneForEveryBuildWhereverAPatchPutsIt`

[line 281](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L281)

A block for the installed build counts over the one for every build, in DEFAULTS and PROFILE alike,
whichever comes first in the file.

### method `ReDefinition.Tests.RegistrationTests.ABlockForABuildNoBuildNamesIsSaid`

[line 302](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L302)

A DEFAULTS or PROFILE block for a build no BUILD block names is reported, a misspelling caught; with a
behaviour that tells the build, and no BUILD, nothing is said.

### method `ReDefinition.Tests.RegistrationTests.EveryProfileTakesTheBlocksForEveryProfileWhateverTheKind`

[line 327](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L327)

ALL\_PROFILES blocks set settings of any kind for every profile, the block for the installed build over
the one for every build, and a block for another build not at all.

### method `ReDefinition.Tests.RegistrationTests.AModuleKeyGivenTwiceCountsOnceTheLastAndIsSaid`

[line 350](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L350)

A key a MODULE node gives twice is reported, and the last one counts, even where it is refused and the
setting so gets no value.

