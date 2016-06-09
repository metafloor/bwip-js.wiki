This information is for bwipjs version 0.16 or earlier.  An updated version of this file will be provided for version 1.0+.

The files included in the repository provide ready-to-use examples of
bwip-js in the browser and in Node.js.  If you would like to integrate bwip-js
into a different environment, it involves the following steps:

* Load the FreeType library.  The library module must load before `bwip.js`.
* Load the main `bwip.js` file.
* Implement two host-specific interfaces.
* Create a BWIPJS instance and make a barcode.

Loading `freetype.js` and `bwip.js` into your JavaScript environment tends to be very platform specific.  If you are working with a CommonJS architecture, then you will likely need to implement a runtime JavaScript loader.  The `node-bwipjs` file gives an example implementation for Node.js.

After the two modules are loaded, you must implement two interfaces:
 * Load and execute bwip-js files on demand.  Many of the encoders rely on additional/secondary encoders.  These dependencies are implemented in the PostScript cross-compile as on-demand loading.  Your host implementation must be able to load and execute bwip-js files after the primary encoder has been invoked.
 * Provide a bitmap graphics interface.  One gotcha here is that you won't know the size of the bitmap until after the encoders have run.  To make it more interesting, you will routinely see negative values for the `x,y` coordinates.  Therefore, creating a barcode image is always a two step process.  First run the encoder/renderer and record each pixel's coordinates, along with the min/max values for x and y.  Once the encoder has returned, you can determine the bitmap dimensions and render the final image.

Also to keep in mind is that typical graphics environments (HTML canvas, PHP GD, etc.) set their origin (0,0) to the upper left-hand corner.  PostScript uses a page-up orientation and the origin is in the lower left-hand corner.  Since bwip-js implements a direct mapping to the PostScript graphics primitives, the coordinates your bitmap implementation will see have an origin set in the lower left-hand corner.  See the files `lib/canvas.js` and `node-bwipjs` for bitmap implementations that convert between the two origin conventions.

Below are the function and object prototypes for the interfaces to implement:

```javascript
// Demand-load the BWIPP encoders and renderers.
// This function is installed as a "class static" method on the
// bwip-js constructor.
BWIPJS.load = function(path) {
	// path is relative to the bwip-js root directory.  For example, a call
	// to load the one-dimensional barcode renderer will pass the path:
	//		"bwipp/renlinear.js"
	//
	// This implementation must translate the relative path to whatever is
	// required of the server framework and directory structure.
	// bwip-js tracks what has already been loaded (regardless of whether a
	// module was preloaded or demand-loaded).
	// So this interface will only be called when needed.
	//
	// Based on the server's architecture, you are free to load the module
	// either synchronously or asynchronously.  Each module has an embedded 
	// callback that notifies BWIPJS that it has loaded.
	...
}

// The bitmap interface.  bwip-js will only call the color() and set() 
// methods during encoding/drawing.  A third method is needed by the 
// host code to render the actual barcode image.
// Note that you can name this object class anything you like.  The
// host code is the only one that references it by name.
function Bitmap() {
	this.color = function(r, g, b) {
		// r,g,b will be integer values between 0 and 255
		// Save as the current color
		...
	};
	this.set = function(x, y, a) {
		// x,y will be floating point values.  Convert to int.
		// a is an alpha value between 0 (fully off) and 255 (fully on).
		x = Math.floor(x);
		y = Math.floor(y);
		
		// Save the coordinates, the alpha value, and current color
		...
		// Track the min/max values of x and y
		...
	};
	this.render = function( ... ) {
		// This is your code to render the final bitmap image.
		// Width of the bitmap is:  max_x - min_x + 1
		// Height of the bitmap is: max_y - min_y + 1
		//
		// You will need to offset the pixel coordinates by min_x and min_y.
		// And invert the y-axis if the graphics format you are using has
		// its origin in the upper-left corner.
		...
	};
}
```

Once the host framework is implemented, it's time to invoke an encoder.  You must remember that this is a PostScript emulation, so the calling conventions have a PostScript feel to them.  

BWIPP uses a two-parameter calling convention.  The first parameter is always the barcode text to be encoded.  The second parameter is the options that govern how the barcode is generated.  This second parameter can be either a string or a PostScript dictionary object.  It is recommended to use a dictionary object for the options, as they provide more flexibility. 

For example, one of the standard options available for linear/one-dimensional barcodes is the `alttext` option.  This option allows overriding what is printed as the human readable component of the barcode.  If the options are specified as a string, no spaces can occur in the `alttext` value.  This restriction does not exist if a dictionary object is used.

To invoke a barcode encoder/renderer, you do the following:

 * Install the host bitmap interface.
 * Create the dictionary object for the options parameter.
 * Add the necessary options to the object.
 * Push the barcode text onto the PostScript operand stack.
 * Push the options object onto the PostScript operand stack.
 * Invoke the encoder.  bwip-js will automatically demand load any required modules.
 
The following example calls the `code128` encoder using the `parsefnc` option to specify the FNC1 character as part of the barcode text, and provides an alternate, human readable text.

```javascript
// Select monochrome or anti-aliased fonts.  You can change the selection
// between calls.
// 0 == anti-aliased.  1 == monochrome.  Default is 0.
BWIPJS.ft_monochrome(0);	// anti-aliased

// Create a barcode writer instance
var bw = new BWIPJS;

// Create the bitmap interface and pass to the emulator
bw.bitmap(new Bitmap);

// Set the scaling factor
bw.scale(2, 2);

// Create a dictionary object and set the options
var opts = {};
opts.parsefnc    = bw.value(true);
opts.includetext = bw.value(true);
opts.alttext     = bw.value("(00)1234567890");

// Push the barcode text and options onto the operand stack
bw.push("^FNC1001234567890");
bw.push(opts);

// Invoke the encoder and render the barcode
bw.call('code128', function (e) {
	if (e) {
		// handle error
	} else {
		bw.bitmap().render();
	}
});
```
