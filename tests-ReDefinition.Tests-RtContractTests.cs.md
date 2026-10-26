# tests/ReDefinition.Tests/RtContractTests.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtContractTests.cs)

## class `ReDefinition.Tests.RtContractTests`

[line 19](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtContractTests.cs#L19)

The raytracing contract (src/DxgiProxy/Raytracing/Shaders/RtContract.h), which the proxy
and its shaders include: RtNative's constants and its packets' layouts as it gives
them. RT\_&lt;NAME&gt; is the constant &lt;Name&gt;; RT\_FRAME\_PACKET\_&lt;FIELD&gt; and
RT\_RECONSTRUCT\_PACKET\_&lt;FIELD&gt; a field's offset (SIZE\_FIELD for Size).

### method `ReDefinition.Tests.RtContractTests.EveryConstantIsTheContracts`

[line 24](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtContractTests.cs#L24)

Every integer constant of RtNative has its RT\_ define in the contract with the same value, so the
proxy and the shaders read flags, slots and limits as the mod sets them.

### method `ReDefinition.Tests.RtContractTests.ThePacketsAreLaidOutAsTheContractSays`

[line 42](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtContractTests.cs#L42)

The frame and reconstruct packets' field offsets and sizes, and the sizes of the mesh, material,
instance and GPU group records, are the contract's: a shifted field would feed the shaders wrong data.

### method `ReDefinition.Tests.RtContractTests.Check(Dictionary<string,long>,Type,string)`

[line 56](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtContractTests.cs#L56)

Asserts each public field of the packet has its offset in the contract under the prefix, and the
packet its size.

### method `ReDefinition.Tests.RtContractTests.Snake(string)`

[line 68](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtContractTests.cs#L68)

ClipToWorld -&gt; CLIP\_TO\_WORLD, InputGBuffer0 -&gt; INPUT\_G\_BUFFER0.

### method `ReDefinition.Tests.RtContractTests.Contract`

[line 83](https://github.com/CaptainKeyboard/ReDefinition/blob/main/tests/ReDefinition.Tests/RtContractTests.cs#L83)

The header's integer #defines.

