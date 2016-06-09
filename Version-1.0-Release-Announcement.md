By the end of June 2016 a new version of bwipjs will be released.  This will be the first version to use an optimizing cross-compiler (included in the release) that statically analyzes the postscript code and converts it to equivalent javascript.  The emitted code is very human readable and more javascript-like than postscript.  There are still lots a places where postscript semantics must be followed and the postscript operand stack is still very visible, but overall, the code is much simpler to understand and easier to debug.

But most important of all, it is fast - in some cases, over an order of magnitude faster.  See the tables below for performance comparisons between version 0.16 and 1.0.

And not to be lost by the speed gains is the new code size.  The old cross-compiled code was bloated. So large that it had to be asynchronously loaded to keep performance from suffering.  The new code is compact.  The entire BWIPP code, along with all the supporting postscript logic, is a single file, 1/8 the size of the old code.  There is no more need to asynchronously load the scripts; it can be downloaded (or `require()'d`) in one shot.

The following tables shows performance comparisons between version 0.16 and version 1.0 encoders.  The data was compiled using the `benchmark/benchmark.js` file included in the new release.  The times include the BWIPP renderers but do not include the time required to convert to a PNG image.

Overall run times for the benchmark were as follows:

- version 0.16:  712.9 seconds
- version 1.0:  76.7 seconds

The first table is sorted slowest to fastest for each version.  The `msecs` columns show the average time required to generate one bar code.  These times may not correspond to what you experience as the benchmark is designed to push the encoders and generates bar codes that contain more data than typical.

| version 0.16 | msecs |  | version 1.0 | msecs |
| :---  | ---: | --- | :---  | ---: |
| qrcode | 996 |    | qrcode | 51 |
| hanxin | 536 |    | code39 | 41 |
| azteccode | 356 | | sscc18 | 38 |
| databarexpandedstackedcomposite | 298 |   | hanxin | 36 |
| datamatrix | 286 |    | ean13composite | 34 |
| databarexpandedstacked | 197 |    | databarexpandedstackedcomposite | 33 |
| databarstackedomnicomposite | 181 |   | gs1-128composite | 32 |
| pdf417 | 164 |    | databarexpandedcomposite | 29 |
| ean13composite | 133 |    | code128 | 27 |
| gs1-128composite | 130 |  | azteccode | 26 |
| databarexpandedcomposite | 123 |  | datamatrix | 23 |
| databarstackedcomposite | 104 |   | databarexpandedstacked | 23 |
| upcacomposite | 102 | | pdf417 | 23 |
| ean8composite | 95 |  | upcacomposite | 22 |
| databaromnicomposite | 94 |   | upca | 21 |
| databarstackedomni | 93 | | databarstackedomnicomposite | 20 |
| upcecomposite | 93 |  | ean8composite | 19 |
| databartruncatedcomposite | 91 |  | itf14 | 18 |
| databarlimitedcomposite | 91 |    | databarexpanded | 18 |
| databarexpanded | 47 |    | ean13 | 18 |
| code128 | 47 |    | databaromnicomposite | 18 |
| sscc18 | 43 | | ean8 | 17 |
| code39 | 43 | | code93 | 17 |
| ean13 | 35 |  | upcecomposite | 16 |
| onecode | 31 |    | databarstackedcomposite | 13 |
| code93 | 30 | | databartruncatedcomposite | 13 |
| upca | 28 |   | databarstackedomni | 12 |
| itf14 | 25 |  | databarlimitedcomposite | 12 |
| databarstacked | 24 | | upce | 11 |
| ean8 | 23 |   | databaromni | 8 |
| databaromni | 16 |    | onecode | 5 |
| japanpost | 15 |  | japanpost | 5 |
| upce | 14 |   | planet | 4 |
| databarlimited | 13 | | royalmail | 4 |
| planet | 11 | | databarstacked | 3 |
| royalmail | 11 |  | databartruncated | 3 |
| databartruncated | 10 |   | databarlimited | 3 |
| postnet | 9 | | postnet | 3 |

This next table is the same data, but sorted by encoder name to show the performance gains side by side.

| encoder | version 0.16<br>(msecs/per) | version 1.0<br>(msecs/per) |
| ------- | -----------: | ----------: |
| azteccode | 356 |  26 |
| code128 | 47 |  27 |
| code39 | 43 |  41 |
| code93 | 30 |  17 |
| databarexpanded | 47 |  18 |
| databarexpandedcomposite | 123 |  29 |
| databarexpandedstacked | 197 |  23 |
| databarexpandedstackedcomposite | 298 |  33 |
| databarlimited | 13 |  3 |
| databarlimitedcomposite | 91 |  12 |
| databaromni | 16 |  8 |
| databaromnicomposite | 94 |  18 |
| databarstacked | 24 |  3 |
| databarstackedcomposite | 104 |  13 |
| databarstackedomni | 93 |  12 |
| databarstackedomnicomposite | 181 |  20 |
| databartruncated | 10 |  3 |
| databartruncatedcomposite | 91 |  13 |
| datamatrix | 286 |  23 |
| ean13 | 35 |  18 |
| ean13composite | 133 |  34 |
| ean8 | 23 |  17 |
| ean8composite | 95 |  19 |
| gs1-128composite | 130 |  32 |
| hanxin | 536 |  36 |
| itf14 | 25 |  18 |
| japanpost | 15 |  5 |
| onecode | 31 |  5 |
| pdf417 | 164 |  23 |
| planet | 11 |  4 |
| postnet | 9 |  3 |
| qrcode | 996 |  51 |
| royalmail | 11 |  4 |
| sscc18 | 43 |  38 |
| upca | 28 |  21 |
| upcacomposite | 102 |  22 |
| upce | 14 |  11 |
| upcecomposite | 93 |  16 |

This is just the initial release of bwipjs with its new cross-compiler.  There are still many opportunities to improve both speed and code size.  But I could use your help.  The test cases for many of the bar code symbols are incomplete and many branches of code have never been run.  If you are a javascript developer and want to help, please see [[Code Coverage]].

