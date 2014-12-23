Armed with the knowledge of creating a generator, let's go ahead and create a simplistic generator.

The theme of the generator is "node module creation".

Since, node modules are the essential parts of the node environment, we would like to create
modules that can be used by people around the world.. or modules that would be used for our
own projects, or for ones at the work place.

Whatever, it is.. node modules mark the principles of separating problems and code reuse.

Node implements the [CommonJS module specification](http://wiki.commonjs.org/wiki/Modules/1.1). 

It provides `require`, `module` and `exports` as part of free globals.

Each javascript file can be considered a node module. Whatever the module exposes to the world using
the module.exports is whatever the world will be able to see.

So, let's create a node module.

It's as simple as creating a new javascript file and placing some code in it and exposing 
certain object(s).

In a greet.js file, 
```js
module.exports = function greet(){
   console.log("Hello world of the Node");
}
```
Now this module supports a function called `greet`.

Now this function can be used in our applications, by `require-ing` it.

In another file, say app.js,

```js
var greeter = require('greet'); 

greet(); //use API exposed by the module you required.
```

Awesome! Now, we can also `publish` this module to the whole world, so everyone else can use it.

The [`npm registry`](https://www.npmjs.com/) hosts all public node modules. To publish a node module, you would need a registered 
account with npm and the node module needs a manifest, metadata describing the module inside a package.json.

We can probably think of a better use case for our module, like greeting based on the time of the day, the weather conditions etc..

Since, node module creation, is such a common use case, it would be great if we had a yeoman generator.

Luckily, there already exists one. It's called [node-generator](https://github.com/yeoman/generator-node)

BUT, we would like to create our own and walk through the process of creating a generator.

* We shall name our generator simple-node-module.
* We shall have an index.js file, and a package.json file.
* We shall have a tests folder. 
* Tests will be `mocha` based.
* We shall include a gulp file to run the tests.

People would use our generator as 

```bash
yo simple-node-module greet
```

And they would get a folder structure like this.

greet
    index.js
    package.json

   tests
      index.js

gulpfile.js

We can get fancy and also include files like ReadMe.md, .gitignore, .jshintrc, license.txt etc.. :)

