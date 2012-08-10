Looking to Upgrade Inject? This migration guide can be a huge asset. To use the migration guide, locate your "Major" and "Minor" revision number. Inject versions are in the format of **major.minor.build**. There should be no API incompatibilities between the "Build" versions.

* **Major**: These represent not only overhauls of the code, but top-down rearchitectures of the code post 1.x. These include removal of browser support or radical architecture changes. Major revisions may not be easily migrated from one to another.
* **Minor**: These represent backwards incompatible changes to the code. Please reference the below migration guide for how to migrate from one Minor build to the next.
* **Build**: The build version number should not affect your existing install, and is always recommended as a safe upgrade.

# 0.x.x Branches
## 0.3.x => 0.4.x (unreleased)
**Renamed APIs** the following APIs have been moved to a new location. Search/Replace can catch instances in your code.
* require.clearCache() => Inject.clearCache()
* require.reset() => Inject.reset()
* require.manifest() => Inject.manifest()
* require.addRule() => Inject.addRule()
* require.setExpires() => Inject.setExpires()
* require.setCrossDomain() => Inject.setCrossDomain()  
  **this method also has changes (see below)**
* require.setModuleRoot() => Inject.setModuleRoot()  
  **this method also has changes (see below)**
* Inject.defineAs() => Inject.INTERNAL.defineExecutingModuleAs()  
  This was always intended as an internal method that needed to be reachable from the eval() scope
* Inject.undefineAs() => Inject.INTERNAL.undefineExecutingModule()  
  This was always intended as an internal method that needed to be reachable from the eval() scope
* Inject.createModule() => Inject.INTERNAL.createModule()
  This was always intended as an internal method that needed to be reachable from the eval() scope
* Inject.setModuleExports() => Inject.INTERNAL.setModuleExports()
  This was always intended as an internal method that needed to be reachable from the eval() scope

**APIs with Changes** the following APIs have been changed. Notes for integration are included.
* require.clearCache() => Inject.clearCache()  
  This no longer takes a parameter, and simply clears the localStorage cache for Inject
* require.setModuleRoot() => Inject.setModuleRoot()  
  setModuleRoot() now requires an ending slash
* require.setCrossDomain() => Inject.setCrossDomain()
  The object passed in to Inject.setCrossDomain will contain two attributes `realyHtml` (hasn't changed) and `relaySwf` (new). The addition of easyXDM requires you specify a SWF file location. We recommend putting the SWF file alongside the HTML file. Additionally, the `relay.html` file will need to be updated.

**Additional Changes** you will also need to make the following changes as part of this migration
* update `relay,.html` file to new version (cross domain only)  
  Inside of `relay.html` there is a new directive `ALLOWED_DOMAIN` which you can set to the domain running inject. This will take advantage of easyXDM's added security.
* upload new `relay.swf` to a location accessible to both domains (cross domain only)
* You may need to change some paths if you were using addRule() plus relative information. Against the spec, earlier versions of Inject were calculating relative module identifiers as relative module paths. While 99% of the time this was not an issue, if you had `a` map to `dir/a` and inside `dir/a` you would require `./b`, originally it would resolve to `dir/b` which was incorrect. It should be relative to the module's identifier (`a` in this example).

## 0.2.x => 0.3.x
No migration notes are available from this release.

## 0.1.x => 0.2.x
No migration notes are available from this release.