# Navigation Hierarchy
* Home
  * Main CTA (download)
  * Getting Started / Live Example
  * Github Link
  * Main Selling Points
* Download
* Documentation
  * API
    * 0.4.x
      * Inject.setModuleRoot()
      * require()
        * CJS require - require("path")
        * CJS require.ensure - require.ensure(['moduleA'], function(moduleA) {})
        * Non standard require.run - require.run("path")
        * AMD require - require(['moduleA'], function(require) {})
      * define() (amd only)
      * Inject.setExpires()
      * Inject.setCacheKey()
      * Inject.addRule()
      * Inject.manifest()
      * Inject.reset()
      * Inject.enableDebug()
      * Inject.enableAMDPlugins()
      * Inject.plugin()
      * Inject.version
* Bug Tracker: links to https://github.com/linkedin/inject/issues
* News: uses Jekyll blog system

# Documentation Pages
We really like the style of jQuery with individual API calls documented w/ an example http://api.jquery.com/add/

# News pages
The jekyll engine is really powerful. http://github.com/jakobo/jakobo.github.com is a great example of what we can do with it as far as news postings go.