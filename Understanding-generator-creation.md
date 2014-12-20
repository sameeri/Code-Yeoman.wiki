A `generator` is a crucial part of the Yeoman ecosystem.

In it's entirety, it's a node module.

It has the following characteristics however.

* It has a specified folder structure. 
* The folder name that starts with "generator-". 
* The package.json file has the name as the generator-name.
* The package.json has "yeoman-generator" as one of it's keywords.
* The module iteself, is an `index.js` file that resides in a directory called `app`.
* The module depends on the `yeoman-generator` npm module.
 
So,

```sh
generator-some-awesome-project-generator
      \app
         \index.js
```

package.json

```json
{
  "name": "generator-some-awesome-project-generator",
  "version": "0.1.0",
  "description": "",
  "keywords": ["yeoman-generator"],
  "dependencies": {
    "yeoman-generator": "^0.17.3"
  }
}
```

Steps:


* Create a directory with such a name, generator-some-awesome-project-generator.
* CD in to the directory.
* npm init
* Make sure the package.json file has the `name` and `keywords` setup correctly.
* npm install --save yeoman-generator, to install the required dependecy.
* create the app directory, and an index file inside it.


```bash
mkdir generator-some-awesome-project-generator
cd generator-some-awesome-project-generator 
```

```bash
$ npm init
This utility will walk you through creating a package.json file.
It only covers the most common items, and tries to guess sane defaults.

See `npm help json` for definitive documentation on these fields
and exactly what they do.

Use `npm install <pkg> --save` afterwards to install a package and
save it as a dependency in the package.json file.

Press ^C at any time to quit.
name: (generator-some-awesome-project-generator)
version: (1.0.0)
description: A custom yeoman generator
entry point: (index.js)
test command:
git repository:
keywords: yeoman-generator
author: Sameeri Marryboyina
license: (ISC)
About to write to c:\work\sameeri\Code-Yeoman\generator-some-awesome-project-gen
erator\package.json:

{
  "name": "generator-some-awesome-project-generator",
  "version": "1.0.0",
  "description": "A custom yeoman generator",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "keywords": [
    "yeoman-generator"
  ],
  "author": "Sameeri Marryboyina",
  "license": "ISC"
}


Is this ok? (yes) yes
```

```bash
mkdir app
cd app
```

```bash
touch index.js
```


Okay! Now, we are ready to put some code in the index.js file.

Since it's a module, let's start with exporting a module.

```js
module.exports = {};
```

Our code does nothing at this point of time. 

The yeoman-generator module that we added as a dependency provides an API.

So let's go ahead and require it.

```js
var yeoman_generator = require(`yeoman-generator`);
module.exports = {};
```

Let's see what the yeoman-generator module provides us with.

```js
var yeoman_generator = require('yeoman-generator');
console.log(yeoman_generator);
module.exports = {};
```

Since we do not need to run this as a generator yet, we can just run it using node.

