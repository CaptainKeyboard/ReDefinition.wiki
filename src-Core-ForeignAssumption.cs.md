# src/Core/ForeignAssumption.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs)

### enum `ReDefinition.Core.ForeignState`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L9)

What became of an assumption about another mod's code, checked against the
build installed.

### enum member `ReDefinition.Core.ForeignState.Absent`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L12)

The mod is not installed: nothing to hold.

### enum member `ReDefinition.Core.ForeignState.Verified`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L15)

Everything it names is there, and the methods it rests on are the code
it was checked against.

### enum member `ReDefinition.Core.ForeignState.Changed`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L18)

Everything it names is there, but the code is not the one it was checked
against: it may hold or not.

### enum member `ReDefinition.Core.ForeignState.Broken`

[line 20](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L20)

Something it names is missing: it cannot hold.

### enum `ReDefinition.Core.WhenChanged`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L24)

What ReDefinition does where an assumption's code has changed.

### enum member `ReDefinition.Core.WhenChanged.Keep`

[line 27](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L27)

Goes on: what is named is checked, and a mistake would cost little.

### enum member `ReDefinition.Core.WhenChanged.Fallback`

[line 30](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L30)

Takes the way that does not rest on it: what rests on it could go
wrong unseen.

### class `ReDefinition.Core.ForeignAssumption`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L50)

One thing ReDefinition takes for granted about another mod's code -- what it
names and what it reads out of it -- and how far that is checked:

- Types, methods and fields by name, with the parameter types the code that
calls them passes: missing, the assumption is Broken.
- String literals the mod's code must still load -- shader property and
global names it sets, which ReDefinition reads or sets as well: missing, it
is Broken, for a renamed one would read or set nothing, unseen.
- The methods whose behaviour it rests on beyond their names, from their
source or decompiled: fingerprinted (ForeignCode), and compared with the
fingerprints it was checked against. Another one is Changed, and
WhenChanged decides. Where only a version can tell -- what a mod's shaders
do --, the versions it was checked against.

Evaluated once, on first use, from the loaded assemblies -- KSP loads every
plugin before the first addon starts. Free of Unity: the catalogue
(ForeignAssumptions) is checked outside the game too.

### field `ReDefinition.Core.ForeignAssumption.Id`

[line 53](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L53)

The assumption's name in the report and the log, and the mod it is about, as the report names it.

### field `ReDefinition.Core.ForeignAssumption.Mod`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L54)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumption.Uses`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L56)

What ReDefinition does with it, in the words of the report.

### property `ReDefinition.Core.ForeignAssumption.Policy`

[line 59](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L59)

Whether ReDefinition keeps to it or falls back where its code has changed; Keep unless OnChange says otherwise.

### property `ReDefinition.Core.ForeignAssumption.Fallback`

[line 61](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L61)

What happens where it does not hold.

### field `ReDefinition.Core.ForeignAssumption.types`

[line 65](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L65)

What the builder calls collected: the types, the methods (looked up at evaluation, with their names for the
report and whether each is fingerprinted), the fields, the literals, and the fingerprints and versions checked.

### field `ReDefinition.Core.ForeignAssumption.methods`

[line 66](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L66)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumption.methodNames`

[line 67](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L67)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumption.fingerprinted`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L68)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumption.fields`

[line 69](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L69)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumption.literals`

[line 70](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L70)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumption.testedFingerprints`

[line 71](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L71)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumption.testedVersions`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L72)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumption.evaluated`

[line 76](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L76)

The outcome, worked out once by Evaluate: the state, why it does not hold, the installed code's fingerprint and
the version of the mod's assembly.

### field `ReDefinition.Core.ForeignAssumption.state`

[line 77](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L77)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumption.problem`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L78)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumption.fingerprint`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L79)

(with the comment of the run above)

### field `ReDefinition.Core.ForeignAssumption.version`

[line 80](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L80)

(with the comment of the run above)

### constructor `ReDefinition.Core.ForeignAssumption.ForeignAssumption(string,string,string)`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L83)

An assumption with nothing named yet, kept where its code changes; the builder methods below add to it.

### method `ReDefinition.Core.ForeignAssumption.Type(string)`

[line 92](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L92)

The mod counts as installed where the first type named is loaded.

### method `ReDefinition.Core.ForeignAssumption.Method(string,string,string[])`

[line 100](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L100)

A method by name: with parameterTypes (full names) the overload taking
exactly those, without them the only one of that name. Fingerprinted.

### method `ReDefinition.Core.ForeignAssumption.Calls(string,string,string[])`

[line 107](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L107)

A method that must be there, without its code mattering: a hook's target
whose body the hook does not depend on.

### method `ReDefinition.Core.ForeignAssumption.AddMethod(string,string,string[],bool)`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L113)

Adds a method to look up at evaluation, with its name for the report, and whether its code is fingerprinted.

### method `ReDefinition.Core.ForeignAssumption.Field(string,string,string)`

[line 123](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L123)

A field, and the type it must have (full name), or null for any.

### method `ReDefinition.Core.ForeignAssumption.Literal(string,string[])`

[line 131](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L131)

A string some method of the type loads -- or, with type null, some method
of the first type's assembly.

### method `ReDefinition.Core.ForeignAssumption.Tested(string[])`

[line 138](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L138)

The fingerprints of the code the assumption was checked against; another one makes it Changed.

### method `ReDefinition.Core.ForeignAssumption.TestedVersions(string[])`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L146)

Where nothing can be fingerprinted -- a mod's shaders --, the versions
of its assembly that were checked.

### method `ReDefinition.Core.ForeignAssumption.OnChange(WhenChanged,string)`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L153)

What to do where the code has changed, and the words for the report on what happens then.

### property `ReDefinition.Core.ForeignAssumption.State`

[line 161](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L161)

Absent, Verified, Changed or Broken, evaluated on first use.

### property `ReDefinition.Core.ForeignAssumption.Holds`

[line 172](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L172)

Whether what rests on it may go on: verified, or changed where the
policy keeps it.

### property `ReDefinition.Core.ForeignAssumption.Problem`

[line 182](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L182)

Why it is Broken or Changed; null otherwise.

### property `ReDefinition.Core.ForeignAssumption.Fingerprint`

[line 192](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L192)

The installed code's fingerprint, where methods are fingerprinted.

### property `ReDefinition.Core.ForeignAssumption.Version`

[line 202](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L202)

The version of the mod's assembly installed; null where the mod is absent.

### method `ReDefinition.Core.ForeignAssumption.Evaluate`

[line 212](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L212)

Works the outcome out once; an exception from reflection makes the assumption Broken.

### method `ReDefinition.Core.ForeignAssumption.Check`

[line 234](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L234)

Absent without the first type; Broken where anything named is missing; Changed where the fingerprint or the
version is not one checked; Verified otherwise.

### method `ReDefinition.Core.ForeignAssumption.FindMethod(string,string,string[])`

[line 307](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Core/ForeignAssumption.cs#L307)

The method or constructor declared on the type by that name: the overload with exactly those parameter types,
or without them the only one of that name; null where there is none or more than one.

