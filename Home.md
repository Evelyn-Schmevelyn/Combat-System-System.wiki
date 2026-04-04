Welcome to the Combat System System wiki!

This site will go through the process of installing and setting up this package, as well as give an overview of how the different aspects of this package work alongside and with each other.
It will also dive into the ways each module works, how they work with others, and how to use them to achieve specific goals.

# Package Overview
This package provides a simple way to implement a combat system into your game. It is built to be system agnostic, but was built with certain use cases in mind, and ao some parts will favour those use cases.

It's suitable for setting up the basics for most combat systems, and is built to allow modification and extension to suit your desired end result. There are a few major limitation to keep in mind when deciding if you want to use this package or not.

# Where to go
For instructions on installation and setting up the package, go to [Setting Up](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Manual-%E2%80%90-Setting-Up).

For scripting help, go to the [Scripting API](https://github.com/Evelyn-Schmevelyn/Combat-System-System/wiki/Scripting-API).

# Limitations
This package comes with a few limitations, some major and some minor:
### Major Limitations
- This package is currently only built to work in 3D, using 3D Physics and Colliders. I intend to make it work using 2D components in the future, if time allows.
- This package is still missing some features that I would consider very important to its function, and intend to add in the future. Some notable ones include:
>- Attack success and failure callbacks.
>- Projectile handling.
>- Frame perfect animation <-> hitbox timing.
### Minor Limitations
- Optimization issues. While nothing horrific is going on under the hood, some of the data handling is a bit clunky still, with the search for an attack that matches a given input coming to mind. Just note that there are definitely some areas you might need to edit if you need a very lightweight system.
- The system breaks down a little when using too many colliders at once (in the 1000s). It's built more to handle small scale combats, and is not suitable for very large scale encounters, such as a battle sim.
- The package requires two new physics layers to run: a "Hitbox" layer and a "Hurtbox" layer.
