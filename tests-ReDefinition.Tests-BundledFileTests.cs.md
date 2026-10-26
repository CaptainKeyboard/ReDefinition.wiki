# tests/ReDefinition.Tests/BundledFileTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledFileTests.cs)

### class `ReDefinition.Tests.BundledFileTests`

[line 10](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledFileTests.cs#L10)

bundled.cfg (BundledFile), written and read with KSP's ConfigNode in a
folder of the test's own.

### field `ReDefinition.Tests.BundledFileTests.path`

[line 14](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledFileTests.cs#L14)

The file the test writes and reads, and the host that takes its warnings.

### field `ReDefinition.Tests.BundledFileTests.host`

[line 15](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledFileTests.cs#L15)

(with the comment of the run above)

### method `ReDefinition.Tests.BundledFileTests.Folder`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledFileTests.cs#L18)

A bundled.cfg in a fresh folder of its own and a host that collects warnings, for each test.

### method `ReDefinition.Tests.BundledFileTests.RemoveFolder`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledFileTests.cs#L26)

Deletes the test's folder with the file.

### method `ReDefinition.Tests.BundledFileTests.FileHolds(string)`

[line 34](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledFileTests.cs#L34)

Writes the text as the file, making its folder.

### method `ReDefinition.Tests.BundledFileTests.WhatIsKeptComesBackAsItWasWritten`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledFileTests.cs#L42)

Everything the file keeps -- kept values, the profile, the mods asked, the buttons kept, the backups per
save and their restore marks -- reads back as written, without warnings and not dirty.

### method `ReDefinition.Tests.BundledFileTests.WithTheBundlingOffNoValueOfOursIsReadBack`

[line 78](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledFileTests.cs#L78)

With the bundling switched off no value kept for a mod is read back, but the backups are, so the way
back stays.

### method `ReDefinition.Tests.BundledFileTests.AFileThatCannotBeReadIsSetAside`

[line 98](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/BundledFileTests.cs#L98)

A file that is no config node is moved aside as .unreadable, and the bundling starts on as by default.

