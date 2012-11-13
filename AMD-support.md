* [define(id?, dependencies?, factory);](https://github.com/amdjs/amdjs-api/wiki/AMD) - **fully supported**
* [require API](https://github.com/amdjs/amdjs-api/wiki/require) - **fully supported** [1]

# AMD Proposal Support
* [Loader Plugins](https://github.com/amdjs/amdjs-api/wiki/Loader-Plugins) - not supported (coming in 0.4.1) [2]
* [Common Config](https://github.com/amdjs/amdjs-api/wiki/Common-Config) - not supported

# Notes on Compatibility
[1] The require API for AMD shares the same global variable as CommonJS. These systems can coexist together

[2] AMD Loader plugins are supposed with the Inject.enableAMDPlugins() directive. Otherwise, we encourage the use of our builtin plugin architecture via addRule, which can support asynchronous downloading and processing.