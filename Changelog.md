## <sup>1.3.1</sup>
#### *Jan 1, 2016* — [Diff](https://github.com/bestiejs/platform.js/compare/1.3.0...1.3.1) — [Docs](https://github.com/bestiejs/platform.js/blob/1.3.1/doc/README.md)

 * Added Microsoft Edge as a browser

## <sup>1.3.0</sup>
#### *Dec 1, 2014* — [Diff](https://github.com/bestiejs/platform.js/compare/1.2.0...1.3.0) — [Docs](https://github.com/bestiejs/platform.js/blob/1.3.0/doc/README.md)

 * Added Safari 8.0, IE Tech Preview, IE Mobile 11, Breach and Opera Mini 8 as browsers
 * Added Windows 10 as an OS
 * Added `"Mobile"` postfix for newer Opera Mobile
 * Added `"like Chrome vX"` to `platform.description` for Chromium-based Opera browsers
 * Fixed detection of 64-bit Chrome running on Windows
 * Renamed `"Turbo / Uncompressed"` to `"Turbo/Uncompressed"`
 * Renamed `"Windows Phone OS"` to `"Windows Phone"`
 * Removed desktop mode indicators for older Opera Mobile/Mini

## <sup>1.2.0</sup>
#### *Jun 23, 2014* — [Diff](https://github.com/bestiejs/platform.js/compare/1.1.0...1.2.0) — [Docs](https://github.com/bestiejs/platform.js/blob/1.2.0/doc/README.md)

 * Added support for IE11 identifying as other browsers
 * Fixed Node.js, Narwhal and RingoJS detection
 * Removed testing for Narwhal and Node 0.6
 * Renamed "Windows Phone" to "Windows Phone OS" for consistency
 * Added special case of `platform.os.family` for Windows 7

## <sup>1.1.0</sup>
#### *May 26, 2014* — [Diff](https://github.com/bestiejs/platform.js/compare/1.0.0...1.1.0) — [Docs](https://github.com/bestiejs/platform.js/blob/1.1.0/doc/README.md)

 * Added context objects support for  `platform.parse()`
 * Added IE 11, Opera 15+ and BlackBerry 10 as browsers
 * Added PS3/4, Wii, Wii U, Xbox 360, Xbox One, Samsung Galaxy S3 and S4 as products
 * Added HTC, Nintendo, and Microsoft as manufacturers
 * Added Firefox OS and Windows 8.1 as OSes
 * Added Blink as a layout engine
 * Renamed `"Mac OS X"` to `"OS X"` and `"Iron"` to `"SRWare Iron"`
 * Fixed detection of `platform.os.architecture` on Node.js
 * Added detection of Rhino running with `require` support
 * Fixed Firefox Mobile on Android being detected as Android Browser
 * Fixed detection of Chrome Mobile
 * Prevented errors from being thrown when parsing unknown UAs
 * Added detection of correct global variable in Browserified module
 * Prevented Browserify from erroring during compilation

## <sup>1.0.0</sup>
#### *Aug. 18, 2012* — [Diff](https://github.com/bestiejs/platform.js/compare/a175fc9bea02675151e5cdbbbf2bb48dc22b86e4...1.0.0) — [Docs](https://github.com/bestiejs/platform.js/blob/1.0.0/doc/README.md)
 * Made `platform.os` an object
 * Changed AMD module name back to anonymous
 * Added PS Vita and Google TV as products
 * Added Chrome Mobile for Android and iOS as a browser
 * Fixed issue with Node.js detection
 * Fixed issue where Konqueror is always detected as using KHTML instead of WebKit
 * Renamed `"Fennec"` to `"Firefox Mobile"`
 * Detected Opera Mini/ Mobile desktop modes

## <sup>1.0.0-pre</sup>
#### *Mar. 1, 2012* — [Diff](https://github.com/bestiejs/platform.js/compare/0.4.0...a175fc9bea02675151e5cdbbbf2bb48dc22b86e4) — [Docs](https://github.com/bestiejs/platform.js/blob/a175fc9bea02675151e5cdbbbf2bb48dc22b86e4/doc/README.md)

 * Removed `platform.noConflict`
 * Added IceWeasel as a browser
 * Ensured that `platform.toString` returns a string
 * Fixed parsing of WebKit build numbers
 * Added detection of CPU architecture on server-side JavaScript environments

## <sup>0.4.0</sup>
#### *Nov. 22, 2011* — [Diff](https://github.com/bestiejs/platform.js/compare/0.3.1...0.4.0) — [Docs](https://github.com/bestiejs/platform.js/blob/0.4.0/docs/README.md)

 * Added `platform.ua`
 * Changed AMD module name to `"platform"`
 * Added Windows 2000 SP1 and Haiku as OSes
 * Added WebPositive as a browser
 * Added `platform.parse` support for PhantomJS, Adobe AIR, and Opera with UA masking
 * Avoided IE platform preview checks in `platform.parse`
 * Fixed `platform.parse` inconsistencies in Opera
 * Improved Opera Mobile detection

## <sup>0.3.1</sup>
#### *Nov. 13, 2011* — [Diff](https://github.com/bestiejs/platform.js/compare/0.3.0...0.3.1) — [Docs](https://github.com/bestiejs/platform.js/blob/0.3.1/docs/README.md)

 * Improved formatting of `platform.os`

## <sup>0.3.0</sup>
#### *Nov. 13, 2011* — [Diff](https://github.com/bestiejs/platform.js/compare/0.2.0...0.3.0) — [Docs](https://github.com/bestiejs/platform.js/blob/0.3.0/docs/README.md)

 * Added `platform.parse`, `platform.prerelease` and `platform.manufacturer`
 * Added HP TouchPad, Nokia N9, and Samsung Galaxy S and S2 as products
 * Added Raven, Amazon Silk, and WebKit Nightly as browsers
 * Added Windows 8, CentOS, Debian, Fedora, FreeBSD, Gentoo, Kubuntu, Linux Mint, Red Hat, SuSE, Ubuntu and Xubuntu as browsers
 * Fixed Safari 2.x and Opera 9.25 bugs
 * Fixed issue with Opera UA masking
 * Fixed issue with Opera being detected as Firefox
 * Fixed Opera Mini version detection
 * Fixed issue with multiple toString definitions
 * Renamed `x86` and `x86_64` to `32-bit` and `64-bit`
 * Improved Narwhal/Ringo detection
 * Added support for `like Chrome 17+`-style descriptions and update Chrome build info

## <sup>0.2.0</sup>
#### *Jun. 7, 2011* — [Diff](https://github.com/bestiejs/platform.js/compare/0.1.337...0.2.0) — [Docs](https://github.com/bestiejs/platform.js/blob/0.2.0/docs/README.md)

 * Renamed Platform.js to platform.js
 * Added support for Opera identifying as other browsers
 * Added Tasman as a layout engine
 * Fixed issue with IE6/7 `null` values
 * Fixed issue with Ringo detection
 * Simplified IE platform preview detection

## <sup>0.1.337</sup>
#### *Jun. 3, 2011* — [Diff](https://github.com/bestiejs/platform.js/compare/1e98836d5bddb94d0f1bb651ce858e5592810ec4...0.1.337) — [Docs](https://github.com/bestiejs/platform.js/blob/0.1.337/docs/README.md)

 * Initial release
 * Fixed issue with Closure Compiler munging `platform` name
