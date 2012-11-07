# Contributing to Inject
You want to get involved? Awesome! Here's a quick guide to getting your development environment ready.

## Basic Pull Request Rules
* Give descriptions in your pull request
* Annotate where possible
* Good comments
* Pass JSHint
* Pass CI Check (this auto-runs for you)

Simple enough, right? Let's get hacking.

## Your Environment
1. Get yourself some node.js from http://nodejs.org/
2. Get yourself some npm (now auto installed with node)
3. Fork Inject (top right of this page!)
4. Check Out Inject `git@github.com:yourname/inject.git`
5. npm install: `cd inject && npm install`

## Build / Testing Inject
Everything we do is in the `makefile.js` script. Running `node makefile.js` will give you a list of commands.

* **build** Build the inject artifacts, placing them into `artifacts/inject-dev`
* **server** Start a local server for testing Inject. Enables local examples, and a unit test server

## Using PhantomJS for Testing (COMING)
Since we use Travis-CI, you can actually test using phantomJS. Simply download phantomJS from http://phantomjs.org/ and run `phantomjs tests/resources/phantom-run-qunit.js http://localhost:4000/tests/index.html` with the server started.

## Setting up Travis-CI
The builds come auto-ready with Travis-CI integration. It can test your commits before you even send a pull request. Visit https://travis-ci.org/ and **Sign In With Github** to turn on `yourname/inject`. Voila, now you too have Continuous Integration!