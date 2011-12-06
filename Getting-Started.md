Getting Started With Inject
===
This page is designed to get you up and running with the latest version of Inject. For greater detail, there is an Advanced Usage section, and a guide to the API.

Download Inject
===
The latest version of inject is always available via the source repository at https://github.com/Jakobo/inject/tree/master/artifacts. Simply scroll down to the latest built version, and inside is the required JS and optional HTML files. Copy them to your own server, and we can begin integrating.

Adding Inject to Your Page
===
This walkthrough is assuming you're using a directory called `js` which contains all of your javascript, possibly even this file. It also assumes inside of the `js` directory is a `modules` directory which will contain all of your modules. Your directory layout might look like the following:

```
|-index.html
|-relay.html (optional)
|-js
    |-inject.js
    |-modules
      |-math.js
      |-increment.js
      |-program.js
```

The location of the modules directory does not need to be under the `inject.js` file, but it's common practice to group files of similar types together such as JavaScript.

Starting Your JavaScript
===
