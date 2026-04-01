This page presents the benchmark results for various releases of bwip-js. 
New results will be posted when significant changes have been made to the
cross-compiler, optimization passes, or the postscript emulation library.

### Times by Encoder

  * Slowest to fastest (latest version)
  * All times in msecs
  * Benchmarked on linux/x64 : 12th Gen Intel(R) Core(TM) i5-1240P

| Encoder | v0.16 | v1.0 | v1.5 | v2.0 | v3.0 | v4.0 | v4.8 | latest |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| qrcode | 248 | 36 | 25 | 29 | 24 | 27 | 14 | 7 |
| hanxin | N/A | 37 | 14 | 20 | 16 | 16 | 10 | 7 |
| code128 | 51 | 41 | 5 | 5 | 4 | 6 | 6 | 7 |
| code39 | 67 | 56 | 6 | 5 | 4 | 6 | 6 | 5 |
| azteccode | 114 | 15 | 10 | 14 | 11 | 14 | 6 | 4 |
| databarexpandedcomposite | 68 | 31 | 8 | 12 | 9 | 10 | 7 | 4 |
| databarexpandedstackedcomposite | 109 | 35 | 9 | 27 | 20 | 26 | 7 | 4 |
| gs1-128composite | 73 | 32 | 8 | 9 | 7 | 9 | 8 | 4 |
| pdf417 | 71 | 22 | 7 | 16 | 11 | 15 | 6 | 4 |
| ean13composite | 58 | 28 | 6 | 11 | 9 | 9 | 7 | 4 |
| upcacomposite | 63 | 29 | 5 | 8 | 7 | 8 | 6 | 3 |
| ean8composite | 55 | 23 | 5 | 11 | 9 | 8 | 6 | 3 |
| datamatrix | 82 | 19 | 10 | 15 | 9 | 12 | 5 | 3 |
| dotcode | N/A | N/A | N/A | 7 | 6 | 6 | 4 | 3 |
| upcecomposite | 47 | 19 | 5 | 7 | 6 | 7 | 5 | 3 |
| databarstackedomnicomposite | 69 | 20 | 6 | 15 | 11 | 15 | 5 | 3 |
| maxicode | 425 | 37 | 14 | 9 | 9 | 9 | 6 | 3 |
| sscc18 | 48 | 40 | 5 | 5 | 4 | 6 | 5 | 3 |
| databaromnicomposite | 48 | 16 | 5 | 7 | 5 | 7 | 5 | 3 |
| databarlimitedcomposite | 42 | 10 | 5 | 6 | 5 | 6 | 4 | 3 |
| databartruncatedcomposite | 44 | 11 | 5 | 6 | 5 | 6 | 4 | 3 |
| ean13 | 38 | 26 | 4 | 3 | 3 | 4 | 4 | 3 |
| databarexpandedstacked | 83 | 25 | 6 | 22 | 16 | 21 | 4 | 3 |
| databarstackedcomposite | 46 | 10 | 4 | 9 | 6 | 8 | 5 | 3 |
| code93 | 36 | 24 | 3 | 3 | 2 | 3 | 3 | 3 |
| databarexpanded | 38 | 24 | 5 | 5 | 4 | 6 | 4 | 3 |
| upca | 37 | 26 | 3 | 3 | 3 | 4 | 4 | 3 |
| itf14 | 36 | 25 | 3 | 3 | 3 | 4 | 3 | 2 |
| ultracode | N/A | N/A | N/A | 13 | 10 | 13 | 3 | 2 |
| upce | 24 | 14 | 2 | 2 | 2 | 2 | 2 | 2 |
| ean8 | 25 | 15 | 2 | 2 | 2 | 2 | 2 | 2 |
| databaromni | 24 | 10 | 2 | 2 | 2 | 2 | 2 | 2 |
| onecode | 22 | 6 | 2 | 2 | 2 | 2 | 2 | 2 |
| databarstackedomni | 41 | 10 | 4 | 11 | 8 | 12 | 2 | 1 |
| japanpost | 17 | 6 | 2 | 2 | 1 | 2 | 2 | 1 |
| planet | 16 | 5 | 1 | 1 | 1 | 2 | 1 | 1 |
| postnet | 14 | 4 | 2 | 1 | 1 | 1 | 1 | 1 |
| royalmail | 18 | 5 | 1 | 1 | 1 | 2 | 1 | 1 |
| databarlimited | 16 | 4 | 2 | 2 | 1 | 2 | 1 | 1 |
| databarstacked | 18 | 4 | 1 | 3 | 3 | 4 | 1 | 1 |
| databartruncated | 17 | 6 | 2 | 1 | 1 | 2 | 1 | 1 |

### Version Information

* bwip-js v0.16 : BWIPP 2016-03-28 : node-js v4.9.1
* bwip-js v1.0&numsp; : BWIPP 2016-06-03 : node-js v6.17.1
* bwip-js v1.5&numsp; : BWIPP 2017-06-09 : node-js v8.17.0
* bwip-js v2.0&numsp; : BWIPP 2020-10-02 : node-js v12.22.12
* bwip-js v3.0&numsp; : BWIPP 2021-02-06 : node-js v14.21.3
* bwip-js v4.0&numsp; : BWIPP 2023-04-03 : node-js v20.20.2
* bwip-js v4.8&numsp; : BWIPP 2025-10-24 : node-js v24.14.0
* bwip-js latest : BWIPP 2026-03-31 : node-js v24.14.0
