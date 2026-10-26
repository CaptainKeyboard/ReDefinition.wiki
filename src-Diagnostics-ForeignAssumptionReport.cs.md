# src/Diagnostics/ForeignAssumptionReport.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ForeignAssumptionReport.cs)

## class `ReDefinition.Diagnostics.ForeignAssumptionReport`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ForeignAssumptionReport.cs#L11)

What came of the assumptions about other mods' code (ForeignAssumptions):
once in KSP.log as the main menu first opens -- every assembly is loaded by
then --, and as lines in the diagnostics window (Other mods).

### method `ReDefinition.Diagnostics.ForeignAssumptionReport.Start`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ForeignAssumptionReport.cs#L16)

Logs the assumptions of the installed mods once: the verified ones by id on one line, every other one on a
line of its own.

### method `ReDefinition.Diagnostics.ForeignAssumptionReport.Line(ForeignAssumption)`

[line 38](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Diagnostics/ForeignAssumptionReport.cs#L38)

One assumption for a reader: its state, what it serves, and where it does
not stand verified, why and what is done instead.

