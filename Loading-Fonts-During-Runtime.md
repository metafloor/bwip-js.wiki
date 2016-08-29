The FreeType library compiled for bwip-js allows for both loading and unloading of fonts during runtime.  This functionality is essentially the same as [preloading fonts](https://github.com/metafloor/bwip-js/wiki/Preloading-Fonts-Into-FreeType), but gives you the flexibility to load (and unload) fonts at any time.

If you are using the bwip-js node module, the font interface is already defined for you.  See the node.js section on the [bwip-js home page](http://metafloor.github.io/bwip-js) for details.

If you are integrating bwip-js into a non-node.js environment, the following details should be of use:

* The bwip-js wrapper around FreeType supports a maximum of ten fonts, but two of them are always reserved for the OCR-A and OCR-B fonts.  So your application code can load up to eight additional fonts.

* Loading a font is done in two steps.
  1. Load the font file into the emscripten virtual file system.
  2. Load the font into FreeType.

* Here is the code used by `demo.html` to load a font file:

    ```javascript
    // Loads a file into emscripten and freetype
    function fontLoad(fontname, filename, sizemult, fontfile) {
        Module.FS_createDataFile('/', filename, fontfile, true, false);

        var load_font = Module.cwrap("load_font", 'number',
                                    ['string','string','number']);
        var rv = load_font(filename, fontname, sizemult);
        if (rv != 0) {
            FS.unlink('/' + filename);
            throw 'Error: font load failed [' + rv + ']';
        }
    }
    ```

    * `fontname` is the name of the font, as it will be known to the PostScript emulation.  It should contain
    only alphanumeric characters and dashes, for example `OCR-B`.  Font names are case insensitive.
    * `fontfile` is the file name to use in the emscripten file system.  In the code above, the files are always
    placed in the `/` root directory.
    * `sizemult` is a font size multiplier to make the font fit better with the hard-coded font metrics in
    BWIPP.  BWIPP uses Courier as its default font (Helvetica for the UPC/EAN symbologies), which is a shorter
    font than most.  The fonts you use may need to be increased or decreased in size to provide better fit.
    A `sizemult` of 100 mean 100%.
    * `fontfile` is the contents of the font file.  Is must be a binary JavaScript string.

    Note that `FS_createDataFile()` will throw on error whereas `load_font()` returns an error code (non-zero).
    In the code above, when an error occurs in `load_font()`, the new font file is first deleted before throwing
    to make error handling consistent for the caller.

* Once the font is loaded into FreeType, your code can use the font in bwip-js by adding the BWIPP option:

    ```
    textfont=Your-Font-Name
    ```

* For the ISBN, ISMN, and ISSN symbologies, `textfont` is used for the digits below the `EAN-13` bar code, and 
  `isbntextfont`, `ismntextfont` and `issntextfont` are used (respectively) for the human readable text above
  the barcode.

* To unload a font, the reverse procedure is used:

    ```javascript
    // Unload the font from FreeType
    var close_font = Module.cwrap("close_font", 'number', ['string']);
    var rv = close_font(fontname);
    if (rv != 0) {
        // Ignore the error - it usually means FreeType doesn't know about the font
    }
    // Delete the font file
    FS.unlink('/' + filename);
    ```

* If you reference an unloaded font in your call to bwip-js (or any unknown font name), the OCR-B font will be
  used by default.
