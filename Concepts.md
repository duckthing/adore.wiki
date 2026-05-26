This page has some quick explanations for the concepts used in Adore.

## Goals
These are my personal goals for Adore:
* **Bad code should make finished games.** Queuing methods, not separating code into its own file/class, and other bad practices should be allowed. Dangerous actions, such as recursively queuing a method, should raise a warning while not crashing.
* **Good code should be easier to write.** Robust type definitions and documentation should explain how to best use the provided systems.
* **Low performance should not block development.** For example, if the Node2d game world is causing issues, it should be possible to use existing ECS systems while not sacrificing the convenience of existing Adore systems (like UI).

Really, I just want Adore to be good to use for game jams and app development.

## Usage
Private members (variables) have an underscore at the start of them. This means:
* You **cannot** set them directly. Use a setter instead.
* If they do not have a setter, open an issue, as it might not be useful to have one
* Feel free to break this rule in your own code

Loading certain modules should be done through the special collections.
* `Adore.Nodes`, `Adore.Resources`, etc.
* These are lazy loaded and handle any future movement
* `bitlib` especially, as it'll fallback to a plain Lua implementation on web

Contexts receive the standard `love` handlers (`love.draw`, `love.update`, `love.keypressed`, etc.)
* Create and push a new Context if you want to do some basic handling of these