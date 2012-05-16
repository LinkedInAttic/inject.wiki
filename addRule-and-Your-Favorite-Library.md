If you have a library you'd like to use, here are some addRule lines that can make your favorite library CommonJS compliant.

h1. jQuery
(works by default using AMD or...)
```js
require.addRule(/^jquery$/, {
  path: "jquery.js",
  pointcuts: {
    before: function() {
      // disable amd
      define.amd.jquery = false;
    },
    after: function() {
      module.setExports(jQuery.noConflict());
      delete window["jQuery"];
    }
  }
});
```

h1. Modernizr
```js
require.addRule(/^modernizr$/i, {
  path: "modernizr.js",
  pointcuts: {
    // before: localize window.document for sandbox
    before: function() {
      this.document = window.document;
    },
    // after: capture exports as object, delete from global scope
    after: function () {
      module.setExports(window.Modernizr);
      delete window["Modernizr"];
    }
  }
});
```