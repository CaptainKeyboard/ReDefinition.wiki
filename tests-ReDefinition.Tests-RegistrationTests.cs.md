# tests/ReDefinition.Tests/RegistrationTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs)

## class `ReDefinition.Tests.ReadyFake`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L10)

A mod's settings that are not there until the mod loads them: what `ready`
names, and a setting beside it.

### field `ReDefinition.Tests.ReadyFake.Loaded`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L13)

What the ready member names, null until the mod has loaded, and a setting beside it.

### field `ReDefinition.Tests.ReadyFake.Depth`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L14)

(with the comment of the run above)

## class `ReDefinition.Tests.DefaultsFake`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L19)

A mod whose defaults come from its settings and a block. Its fields are only
reached through member paths.

### field `ReDefinition.Tests.DefaultsFake.Depth`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L22)

The settings the registrations' member paths name.

### field `ReDefinition.Tests.DefaultsFake.Width`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L23)

(with the comment of the run above)

## class `ReDefinition.Tests.IndexerFake`

[line 28](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L28)

A mod that keeps its settings behind an indexer, as a member path may name it
(docs/modders/registration-reference.md): MyMod.ModSettings.I[strength].

### field `ReDefinition.Tests.IndexerFake.I`

[line 31](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L31)

The instance a member path reaches the indexer through.

### field `ReDefinition.Tests.IndexerFake.values`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L34)

The settings behind the indexer.

### indexer `ReDefinition.Tests.IndexerFake.this[](string)`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L37)

The settings by their names, as an indexer gives and takes them.

## class `ReDefinition.Tests.RegistrationTests`

[line 47](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L47)

What registrations build (RegisteredMod, ModRegistry), the defaults they give
(ModDefaults) and a profile's MODULE node (ProfileApplier), with types of the
tests' own standing in for a mod.

### method `ReDefinition.Tests.RegistrationTests.Node(string,string)`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L51)

The config node of that name in the text.

### method `ReDefinition.Tests.RegistrationTests.Build(string,List<string>)`

[line 57](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L57)

The registered mod a MOD\_SETTINGS text makes, its problems added to `problems`.

### method `ReDefinition.Tests.RegistrationTests.UntilItsReadyMemberHoldsSomethingAModIsNeitherReadNorSet`

[line 64](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L64)

Until the ready member holds something other than null or false, the mod's settings read nothing and
do not apply: a 0 before the mod has loaded is not its value.

### method `ReDefinition.Tests.RegistrationTests.AReadyMemberThatIsNotThereLeavesTheModOut`

[line 90](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L90)

A ready member the mod does not have leaves the mod out as not installed, naming it among the dropped.

### method `ReDefinition.Tests.RegistrationTests.Source(string,bool)`

[line 103](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L103)

A registration titled as given, from ReDefinition's own folder or from another.

### method `ReDefinition.Tests.RegistrationTests.OnlyReDefinitionsOwnFolderCountsAsOwn`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L112)

KSP's GameDatabase names a file's place without GameData and with slashes.

### method `ReDefinition.Tests.RegistrationTests.ARegistrationFromOutsideReDefinitionCountsOverItsOwn`

[line 124](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L124)

Theirs -- the mod's own folder, a pack -- over ReDefinition's, whichever KSP
read first; of two alike the later, said.

### method `ReDefinition.Tests.RegistrationTests.OnlyAnAssemblyFromGameDataTellsAModsBuildWithoutItsDetectType`

[line 151](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L151)

A mod's assembly counts only from GameData: the tests' own, named as the
detect type's namespace, lies elsewhere, as KSP's and Unity's do. With no
assembly of the mod it is simply not installed.

### method `ReDefinition.Tests.RegistrationTests.AButtonWithoutAWindowIsReported`

[line 169](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L169)

Its button would hide a window nothing here opens.

### method `ReDefinition.Tests.RegistrationTests.ModsStandByTitleWhereverTheirFilesAre`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L182)

The mods stand in the window by their titles in any letter case, not by their names or files.

### method `ReDefinition.Tests.RegistrationTests.AVersionIsReportedOnlyWhereAValueUsedWasReadFromIt`

[line 199](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L199)

The registration's version is reported only where a default used came from it: values from the
DEFAULTS block of the installed version, or for a setting this build lacks, are not.

### method `ReDefinition.Tests.RegistrationTests.AnIndexerCountsForNeedsAndForABuildAsItDoesForAMember`

[line 230](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L230)

A member path through an indexer counts for needs and for a BUILD's has as a plain member does.

### method `ReDefinition.Tests.RegistrationTests.AProfileTakesTheBlocksOfItsNameThatFitTheBuild`

[line 250](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L250)

A profile takes the blocks of its name for every build and for the installed one, not for another build;
a profile with no block leaves the defaults, and a block for a profile not installed is reported.

### method `ReDefinition.Tests.RegistrationTests.ABlockForTheBuildCountsOverOneForEveryBuildWhereverAPatchPutsIt`

[line 282](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L282)

A block for the installed build counts over the one for every build, in DEFAULTS and PROFILE alike,
whichever comes first in the file.

### method `ReDefinition.Tests.RegistrationTests.ABlockForABuildNoBuildNamesIsSaid`

[line 303](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L303)

A DEFAULTS or PROFILE block for a build no BUILD block names is reported, a misspelling caught; with a
behaviour that tells the build, and no BUILD, nothing is said.

### method `ReDefinition.Tests.RegistrationTests.EveryProfileTakesTheBlocksForEveryProfileWhateverTheKind`

[line 328](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L328)

ALL\_PROFILES blocks set settings of any kind for every profile, the block for the installed build over
the one for every build, and a block for another build not at all.

### method `ReDefinition.Tests.RegistrationTests.AModuleKeyGivenTwiceCountsOnceTheLastAndIsSaid`

[line 351](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RegistrationTests.cs#L351)

A key a MODULE node gives twice is reported, and the last one counts, even where it is refused and the
setting so gets no value.

