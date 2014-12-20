Welcome to the Code-Yeoman wiki!

[`Yeoman`](http://yeoman.io/) is a scaffolding tool/utility.

A CLI called [`yo`](https://github.com/yeoman/yo) is provided to quickly create a project, based on templates, used for scaffolding.

One can install Yeoman from npm as such.

```bash
npm install -g yo
```

The yo system, has the notion of `generators`, which are basically the plugins, that help us to quickly generate a "boilerplate" project.

A myriad of [generators](http://yeoman.io/generators/) exist, ranging from Angular to Express web apps..to mobile web apps.. to other popular web frameworks..

All you need to do is install a generator and kick start a new project using yo.

For example, let's say you wanted to work on an angular project.. just install the angular generator and start coding away!

Since generators are themselves npm modules, you would once again use `npm` to install a generator.

```bash
npm install -g generator-angular
```

Once, the generator is installed, once can access it and create a new project as such..

```bash
yo angular
```

And then yo kicks off and runs the generator...