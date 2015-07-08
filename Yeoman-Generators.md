Generators are awesome! They are simply node-modules.

You follow the Yeoman API, to create a series of tasks, and when a generator is run using `yo`,
it executes these tasks..

These tasks are termed `actions`.

So, when something like this

```bash
yo generator-express
```

happens, yo tries to find a matching generator that's installed..

if it finds one, it tries to execute the actions described.

So abstractions and interfaces have been set up to actually do so.

A generator has to abide by some rules.

For example, all generators are named with a prefix "generator-"

Examples: 
* [generator-angular](https://github.com/yeoman/generator-angular)
* [generator-express](https://github.com/petecoop/generator-express)
* [generator-ionic](https://github.com/diegonetto/generator-ionic)
* [generator-chrome-extension](https://github.com/yeoman/generator-chrome-extension)
* [generator-meteor](https://github.com/Pent/generator-meteor) 
* [generator-node](https://github.com/yeoman/generator-node)
* [generator-generator](https://github.com/yeoman/generator-generator)

And you would go about creating projects with yo as

```bash
yo angular
yo express
yo ionic
yo meteor
yo node
yo generator
```
To scaffold a certain project, most often you would need a base structure, choice of testing, build frameworks etc.

The generator system allows to interact with the user(user being the developer), using an API. and act upon the developer's choices..

Each generator, adheres to what it thinks, are good practices.. but we can create our own generators to have a base template structure for our projects.. and no such generator might already exist to suit our needs..

We shall see how to create a generator and hopefully create a couple ourselves.. 

