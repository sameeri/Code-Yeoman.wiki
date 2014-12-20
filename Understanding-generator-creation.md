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
var yeoman-generator = require(`yeoman-generator`);
module.exports = {};
```

Let's see what the yeoman-generator module provides us with.

```js
var yeoman-generator = require(`yeoman-generator`);
console.log(yeoman-generator);
module.exports = {};
```

Since we do not need to run this as a generator yet, we can just run it using node.

```bash
node app/index.js
```

