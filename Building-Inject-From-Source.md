What You'll Need
===
* [nodejs](http://nodejs.org/)
* [npm](http://npmjs.org/)

Setting Up
===
1. *Install Node* Download nodejs from the above link. The default installation should be fine for most people.
2. *Install npm* Run the script command for npm available at the above link. The defaults should again be fine here.
3. *Install coffeescript globally* (recommended) Once npm is installed, you can go to a terminal and enter the command `sudo npm install -g coffee-script`. This will install coffeescript globally for you. Coffeescript is the language inject is written in, and having access to the compiler makes things easier. This will also help if you'd like to make changes to the inject source code- Coffeescript provides functionality such as automatic file watching.
4. *In source directory, "npm install"* doing `npm install` inside of the source directory ensures all the dependencies needed are available. They are placed in the `node_modules` directory.

Building
===
`cake build`

Info about build options here

Verifying Tests
===