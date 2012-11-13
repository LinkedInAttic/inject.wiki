CommonJS Specification Support
===

* [Modules 1.0](http://wiki.commonjs.org/wiki/Modules/1.0) - **fully supported**
* [Modules 1.1](http://wiki.commonjs.org/wiki/Modules/1.1) - **fully supported**[1]
* [Modules 1.1.1](http://wiki.commonjs.org/wiki/Modules/1.1.1) - **fully supported**[1]

CommonJS Proposal Support
===

* [Async/A](http://wiki.commonjs.org/wiki/Modules/Async/A) - fully supported
* [AMD or Transport/C](http://wiki.commonjs.org/wiki/Modules/AsynchronousDefinition) - Please see the [[AMD Support]] Page
* [Modules/SetExports](http://wiki.commonjs.org/wiki/Modules/SetExports) - fully supported

Not Planned
===
* [Modules/Metadata](http://wiki.commonjs.org/wiki/Modules/Metadata) - no use cases yet
* [Packages 1.0](http://wiki.commonjs.org/wiki/Packages/1.0) - no uses cases yet

Notes on Compatibility
===
[1] **Note** Modules 1.1+ are limited by the following constraints:

* Require 1.5 no support for "main" property
* Require 1.6 no support for "paths" attribute, using addRule() syntax instead
* Context 2.1 limiting to module.exports is assisted with pointcuts for un-modularized code, setExports support will also break 2.1 compatibility
* Context 3.1 unable to implement immutable module.id- everything in Browser JavaScript can be changed