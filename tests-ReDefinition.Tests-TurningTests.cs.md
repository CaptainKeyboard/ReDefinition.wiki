# tests/ReDefinition.Tests/TurningTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TurningTests.cs)

## class `ReDefinition.Tests.TurningTests`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TurningTests.cs#L13)

How fast a vessel turns (Turning), against cases worked out by hand. Two
one-tonne parts a metre either side of the centre along the roll axis make
2 t m^2 about pitch and yaw. A torque of 1 kN m gives 0.5 rad/s^2. A turn of
90 degrees from rest to rest takes 2 \* sqrt((pi / 2) / 0.5) = 2 sqrt(pi) s.

### method `ReDefinition.Tests.TurningTests.Part(float,Vector3)`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TurningTests.cs#L17)

A one-tonne part, all of it dry mass, at `y` along the roll axis, with the wheel torque given.

### method `ReDefinition.Tests.TurningTests.ReactionWheelTurnsTwoPointMasses`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TurningTests.cs#L24)

The case worked out above: a wheel with 1 kN m about pitch and yaw turns the two point masses
90 degrees in 2 sqrt(pi) s.

### method `ReDefinition.Tests.TurningTests.SlowerAxisDecides`

[line 32](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TurningTests.cs#L32)

A wheel stronger about pitch than about yaw: the slower axis gives the time.

### method `ReDefinition.Tests.TurningTests.NothingToTurnWithIsInfinite`

[line 40](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TurningTests.cs#L40)

Without a wheel, RCS or gimbal the vessel cannot turn: the time is infinite.

### method `ReDefinition.Tests.TurningTests.RcsCountsTheWeakerWay`

[line 51](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TurningTests.cs#L51)

A pair of RCS nozzles at the top pushing along x makes a pitch or yaw
torque only one way each. The weaker way counts, so one nozzle alone
turns nothing, and a pushing pair both ways turns by its thrust times
its lever.

### method `ReDefinition.Tests.TurningTests.PartBoxAddsItsOwnInertia`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TurningTests.cs#L68)

A part's own box adds m (b^2 + c^2) / 12: a single one-tonne part, 2 m
long along the roll axis, has 1/3 t m^2 about pitch.

### method `ReDefinition.Tests.TurningTests.StageDecidesPartsAndMasses`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TurningTests.cs#L79)

Parts decoupled before the stage are gone; a part's mass as the stage
starts comes from what its resources hold then.

### method `ReDefinition.Tests.TurningTests.AttachedUntilItsStageFires`

[line 99](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TurningTests.cs#L99)

A part decoupled at stage s is on the vessel while the stages above s burn,
gone as s fires; never decoupled (-1), always on.

### method `ReDefinition.Tests.TurningTests.GimbalCountsUntilItsEngineIsDropped`

[line 113](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TurningTests.cs#L113)

A gimballing engine steers while its stage burns, not once the stage that
drops it fires.

### method `ReDefinition.Tests.TurningTests.RcsCountsThePartsStillOn`

[line 128](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/TurningTests.cs#L128)

A group's RCS counts the parts still on as the stage starts: a monopropellant
tank the stage drops as it fires is gone, with its propellant.