```bash
$ node app/index.js
{ [Function: createEnv]
  file:
   { _options: { write: true, encoding: 'utf8', logger: [Object] },
     createEnv: [Function] },
  Base:
   { [Function: Base]
     super_: { [Function: EventEmitter] listenerCount: [Function] },
     extend: [Function: extend] },
  NamedBase:
   { [Function]
     super_: { [Function: EventEmitter] listenerCount: [Function] },
     extend: [Function: extend],
     __super__:
      { cacheRoot: [Function: cacheRoot],
        _prepCopy: [Function: _prepCopy],
        copy: [Function: copy],
        bulkCopy: [Function: bulkCopy],
        read: [Function: read],
        write: [Function: write],
        template: [Function: template],
        engine: [Function: engine],
        _directory: [Function: _directory],
        directory: [Function: directory],
        bulkDirectory: [Function: directory],
        fetch: [Function: _fetch],
        extract: [Function: _extract],
        tarball: [Function: _extract],
        expand: [Function: expand],
        expandFiles: [Function: expandFiles],
        isPathAbsolute: [Function],
        mkdir: [Function],
        runInstall: [Function],
        installDependencies: [Function],
        bowerInstall: [Function: install],
        npmInstall: [Function: install],
        _: [Object],
        remote: [Function],
        remoteDir: [Function],
        domUpdate: [Function: domUpdate],
        append: [Function: append],
        prepend: [Function: prepend],
        appendToFile: [Function: appendToFile],
        prependToFile: [Function: prependToFile],
        generateBlock: [Function: generateBlock],
        appendFiles: [Function: appendFiles],
        attributes: [Function: attributes],
        appendScripts: [Function: appendScripts],
        removeScript: [Function: removeScript],
        appendStyles: [Function: appendStyles],
        removeStyle: [Function: removeStyle],
        appendScriptsDir: [Function: appendScriptsDir],
        appendStylesDir: [Function: appendStylesDir],
        readFileAsString: [Function: readFileAsString],
        writeFileFromString: [Function: writeFileFromString],
        help: [Function: help],
        usage: [Function: usage],
        desc: [Function: desc],
        argumentsHelp: [Function: argumentsHelp],
        optionsHelp: [Function: optionsHelp],
        yeoman: '\n     _-----_\n    |       |\n    |\u001b[31m--(o)--\u001b[39m
|   .--------------------------.\n   `---------'  |    \u001b[1m\u001b[33mWelcom
e to Yeoman\u001b[39m\u001b[22m,    |\n    \u001b[33m(\u001b[39m _\u001b[33m'U`\
u001b[39m_ \u001b[33m)\u001b[39m   |   \u001b[1m\u001b[33mladies and gentlemen!\
u001b[39m\u001b[22m  |\n    /___A___\\   \'__________________________\'\n     \u
001b[33m|  ~  |\u001b[39m\n   __\u001b[33m\'.___.\'\u001b[39m__\n '   \u001b[31m
`  |\u001b[39m° \u001b[31m' Y\u001b[39m `\n',
        user: [Object],
        prompt: [Function],
        invoke: [Function: invoke],
        spawnCommand: [Function: spawnCommand],
        option: [Function: option],
        argument: [Function: argument],
        parseOptions: [Function],
        checkRequiredArgs: [Function],
        run: [Function: run],
        runHooks: [Function: runHooks],
        hookFor: [Function: hookFor],
        defaultFor: [Function: defaultFor],
        composeWith: [Function: composeWith],
        rootGeneratorName: [Function],
        rootGeneratorVersion: [Function],
        _getStorage: [Function],
        _getGlobalStorage: [Function],
        destinationRoot: [Function],
        sourceRoot: [Function],
        templatePath: [Function],
        destinationPath: [Function],
        getCollisionFilter: [Function],
        determineAppname: [Function],
        registerTransformStream: [Function],
        _writeFiles: [Function] } },
  test:
   { decorated: [],
     deprecate: [Function],
     setUpTestDirectory: [Function: before],
     before: [Function],
     decorate: [Function: decorate],
     stub: [Function: stub],
     restore: [Function: restore],
     gruntfile: [Function],
     assertFile: [Function],
     assertNoFile: [Function],
     assertFiles: [Function],
     assertFileContent: [Function],
     assertNoFileContent: [Function],
     assertTextEqual: [Function],
     assertImplement: [Function],
     testDirectory: [Function],
     mockPrompt: [Function],
     restorePrompt: [Function],
     createDummyGenerator: [Function],
     createGenerator: [Function],
     registerDependencies: [Function],
     run: [Function] },
  assert:
   { [Function: ok]
     AssertionError: { [Function: AssertionError] super_: [Object] },
     fail: [Function: fail],
     ok: [Circular],
     equal: [Function: equal],
     notEqual: [Function: notEqual],
     deepEqual: [Function: deepEqual],
     notDeepEqual: [Function: notDeepEqual],
     strictEqual: [Function: strictEqual],
     notStrictEqual: [Function: notStrictEqual],
     throws: [Function],
     doesNotThrow: [Function],
     ifError: [Function],
     file: [Function],
     noFile: [Function],
     files: [Function],
     fileContent: [Function],
     noFileContent: [Function],
     textEqual: [Function],
     implement: [Function],
     notImplement: [Function] },
  generators:
   { Base: { [Function: Base] super_: [Object], extend: [Function: extend] },
     NamedBase:
      { [Function]
        super_: [Object],
        extend: [Function: extend],
        __super__: [Object] } } }
```

If we add lodash to make use of it's awesome functionality, we can query the keys of the exposed object.

```js
var yeoman_generator = require('yeoman-generator');
var _ = require('lodash');
console.log(_.keys(yeoman_generator));
module.exports = {};
```

```bash
npm install --save lodash
node app/index.js
[ 'file', 'Base', 'NamedBase', 'test', 'assert', 'generators' ]
```

So, `yeoman-generator` provides a couple of generators. These are `Base` and `NamedBase`. They are functions, and both of them expose a public method called `extend`.

These functions are basically "base" generators. We shall inherit from them and attach our own stuff.
The `extend` method helps us in inheriting. It expects an object. 

```js
var our_generator = yeoman_generator.Base.extend({});
```

If we expose our_generator using module.exports, now `yo` will be able to run it seamlessly!

Let's just do that.

```
var yeoman_generator = require('yeoman-generator');
var _ = require('lodash');
console.log(yeoman_generator);
console.log(_.keys(yeoman_generator));
var our_generator = yeoman_generator.Base.extend({});
module.exports = our_generator;
```

That's it! Our custom generator is ready. It does'nt do nothing. But that how it works.

If we attach methods on to our object that we pass into the extend method, they will all become
`actions` and yo will run them in sequence.

```js
var yeoman_generator = require('yeoman-generator');
var _ = require('lodash');


console.log(_.keys(yeoman_generator));
var tasks = {
    method1: function someTask() {
        console.log('Task 1');
    },
    method2: function someTask() {
        console.log('Task 2');
    }
};

var our_generator = yeoman_generator.Base.extend(tasks);
module.exports = our_generator;
```

Now we should be able to see everything in action!!

At the root of the generator application, run `npm link`.

```bash
$ npm link
C:\Users\smarryboyina\AppData\Roaming\npm\node_modules\generator-some-awesome-pr
oject-generator -> c:\work\sameeri\Code-Yeoman\generator-some-awesome-project-ge
nerator
```

Then run `yo`. yo will list out all our installed/registered generators. 

```bash
 $ yo
? 'Allo smarryboyina! What would you like to do? (Use arrow keys)
  Run a generator
> Some Awesome Project Generator
  Blah
  Generator
  Warp9
  ──────────────
  Update your generators
(Move up and down to reveal more choices)
```

Just select our generator and run it. Alternately, you can specify the generator name too..

```bash
$ yo some-awesome-project-generator
[ 'file', 'Base', 'NamedBase', 'test', 'assert', 'generators' ]
Task 1
Task 2
```bash



