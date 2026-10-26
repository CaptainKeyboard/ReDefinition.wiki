# tests/ReDefinition.Tests/ForeignAssumptionTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs)

### class `ReDefinition.Tests.ForeignMod.Renderer`

[line 9](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L9)

Stands for another mod's code: what an assumption names and reads.

### field `ReDefinition.Tests.ForeignMod.Renderer.FadeName`

[line 12](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L12)

A literal set in the static initializer, and fields an assumption names with their types.

### field `ReDefinition.Tests.ForeignMod.Renderer.renderWidth`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L13)

(with the comment of the run above)

### field `ReDefinition.Tests.ForeignMod.Renderer.scale`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L14)

(with the comment of the run above)

### method `ReDefinition.Tests.ForeignMod.Renderer.OnPreCull`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L17)

A method an assumption names, whose body is fingerprinted.

### method `ReDefinition.Tests.ForeignMod.Renderer.OnPostRender`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L23)

A second method of another body, to tell fingerprints apart.

### method `ReDefinition.Tests.ForeignMod.Renderer.Resize(bool)`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L29)

A call whose signature an assumption names.

### method `ReDefinition.Tests.ForeignMod.Renderer.Name`

[line 35](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L35)

A method body that uses the second literal, which the assembly holds but the static initializer does not.

### class `ReDefinition.Tests.ForeignAssumptionTests`

[line 46](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L46)

What ForeignAssumption makes of another mod's code (ForeignAssumptions'
catalogue): the states, and what holds under each policy.

### constant `ReDefinition.Tests.ForeignAssumptionTests.Type`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L50)

The stand-in mod's type, and the members of every visibility its methods and fields are looked up with.

### constant `ReDefinition.Tests.ForeignAssumptionTests.Any`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L51)

(with the comment of the run above)

### method `ReDefinition.Tests.ForeignAssumptionTests.Fingerprint(string[])`

[line 54](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L54)

The fingerprint of Renderer's named methods, together in their order.

### method `ReDefinition.Tests.ForeignAssumptionTests.AModThatIsNotLoadedIsAbsentAndHoldsNothing`

[line 62](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L62)

An assumption about a type that is not loaded is absent and does not hold.

### method `ReDefinition.Tests.ForeignAssumptionTests.TheCodeItWasCheckedAgainstIsVerified`

[line 72](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L72)

Everything an assumption names present, and the methods' fingerprint the one tested: verified, holding,
with no problem.

### method `ReDefinition.Tests.ForeignAssumptionTests.OtherCodeIsChangedAndThePolicyDecides`

[line 86](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L86)

Code whose fingerprint differs from the tested one is changed: under Keep the assumption still holds,
the new fingerprint named in the problem; under Fallback it does not.

### method `ReDefinition.Tests.ForeignAssumptionTests.AnotherVersionIsChanged`

[line 102](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L102)

A mod of a version other than those it was tested with counts as changed, the version named.

### method `ReDefinition.Tests.ForeignAssumptionTests.SomethingNamedThatIsMissingIsBroken`

[line 112](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L112)

A missing method, a call with another signature, a missing field, a field of another type, a missing
literal or type each break the assumption, which then holds under no policy, Keep included.

### method `ReDefinition.Tests.ForeignAssumptionTests.ALiteralInTheStaticInitializerCounts`

[line 141](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L141)

A string literal counts as loaded by the type where it stands in the static initializer, and by the
assembly where a method body holds it; text put together at run time is not found.

### method `ReDefinition.Tests.ForeignAssumptionTests.AFingerprintIsStableAndTellsMethodsApart`

[line 153](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L153)

A fingerprint is 12 characters, the same for the same method each time, different for another method,
and for the same methods in another order.

### method `ReDefinition.Tests.ForeignAssumptionTests.AFingerprintFollowsTheBody`

[line 167](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L167)

A body changed under the same type, name and signature: the case a new
build of a mod brings. Two methods apart, as above, differ by name alone;
here only the instructions do -- built as two builds of one mod would be.

### method `ReDefinition.Tests.ForeignAssumptionTests.Fingerprint(MethodBase)`

[line 178](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L178)

The fingerprint of a single method.

### method `ReDefinition.Tests.ForeignAssumptionTests.Build(int,OpCode)`

[line 185](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L185)

ForeignMod.Renderer.Scale(int width) { return width &lt;op&gt; factor; }, in an
assembly of its own.

### method `ReDefinition.Tests.ForeignAssumptionTests.TheCatalogueIsComplete`

[line 203](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ForeignAssumptionTests.cs#L203)

Every assumption in the catalogue names a mod and says what happens where it
does not hold, and no two share an id.

