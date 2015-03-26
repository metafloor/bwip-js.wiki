The FreeType library was compiled to allow run-time loading of OpenType fonts.  (TrueType fonts may work but are untested.)  The following discussion is specific to browser usage, but the general procedure should also apply to server-side JavaScript.

* Emscripten provides built-in preloading of files into its virtual file system.  This feature automatically delays the main initialization of emscripten/freetype while waiting for the files to be retrieved from the server.  It is a convenient feature that makes working with asynchronous file loading a lot easier.

* It is also possible to load files after initialization.  This [wiki page](https://github.com/metafloor/bwip-js/wiki/Loading-Fonts-During-Runtime) describes the process.

* To preload files, you must execute the following code prior to loading `freetype.js`.  This code block was taken from the bwip-js file `demo.html`:

    ```html
    <script type="text/javascript">
    var Module = {
        preRun:[ function() {
            Module.FS_createPreloadedFile("/", "Inconsolata.otf",
                                         "Inconsolata.otf", true, false);
        } ],
        postRun:[ function() {
            var load_font = Module.cwrap("load_font", 'number',
                                        ['string','string','number']);
            load_font("Inconsolata.otf", "INCONSOLATA", 108);
        } ]
    };
    </script>
    <script type="text/javascript" src="freetype.js"></script>
    <script type="text/javascript" src="bwip.js"></script>
    ```

* Note the sequence of operations.  First define the `Module` object.  Then load `freetype.js` followed by `bwip.js`.

* We use the `preRun` step to define what files are loaded into emscripten's virtual file system.  In the example
above, `FS.createPreloadedFile()` defines a file in the root `/` directory called `Inconsolata.otf`.  The third parameter specifies the URL where the file is located on your server.  For the demo, the font file is located in the same directory as `demo.html`, so no extra URL information is required.  The fourth and fifth parameters define the `allowRead` and `allowWrite` file modes in the virtual file system.

* The bwip-js wrapper for FreeType allows for a maximum of 10 fonts, but two are reserved for the OCR-A and OCR-B fonts.  So your code can load up to eight additional fonts.

* The `postRun` step executes after emscripten has executed the `main()` function in the `freetype.js` module.  At this point, the OCR-A and OCR-B fonts have been defined and any files you specified in the `preRun` step have loaded into the virtual file system.  You need to tell FreeType about your fonts.

* bwip-js exports a function in `freetype.js` called `load_font()` but does not declare it.  The code below declares the function locally in the `postRun` step:

    ```javascript
    var load_font = Module.cwrap("load_font", 'number',
                                 ['string','string','number']);
    ```

* `load_font()` takes three parameters.
  1. The path to the font file.  Your current working directory in the virtual file system is `/`, so there is no need to include path information unless you added it in `createPreloadedFile()`.
  2. The name of the font as it will be known in the PostScript emulation.  Font names are case-insensitive.
  3. An integer scaling factor.  This is the only tricky part to the whole procedure.  Fonts are not defined to a uniform size and, for the same point-size, may render larger or smaller.  The scaling factor allows you to change the relative size of the font so that it fits the font metrics built into BWIPP.  BWIPP uses the default Courier and Helvetica fonts defined for all PostScript environments.  And much of the code expects your
fonts to match those sizes.  (There are options to override these defaults, but it is a lot easier to just make your font match.)

    The best way to determine the scaling factor is to start with 100, which renders the font at 100%.  Then run
    the bwip-js demo and generate an `EAN13` barcode using the default OCR-B font.  Note how tightly the digits
    are nestled into the bars at the bottom of the barcode.  Then add the following to the options field:

    ```
    textfont=YourFontName
    ````

    And click `Show Barcode`.  You should now see your font in-place of the OCR-B font.  If the font is too small,
    increase the scaling factor.  If the font appears too large, decrease it.  As a point of reference, the OCR
    fonts are tall and wide, much larger than typical.  Internally, bwip-js uses a scaling factor of 90 to
    get them down to expected size.

* The demo code shows the loading of the open-source [Inconsolata font]
(http://www.levien.com/type/myfonts/inconsolata.html).  It is a smaller font by comparison, so the demo sets its
scaling factor to 108.  To see the font in action, add the following in the options field of any linear
barcode (two-dimensional barcodes do not render human-readable text in BWIPP):

    ```
    textfont=Inconsolata
    ```