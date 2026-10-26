# tests/ReDefinition.Tests/DeveloperDocumentationTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DeveloperDocumentationTests.cs)

### class `ReDefinition.Tests.DeveloperDocumentationTests`

[line 11](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DeveloperDocumentationTests.cs#L11)

The developer documentation, which lives in the code (tools/DocLock): every element documented, none dirty
-- its code changed since its documentation was written or confirmed --, every element in the lock, and no
comment naming a file, switch or member that does not exist. The tool is built and run as `check`; its
output names what to fix.

### method `ReDefinition.Tests.DeveloperDocumentationTests.EveryElementIsDocumentedAndNoneIsDirty`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DeveloperDocumentationTests.cs#L15)

The check passes; its output in the failure message where it does not.

### method `ReDefinition.Tests.DeveloperDocumentationTests.Root`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/DeveloperDocumentationTests.cs#L37)

The first folder above the working folder that holds tools/DocLock.

