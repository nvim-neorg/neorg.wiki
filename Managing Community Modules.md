# Publishing Your own Modules for Neorg

`core.module_manager` is a wrapper module around `core.gitgrabber`, allowing the user to easily fetch community-made modules from GitHub without much hassle. Here's how you do it (assumes you've read [Creating Modules.md](https://github.com/vhyrro/neorg/wiki/Creating-Modules)):

```lua
require('neorg.modules.base')

local module = neorg.modules.create("proof.of.concept")

module.setup = function()
	return { success = true, requires = { "core.module_manager" } }
end

module.load = function()
	local mm = module.required["core.module_manager"]

	-- Installs the module in the community_module_path directory. 
	-- If the module already exists it gets updated.
	mm.install_module("some/repo")

	-- Updates all previously installed/tracked modules
	mm.update_modules()
end

return module
```

### Pushing our Own Module to GitHub
*Fragment taken from [Creating Modules.md](https://github.com/vhyrro/neorg/wiki/Creating-Modules#pushing-our-modules-to-git-and-pulling-them-from-there), when reading the below text assume you have created a module called `utilities.dateinserter`*

Pushing modules to and from GitHub is very simple.

First, let's move all our code into a directory which is going to be our GitHub repo - I'm going to call it `neorg-dateinserter`. Now let's look at how I'm going to lay out the file tree:

```
•
├── neorg
│   └── modules
│       └── utilities
│           └── dateinserter
│               └── module.lua
└── README.md
```

Each module that is pullable from github follows this format - you can have your readme and other files in the root but you must have a neorg directory present for the module to be considered valid.
Inside that `neorg` directory you must have a `modules` directory, this is where you can place all of your favourite modules.

That's it! You can push your module to github and have a great time. Now we need to pull it.

### Pulling our Module
In order to pull our module, make sure you have enabled the `core.neorgcmd` module. It comes bundled as part of the `core.defaults` metamodule, so if you're using that you're already set. Don't know what metamodules are? Read about them [here](https://github.com/vhyrro/neorg/wiki/Metamodules).

By default, all of our modules will be stored under `stdpath('cache') .. "/neorg_community_modules"`. This can be changed in the neorg configuration, like so:

```lua
require('neorg').setup {
	load = { ... },

	community_module_path = "/my/custom/path"
}
```
Neorg will handle the creation and management of this directory for you, which is neat.

With all that out of the way, we can run `:Neorg install your/repo` (**without** the github.com/ prefix) and hit enter, if all goes according to plan you should get a success message. From that point on your plugin will be installed in the `community_module_path` location!
You can now load that module as if it were a regular one, like so:

```lua
require('neorg').setup {
	load = {
		["core.defaults"] = {},
		["utilities.dateinserter"] = {}
	}
}
```

Voila!

