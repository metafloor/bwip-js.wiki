For the vast majority of uses, bwip-js and BWIPP behave identically.  For example, if you supply the same values in the bwip-js demo and the BWIPP online bar code generator, you will get the same image.

The primary differences are with fonts and background color.

### OCR Fonts

bwip-js uses embedded versions of the OCR-A and OCR-B fonts.
Barcodes and the OCR fonts are like
chocolate and hazelnut; they were meant to go together.  Unfortunately, most
PostScript environments do not provide the OCR fonts and must fallback to Courier,
Helvetica, and other less-than-ideal typefaces.

The following two images show the differences in typeface.
The image below was rendered by bwip-js:

![bwip-js ISBN](http://metafloor.github.io/bwip-js/images/bwip-js-isbn.png?raw=true)

And the next image was rendered using BWIPP with Ghostscript:

![BWIPP/Ghostscript ISBN](http://metafloor.github.io/bwip-js/images/bwipp-isbn.png?raw=true)

The font functionality is implemented with the following logic:

 * OCR-B is used as the default font for all barcodes.
 * OCR-A is used for the extra text on the ISBN, ISMN and ISSN symbols.

These defaults can be overridden using BWIPP options.
The fonts are known to the PostScript emulation as `OCR-A` and `OCR-B`.
For example, to switch the font to OCR-A, you would specify the option:

```
textfont=OCR-A
```

For the text above the barcode on the ISBN, ISMN, and ISSN symbols, the font
can be changed using `isbntextfont`, `ismntextfont`, and `issntextfont`,
respectively.

### Background Color

A second difference between BWIPP and bwip-js rendering occurs with the
`backgroundcolor` option.  The BWIPP implementation of background color is a bit
inconsistent.  For some bar code types, the background color extends into the
human readable text, and for others, it does not.  bwip-js
does not implement BWIPP's background color handling (it is commented out in the PostScript rendering logic).
Instead, the pluggable drawing interfaces override the option and extend
the background color to cover the entire image, including all human readable text.

The first/left image in each pair is from BWIPP using ghostscript, the second from
bwip-js.

![BWIPP EAN-13](http://metafloor.github.io/bwip-js/images/bwipp-ean13-bg.png?raw=true)
![bwip-js EAN-13](http://metafloor.github.io/bwip-js/images/bwip-js-ean13-bg.png?raw=true)

![BWIPP Code128](http://metafloor.github.io/bwip-js/images/bwipp-code128-bg.png?raw=true)
![bwip-js Code128](http://metafloor.github.io/bwip-js/images/bwip-js-code128-bg.png?raw=true)

![BWIPP ISBN](http://metafloor.github.io/bwip-js/images/bwipp-isbn-bg.png?raw=true)
![bwip-js ISBN](http://metafloor.github.io/bwip-js/images/bwip-js-isbn-bg.png?raw=true)

By default, if the `backgroundcolor` option is not specified, bwip-js renders the
image with a transparent background.

## parse Option

There is a minor incompatibility between the `parse` and `parsefnc` options.  When specifying both options,
you must protect carets used to prefix the `parsefnc` sequences from the `parse` option.  For example,
your bar code requires both `parse parsefnc` as options and the text contains:

```
^FNC1^027BV01^027
```

The leading caret of the `^FNC1` sequence will be mis-processed by the `parse` option and cause a runtime
error.  The BWIPP-compatible solution is to replace the caret in the `^FNC1` sequence with the `parse` compatible
sequence:

```
^094FNC1^027BV01^027
```

94 is the ASCII value for caret.  bwip-js avoids this issue by processing the `parse` option prior to BWIPP
code execution, and uses the JavaScript RegExp `/\^\d\d\d/` to only convert entities that are meant to be converted.
The conversion will also throw an error if the value represented by the three digits is greater than 255.

One additional benefit from this approach is the `parse` logic in the BWIPP code (which appears multiple times) is
removed prior to cross-compiling, reducing code size.

## Modified/Custom Renderers

All three BWIPP renderers use postscript `eval` semantics to convert a color string in either
`rrggbb` or `ccmmyykk` format to its binary form.  Supporting this option required specialized code to be
added to bwip-js.  By replacing the evals (and the `setanycolor` function bodies) with an internal `setcolor`
operator, a considerable amount of code was eliminated.

As mentioned above, the `backgroundcolor` option was eliminated from the three renderers and replaced with code in the pluggable drawing interface.

`renlinear` has been modified to use the OCR-B characters `<` and `>` as the guard elements for EAN barcodes.

Otherwise, `renlinear` and `renmatrix` use the actual BWIPP rendering logic.

`renmaximatrix` is completely custom to bwip-js.  It has been replaced by a javascript implementation that is optimized to produce symmetric, aliased (monochrome) hexagons and bullseye rings.

 
