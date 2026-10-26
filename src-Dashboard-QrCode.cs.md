# src/Dashboard/QrCode.cs

[Source](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs)

### class `ReDefinition.Dashboard.QrCode`

[line 13](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L13)

&lt;summary&gt;
A QR code for a short text: byte mode, error correction level M, the smallest version (1 to 10)
that holds it, mask 0. Follows the algorithm of Project Nayuki's QR code generator
(https://www.nayuki.io/page/qr-code-generator-library, MIT), cut down to what the dashboard's
address needs.
&lt;/summary&gt;

### field `ReDefinition.Dashboard.QrCode.EccPerBlock`

[line 16](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L16)

Level M, by version (index 0 unused).

### field `ReDefinition.Dashboard.QrCode.Blocks`

[line 17](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L17)

(with the comment of the run above)

### constant `ReDefinition.Dashboard.QrCode.FormatEcc`

[line 18](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L18)

level M in the format bits

### field `ReDefinition.Dashboard.QrCode.Size`

[line 22](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L22)

Modules per side (17 + 4 per version), and per module whether it is dark and whether it belongs to a
fixed pattern rather than the data.

### field `ReDefinition.Dashboard.QrCode.modules, isFunction`

[line 23](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L23)

[y, x]: dark, and part of a fixed pattern

### indexer `ReDefinition.Dashboard.QrCode.this[](int,int)`

[line 26](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L26)

Whether the module at column x, row y is dark.

### constructor `ReDefinition.Dashboard.QrCode.QrCode(string)`

[line 29](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L29)

Encodes the text (as UTF-8 bytes) into the smallest version that holds it; throws past version 10.

### method `ReDefinition.Dashboard.QrCode.RawDataModules(int)`

[line 60](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L60)

The modules of a version left for data and error correction once its fixed patterns are drawn.

### method `ReDefinition.Dashboard.QrCode.DataCodewords(int)`

[line 73](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L73)

The bytes of a version at level M that carry data, the error correction taken off.

### method `ReDefinition.Dashboard.QrCode.SetFunction(int,int,bool)`

[line 79](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L79)

Sets a module of a fixed pattern, which the data and the mask then leave alone.

### method `ReDefinition.Dashboard.QrCode.DrawFunctionPatterns(int)`

[line 87](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L87)

The fixed patterns: timing lines, the three finder squares, the alignment squares, the format area
and, from version 7, the version bits.

### method `ReDefinition.Dashboard.QrCode.DrawFinder(int,int)`

[line 126](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L126)

A finder square centred at x, y with its light border, cut at the code's edge.

### method `ReDefinition.Dashboard.QrCode.DrawAlignment(int,int)`

[line 137](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L137)

A five-by-five alignment square centred at x, y.

### method `ReDefinition.Dashboard.QrCode.DrawFormatBits(int)`

[line 146](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L146)

The format bits (level M and the mask, with their BCH error correction) in both copies, and the
dark module beside the lower one.

### method `ReDefinition.Dashboard.QrCode.AddEccAndInterleave(byte[],int)`

[line 165](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L165)

Splits the data into the version's blocks, appends each block's Reed-Solomon bytes, and interleaves
the blocks byte by byte as they are laid into the code.

### method `ReDefinition.Dashboard.QrCode.ReedSolomonDivisor(int)`

[line 193](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L193)

The Reed-Solomon generator polynomial of that degree, highest coefficient left out.

### method `ReDefinition.Dashboard.QrCode.ReedSolomonRemainder(byte[],byte[])`

[line 211](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L211)

The error correction bytes of a block: the remainder of its data divided by the generator.

### method `ReDefinition.Dashboard.QrCode.Multiply(int,int)`

[line 225](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L225)

The product of two bytes in GF(2^8) with QR's polynomial 0x11D.

### method `ReDefinition.Dashboard.QrCode.DrawCodewords(byte[])`

[line 238](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L238)

Lays the bytes' bits into the free modules in QR's zigzag: two columns at a time from the right,
up and down in turn, the vertical timing line skipped.

### method `ReDefinition.Dashboard.QrCode.ApplyMask`

[line 260](https://github.com/CaptainKeyboard/ReDefinition/blob/main/src/Dashboard/QrCode.cs#L260)

Inverts the data modules of mask 0, those where x + y is even.

