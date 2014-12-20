So we are ready to create a generator! That's great.

A `generator-generator` exists, that can help us bootstrap in our process.

Let's see how it works.

Go ahead and install the generator-generator. It's as easy as saying..

```bash
npm install -g generator-generator
```

After that, yo has access to this generator.. It can go and find and run this generator template.

```bash
yo generator
```

And lo & behold the yo system kicks in and magic happens!!

```bash

     _-----_
    |       |    .--------------------------.
    |--(o)--|    |  Create your own Yeoman  |
   `---------'   |      generator with      |
    ( _'U`_ )    |       superpowers!       |
    /___A___\    '--------------------------'
     |  ~  |
   __'.___.'__
 '   `  |° ' Y `

? Would you mind telling me your username on GitHub? (someuser)
```

Just go ahead and answer the questions..

```bash
? Would you mind telling me your username on GitHub? someuser
? What's the base name of your generator? blah
   create package.json
   create .editorconfig
   create .jshintrc
   create .travis.yml
   create README.md
   create .gitattributes
   create .gitignore
   create app\index.js
   create app\templates\editorconfig
   create app\templates\jshintrc
   create app\templates\_package.json
   create app\templates\_bower.json
   create test\test-app.js


I'm all done. Running npm install for you to install the required dependencies.
If this fails, try running the command yourself.
```

So interactively, the generator sets up some stuff... It spits out some files and some directory structure

A new directory called `generator-blah` has been spit out and it has the following in it.

```bash
$ ls
README.md  app  node_modules  package.json  test
```

Awesome! So now we have some boiler plate code for us to work with. Yay!

We have chosen the name of the generator as `blah` so let's try and run and see how it behaves initially.

To do that, we have to first register our node module with npm on the local machine.

Since our module doesn't yet exist on the npm registry, and we are just testing out stuff.. npm provides a valuable command called `link`.

So, `npm link` would do the magic.

```bash
smarryboyina@Home /c/work/sameeri/Code-Yeoman/generator-blah (test-generat
or)
$ npm link
C:\Users\smarryboyina\AppData\Roaming\npm\node_modules\generator-blah -> c:\work
\sameeri\Code-Yeoman\generator-blah

```

So if you look up the directory node-modules, you would indeed find a generator-blah. 

```bash
$ yo blah

     _-----_
    |       |    .--------------------------.
    |--(o)--|    |      Welcome to the      |
   `---------'   |      astonishingBlah     |
    ( _'U`_ )    |        generator!        |
    /___A___\    '--------------------------'
     |  ~  |
   __'.___.'__
 '   `  |° ' Y `

? Would you like to enable this option? Yes
   create package.json
   create bower.json
   create .editorconfig
   create .jshintrc


I'm all done. Running bower install & npm install for you to install the require
d dependencies. If this fails, try running the command yourself.
```

So now we have the blah generator in place and we can use it too.. 

`blah` is the generator we created using the `generator-generator`.

Take a look at the code of the [generator-generator](https://github.com/yeoman/generator-generator/blob/master/app/index.js) to see how it does what it does. Let's look at the code of the created generator in a little while.

In summary, we would like to create a new generator. We have an existing option of choosing a helper. This is a generator and is appropriately named generator-generator.

We have code to work off against thanks to this generator.