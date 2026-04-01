This page presents the benchmark results for various releases of bwip-js. 
New results will be posted when significant changes have been made to the
cross-compiler, optimization passes, or the postscript emulation library.

### Times by Encoder

  * Slowest to fastest (latest version)
  * All times in msecs
  * Benchmarked using node.js v24.14.0 : linux/x64 : 12th Gen Intel(R) Core(TM) i5-1240P

| Encoder | v0.16 | v1.0 | v1.5 | v2.0 | v3.0 | v4.0 | v4.8 | latest |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| qrcode | 152 | 17 | 7 | 11 | 10 | 12 | 12 | 7 |
| code128 | 36 | 27 | 4 | 6 | 6 | 6 | 7 | 7 |
| hanxin | N/A | 15 | 5 | 9 | 8 | 9 | 8 | 6 |
| code39 | 39 | 42 | 3 | 5 | 4 | 5 | 5 | 5 |
| azteccode | 67 | 10 | 3 | 6 | 5 | 7 | 5 | 5 |
| databarexpandedstackedcomposite | 63 | 19 | 3 | 13 | 13 | 13 | 7 | 4 |
| databarexpandedcomposite | 46 | 22 | 3 | 5 | 5 | 5 | 6 | 4 |
| pdf417 | 42 | 14 | 2 | 7 | 6 | 7 | 4 | 4 |
| ean13composite | 35 | 17 | 2 | 5 | 4 | 6 | 5 | 4 |
| gs1-128composite | 43 | 18 | 3 | 5 | 5 | 5 | 7 | 4 |
| ean8composite | 34 | 14 | 2 | 4 | 3 | 4 | 4 | 4 |
| upcacomposite | 35 | 18 | 2 | 4 | 4 | 5 | 4 | 4 |
| datamatrix | 49 | 10 | 3 | 5 | 5 | 6 | 4 | 3 |
| dotcode | N/A | N/A | N/A | 3 | 3 | 3 | 3 | 3 |
| upcecomposite | 30 | 12 | 2 | 4 | 4 | 4 | 4 | 3 |
| databarstackedomnicomposite | 40 | 10 | 2 | 8 | 7 | 8 | 4 | 3 |
| maxicode | 186 | 20 | 4 | 4 | 4 | 4 | 5 | 3 |
| sscc18 | 34 | 24 | 2 | 3 | 3 | 3 | 3 | 3 |
| databaromnicomposite | 30 | 10 | 2 | 4 | 3 | 4 | 4 | 3 |
| databartruncatedcomposite | 26 | 6 | 2 | 3 | 3 | 3 | 4 | 3 |
| databarexpandedstacked | 46 | 14 | 2 | 11 | 10 | 11 | 4 | 3 |
| code93 | 24 | 16 | 2 | 3 | 2 | 3 | 3 | 3 |
| databarstackedcomposite | 28 | 5 | 2 | 4 | 4 | 4 | 4 | 3 |
| ean13 | 23 | 16 | 2 | 3 | 2 | 3 | 3 | 3 |
| databarlimitedcomposite | 27 | 5 | 2 | 3 | 3 | 3 | 4 | 3 |
| databarexpanded | 27 | 15 | 2 | 2 | 2 | 3 | 3 | 3 |
| upca | 23 | 15 | 2 | 3 | 2 | 3 | 3 | 3 |
| ultracode | N/A | N/A | N/A | 7 | 6 | 7 | 2 | 2 |
| itf14 | 22 | 14 | 2 | 2 | 2 | 2 | 2 | 2 |
| ean8 | 17 | 10 | 1 | 2 | 1 | 2 | 2 | 2 |
| upce | 17 | 9 | 1 | 2 | 1 | 2 | 2 | 2 |
| databaromni | 14 | 6 | 1 | 1 | 1 | 1 | 1 | 2 |
| databarstackedomni | 26 | 6 | 1 | 5 | 5 | 6 | 2 | 2 |
| onecode | 15 | 4 | 1 | 1 | 1 | 1 | 1 | 2 |
| databarlimited | 12 | 2 | 1 | 1 | 1 | 1 | 1 | 1 |
| japanpost | 12 | 5 | 1 | 1 | 1 | 1 | 1 | 1 |
| royalmail | 10 | 6 | 1 | 1 | 1 | 1 | 1 | 1 |
| planet | 11 | 3 | 1 | 1 | 1 | 1 | 1 | 1 |
| postnet | 10 | 3 | 1 | 1 | 1 | 1 | 1 | 1 |
| databarstacked | 12 | 2 | 1 | 2 | 2 | 2 | 1 | 1 |
| databartruncated | 11 | 3 | 1 | 1 | 1 | 1 | 1 | 1 |

* v0.16 : BWIPP 2016-03-28
* v1.0&numsp; : BWIPP 2016-06-03
* v1.5&numsp; : BWIPP 2017-06-09
* v2.0&numsp; : BWIPP 2020-10-02
* v3.0&numsp; : BWIPP 2021-02-06
* v4.0&numsp; : BWIPP 2023-04-03
* v4.8&numsp; : BWIPP 2025-10-24
* latest : BWIPP 2026-03-31
