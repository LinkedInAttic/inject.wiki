```
Notes from the LI JavaScript Team

TODO:
!* Expiration added to JSON Object
!* inject().clear() to clear localstorage cache
!* set "this" to the exports object instead of window
* ensure under the limit, if not, begin dropping files until stuff fits
* change to module.* with module.exports instead of just exports.*
* verify callback ran before exports "module.ready = true"
* window.JSON = inject().getInternal("JSON")
* Versioning? inject("module@1.2.1", function(module) { ... })
* Resolution of path to function/object w/ pointcuts (think jQuery)

* Seth (use)
* Matt (use)
* Eguene (program)

inject("a", "jQuery", function(a, jq) {
  var $ = jq.$
  a.myABaseModule
})

// ...

inject("a-base", function(aBase) {
  var foo = function() {}
  // ....

  exports.myABaseModule = foo
  // ? module.ready = true? (common JS spec?)
})


// ...

inject("a", "jQuery", function(a, $) {
  a.myABaseModule
})
```