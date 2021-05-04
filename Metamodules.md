# Metamodules - an Introduction (Currently Only in Unstable Branch)
In short, metamodules are special types of modules that can batch together a bunch of different modules into one easy-to-load group.
Neorg currently has one inbuilt metamodule - `core.defaults`, which houses all the default modules we would want to load into neorg.

### Creating a Metamodule
Creating a metamodule is insanely easy, since metamodules are just wrappers around existing modules. You can create them like this:
```lua
--[[
--	A test metamodule to showcase its capabilities
--]]

require('neorg.modules.base')

return neorg.modules.create_meta("my.modules", "some.submodule", "some.other.submodule", ...) -- Add as many modules here as you like
```

Yeah, seriously, that's all it takes! The `create_meta(name, ...)` function creates a regular module but overrides the `setup` and `unload` functions in order to autoload and auto-unload all the submodules we have defined.

To load it, just do:
```lua
require('neorg').setup {
	load = {
		["my.modules"] = {} -- Will autoload some.submodule and some.other.submodule
	}
}
```

Just a small convenience feature, hope you like it!
