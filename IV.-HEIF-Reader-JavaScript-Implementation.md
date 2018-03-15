# HEIF Reader JavaScript Implementation
This is a pre-built JavaScript port of the HEIF Reader library and API using Emscripten and asm.js. It can be used with an HEVC/H.265 decoder JavaScript implementation (such as [libde265.js](http://www.libde265.org/blog/2014/04/10/libde265-js-javascript-hevch-265-bitstream-decoder/)).

Please check [examples](https://nokiatech.github.io/heif/examples.html) page to see HEIF files presented by this JavaScript implementation.

Note that the JavaScript player is provided for demonstration purposes and is not a full-featured HEIF player.

JavaScript files can be found from [gh-pages](https://github.com/nokiatech/heif/tree/gh-pages/js) branch. Main files of the player are:
* heif-api.js
  * Provides HEIFReader object which wraps part of HEIF reader C++ API functionality.
* libde265.js
  * HEVC/H.265 decoder implementation from https://github.com/strukturag/libde265 compiled to JavaScript.
  * See https://github.com/strukturag/libde265.js
* hevc-decoder.js
  * Interface for using libde265.js H.265 decoder.
* image-provider.js
  * Contains helper functions to use heif-api.js and hevc-decoder.js.
* heif-extension.js
  * Walks through all the ```<img>``` and ```<video>``` HTML elements and replaces them by HEIF canvas elements.
