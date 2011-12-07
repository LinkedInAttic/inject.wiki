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
* [AMD or Transport/C](http://wiki.commonjs.org/wiki/Modules/AsynchronousDefinition) - mostly supported
  * AMD is not a direct requirement, as Cross Domain + XHR can satisfy most conditions that AMD set out to solve, without the need to wrap modules in calls that make them script tag compatible.
  * require() does not take an array[] yet like requirejs
  * code and tests are not fully enabled

Planned Support
===

* [Modules/SetExports](http://wiki.commonjs.org/wiki/Modules/SetExports) - fully supported

Not Planned Support
===
* [Modules/Metadata](http://wiki.commonjs.org/wiki/Modules/Metadata) - no use cases yet
* [Packages 1.0](http://wiki.commonjs.org/wiki/Packages/1.0) - no uses cases yet