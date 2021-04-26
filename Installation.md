<div align="center">

# Getting started with Neorg

Everything you need to know about organizing your life in Neovim.

</div>

Table of Contents:
- [Installing Neorg](#installation)
- [The concept of modules](#the-concept-of-modules)
- [Enabling our own modules](#enabling-our-own-modules)
- [Keybinds](#keybinds-in-neorg)
- [Logger configuration](#configuring-the-logger)

---

# Installation
Installing neorg is very simple. Here's how you do it using [packer](https://github.com/wbthomason/packer.nvim):
```lua
use { 'vhyrro/neorg', config = function()

	require('neorg').setup {}

end}
```

The above snippet sets up neorg with all its defaults. However, the defaults for neorg are "do nothing". This is because we need to explicitly tell neorg "hey, I want to use this functionality and that functionality" ourselves. This brings us swiftly on to how this functionality is represented: **modules**.

# The Concept of Modules
Modules are pieces of code that can be loaded and unloaded at will. This means someone can implement a bit of new functionality without having to rewrite a bunch of boilerplate code. Modules can be created by us (the core team) and by you, the community! They can interact with each other, bind themselves to keybinds and autocommands and they're even hotswappable (WIP)!

What you need to know as the user is their naming convention. An example name for a module is `core.autocommands`, where 'core' is the category of the module and 'autocommands' is the actual name.

### Enabling our own modules
Currently neorg doesn't have any real modules that can do something independently yet, so you'll have to use your imagination on this one. Let's say hypothetically that a module called `core.org.headings` exists. How do we tell neorg to use it? We do it like so:
```lua
use { 'vhyrro/neorg', config = function()

	require('neorg').setup {
		load = {
			["core.org.headings"] = {},	-- Tells neorg to load this module
			["core.some_other_module"] = {} -- If we have another module called "core.some_other_module", load it as well
		}
	}

end}
```

That's how you define what modules you want.

As soon as neorg gets some actually useful modules that will provide functionality this part will be updated, so fear not :)

### Metamodules
In the near future, the concept of `metamodules` will be introduced. These modules will exist solely for the purpose of batching together a bunch of other modules so you don't have to include each one individually. Once they get implemented, their usage will be described here.

# Keybinds in Neorg
This is just a quick bit of info about how keybinds are going to work in Neorg. By default, most keybinds are going to be bound under `<Leader>o` (o for "organization"). The ability to remap this is also a work in progress :P

# Configuring the Logger
Neorg comes with an inbuilt logger, which is a modification of [vlog.nvim](https://github.com/tjdevries/vlog.nvim). It can be configured like so:

```lua
use { 'vhyrro/neorg', config = function()

	require('neorg').setup {
		load = { ... },

		logger = {
		  -- Should print the output to neovim while running
		  use_console = false,

		  -- Should highlighting be used in console (using echohl)
		  highlights = true,

		  -- Should write to a file
		  use_file = true,

		  -- Any messages above this level will be logged.
		  level = "trace",

		  -- Level configuration
		  modes = {
			{ name = "trace", hl = "Comment", },
			{ name = "debug", hl = "Comment", },
			{ name = "info",  hl = "None", },
			{ name = "warn",  hl = "WarningMsg", },
			{ name = "error", hl = "ErrorMsg", },
			{ name = "fatal", hl = "ErrorMsg", },
		  },

		  -- Can limit the number of decimals displayed for floats
		  float_precision = 0.01,
		}
	}

end}
```

All of these configuration options are exactly the same as can be seen in the [default vlog.nvim config](https://github.com/tjdevries/vlog.nvim/blob/master/log.lua#L10). The values you see are the defaults for neorg.

# Configuring Individual Modules
Once you have acquainted yourself with all the information above, it's time you learn how to configure each module individually. This is explained in the [Configuring Modules](https://github.com/vhyrro/neorg/wiki/Configuring-Modules) section of the wiki. See you there!

---

<div align="center">

# Still confused?
You may be asking yourself a lot of questions like "But why am I learning about modules - shouldn't those be for the programmer?" so I'll reinstantiate it one last time. **Currently there are no features for you yet**, features for you will be available with the 0.1 release. What you're currently learning is how to enable and configure modules and the logger. If you still are confused, then simply ease your mind and wait until 0.1, then all will become clear.

If you are still interested however then continue with the other pages found on the wiki.

</div>
