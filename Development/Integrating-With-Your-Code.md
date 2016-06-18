The files included in the repository provide ready-to-use examples of
bwipjs in the browser and in Node.js.  If you would like to integrate bwipjs
into a different environment, it involves the following steps:

* Load the FreeType library. 
* Load the BWIPP library.
* Load the bwipjs library.
* Define the bitmap interface.

Loading `freetype.js` into your JavaScript environment tends to be very platform specific.  The code was created with [Emscripten](https://github.com/kripken/emscripten).  If your environment is compatible with emscripten, then it should work out of the box.  Emscripten modules define a global `Module` handle which in the example below has been assigned to the `freetype` variable.

Both the BWIPP and bwipjs libraries are conventional JavaScript files that
define two global objects.  `bwipp.js` defines the `BWIPP` symbol, and
`bwipjs.js` defines the `BWIPJS` symbol.  Both files are CommonJS aware and
will assign their global objects to `module.exports` if available.  This
allows them to be loaded using `require()` in node.js, for example.

`BWIPJS` is a constructor that should be called with the `new` operator.
`BWIPP` is a factory method and is called as a function returning an instance.

You must define the bitmap graphics interface.  See `lib/bitmap.js` for the one used by the demo, and `node-bwipjs.js` for a slightly different version.  One gotcha here is that you won't know the size of the bitmap until after the encoders have run.  To make it more interesting, you will routinely see negative values for the `x,y` coordinates.  Therefore, creating a barcode image is always a two step process.  First run the encoder/renderer and record each pixel's coordinates, along with the min/max values for x and y.  Once the encoder has returned, you can determine the bitmap dimensions and render the final image.

Also keep in mind that typical graphics environments (HTML canvas, PHP GD, etc.) set their origin (0,0) to the upper left-hand corner.  PostScript uses a page-up orientation and the origin is in the lower left-hand corner.  Since bwip-js implements a direct mapping to the PostScript graphics primitives, the coordinates your bitmap implementation will see have an origin set in the lower left-hand corner.  See the aboved mentioned Bitmap implementations for code that converts between the two origin conventions.

Below is the Bitmap prototype you need to implement:

```javascript
// The bitmap interface.  It's called Bitmap here, but it can be any name
// you wish; your code is the only one that will reference the name.
function Bitmap() {
	// Sets the minimum size of the image.  BWIPP has a concept of
	// border-area (similar to CSS padding) that can be set as part of
	// the rendering options.   
	//     llx : lower-left corner x value.
	// 	   lly : lower-left corner y value.
	//     urx : upper-right corner x value
	//     ury : upper-right corner y value.
	this.extent = function(llx, lly, urx, ury) {
		// The x,y values are floating points.  Convert to int.
		llx = Math.floor(llx);
		lly = Math.floor(lly);
		urx = Math.floor(urx);
		ury = Math.floor(ury);

		// Track the min/max values of x and y
		...
	}
	// Defines the current color to apply when set() is called. 
	this.color = function(r, g, b) {
		// r,g,b will be integer values between 0 and 255
		// Save as the current color
		...
	};
	// Sets a pixel at coordinates (x,y) using the current color with
	// specified alpha.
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
	// This function is not called by bwipjs; it is your code to
	// render the final bitmap image.
	this.render = function( ... ) {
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

Now we are ready to create a barcode.  BWIPP requires two parameters; the
barcode text to encode and either an options object or string.
The example below uses an options object which is more flexible than using
a string of space-separated options values.

The example calls the `code128` encoder using the `parsefnc` option to include the FNC1 character as part of the barcode text, and provides alternate human readable text.

```javascript
// Initialize a barcode writer object.  This is the interface between
// the low-level BWIPP code, freetype, and the Bitmap object.
// The `freetype` parameter is the Emscripten `Module` object.
// The boolean `monochrome` flag switches freetype between
// anti-aliased (false) and monochrome (true) font rendering.
var bw = new BWIPJS(freetype, false /*use anti-aliased fonts*/);

// Add a bitmap instance
bw.bitmap(new Bitmap);

// Set the x,y scaling factors
bw.scale(2, 2);

// Create an options object.  See the bwipjs and BWIPP documentation
// for possible values.
// You can use any plain JavaScript values.  Numbers, bools and strings.
var opts = {
	parsefnc:true,
	includetext:true,
	alttext:"(00)1234567890",
};

// Call into the BWIPP cross-compiled code.   BWIPP() is a factory
// method that returns a function object.  You can call the
// function object multiple times (and reuse the BWIPJS object as
// well), but you will likely need to create a new Bitmap object
// prior to each call.
try {
	BWIPP()(bw, 'code128', "^FNC1001234567890", opts);
} catch (e) {
	// handle error
}

// Render the barcode.  This is your function so change as necessary.
// bw.bitmap() returns the Bitmap instance created above.
bw.bitmap().render();
```

