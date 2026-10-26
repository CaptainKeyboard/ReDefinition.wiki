# tests/ReDefinition.Tests/ProxyContractTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProxyContractTests.cs)

## class `ReDefinition.Tests.ProxyContractTests`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProxyContractTests.cs#L13)

The render events' ids (src/DxgiProxy/Managed/ProxyContract.h), which the proxy's dispatcher and the harness
include: ProxyEvents has each as the header does. PX\_EVENT\_&lt;NAME&gt; is the constant &lt;Name&gt;.

### method `ReDefinition.Tests.ProxyContractTests.EveryEventIsTheContracts`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProxyContractTests.cs#L18)

Every constant of ProxyEvents has its PX\_EVENT\_ define with the same value, and the header defines no
event the managed side does not know.

### method `ReDefinition.Tests.ProxyContractTests.NoTwoEventsShareAnId`

[line 37](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProxyContractTests.cs#L37)

The ids are all different, so that no two events reach the same handler.

### method `ReDefinition.Tests.ProxyContractTests.Contract`

[line 50](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProxyContractTests.cs#L50)

The header's integer #defines.

### method `ReDefinition.Tests.ProxyContractTests.Snake(string)`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/ProxyContractTests.cs#L68)

D3d12CreatePass -&gt; D3D12\_CREATE\_PASS, DlssSizeQuery -&gt; DLSS\_SIZE\_QUERY.

