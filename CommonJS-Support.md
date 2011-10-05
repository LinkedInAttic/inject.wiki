Basic Specification Support
===

* [Modules 1.0](http://wiki.commonjs.org/wiki/Modules/1.0) - fully supported
* [Modules 1.1](http://wiki.commonjs.org/wiki/Modules/1.1) - mostly implemented
  * Context 1.5 no support for "main" property
  * Context 1.6 no support for "paths" attribute, using manifest instead
  * Context 2.1 limiting to module.exports is assisted with pointcuts for un-modularized code
  * Context 3.1 unable to implement unmutable module.id
* [Modules 1.1.1](http://wiki.commonjs.org/wiki/Modules/1.1.1) - mostly implemented
  * Require 1.5 no support for "main" property
  * Require 1.6 no support for "paths" attribute, using manifest instead
  * Context 2.1 limiting to module.exports is assisted with pointcuts for un-modularized code
  * Context 3.1 unable to implement unmutable module.id

Proposal Support
===

* [Async/A](http://wiki.commonjs.org/wiki/Modules/Async/A) - fully supported

Planned Support
===

* [Modules/SetExports](http://wiki.commonjs.org/wiki/Modules/SetExports) - pending ratify

Not Planned Support
===

* [Transport/C](http://wiki.commonjs.org/wiki/Modules/AsynchronousDefinition) - using XHR cross domain instead
  * note: this also applies to Transport/A, Transport/B, and Transport/D as well
* [Modules/Metadata](http://wiki.commonjs.org/wiki/Modules/Metadata) - no use cases yet
* [Packages 1.0](http://wiki.commonjs.org/wiki/Packages/1.0) - no uses cases yet