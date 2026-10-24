[Lurker](https://github.com/rxi/lurker) is a Lua library for hot-reloading Lua scripts. While it mostly works out of the box in most Love2D projects (including Adore), you have to do a bit of extra work to get Toolbox to recognize changed properties.

## Setting up Lurker
You should have Lurker somewhere in your project. If not, copy [lurker.lua](https://raw.githubusercontent.com/rxi/lurker/refs/heads/master/lurker.lua) into your project. This page will assume its path is `path/to/lurker.lua`.

Your `main.lua` script might look similar to this:

```lua
local Adore = require "adore"

function love.load()
	root = Adore
		:with(require "adore.toolbox")
		:build()

	--...
end
```

Inside of `:with(require "adore.toolbox")`, you may pass a table of options as the second parameter. `adore/toolbox/init.lua` has the full option annotations if you want to see them, but the one for Lurker is called `lurker`. You can pass either the module path `"path.to.lurker"` or the `require`'d module itself `require "path.to.lurker"`, but I recommend doing the first as it'll load Lurker when building the `RootNode`.

Your `main.lua` script should look like this now:

```lua
local Adore = require "adore"

function love.load()
	root = Adore

		-- CHANGED
		:with(require "adore.toolbox", {
			lurker = "path.to.lurker"
		})
		-- END CHANGES

		:build()

	--...
end
```

Try selecting a custom `Object` and change the property list in your script. It should update automatically in the Inspector.

If you want to detect these changes yourself, `ClassDB.classReloaded` is a `Signal` that is fired for any reloaded user-made `Object`.

> [!WARNING]
> You can't hot-reload built-in Adore classes yet. They rely on a global state when they're loaded, and the state is removed afterwards.
> Additionally, files are only scanned when you re-focus the window (when the window is undimmed).