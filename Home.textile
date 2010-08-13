h2. What is Scaffold?

Scaffold is a CSS pre-processor built in PHP that allows developers to easily create custom extensions to CSS and reduce the amount of time they spend writing code. Out of the box, you'll get:

* Nested Selectors
* Variables
* Minify/YUI/CSSTidy compression
* Automatically parse files through SASS.
* Combining of files
* Data URI embedding of images/fonts
* Custom CSS functions like @random()@ and @hsla()@
* Custom CSS properties like @image-replace:url();@
* Variables powered by XML
* Mixins

All of this is backed by a strong file cache, so you don't need to worry about the hit to the server. In addition, Scaffold will serve your CSS to the browser with the correct caching headers. 

* Gzip components
* Sets a far-future expires header
* Configures ETags