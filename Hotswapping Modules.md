# Hotswapping Modules in Neorg
Overwriting the core of neorg by yourself.

## What is Hotswapping?
Hotswapping is the process of replacing a certain module with your own custom "clone" of it. Your clone should retain the same functionality as the previous module you hotswapped. Let's discuss how such hotswapping is possible in neorg.

### Hotswapping a module
In order to hotswap a module, we need to create our own module to replace, right? This problem is a recurring theme throughout this docs, but there is currently no module to easily replace without a couple-hundred line example. So, in order to keep things simple, let's give a hypothetical example, okay?

Let's assume we have a module called `core.org.headings` - let's say this module is responsible for inserting and managing headings. How would we hotswap it? Let's write our own barebones module below:

```lua
--[[
	This module is an example module for the Neorg wiki!
	It's supposed to demonstrate module hotswapping.
--]]

require('neorg.modules.base')

local module = neorg.modules.create("test.module")

module.setup = function()
	return { success = true, replaces = "core.org.headings", replace_merge = true }
end

return module
```

... That's it! That's how easy it is to hotswap any other module. Let's discuss:
- The `replaces` value tells neorg which module to hotswap - note that if the module is not loaded our current module gets loaded in its place, otherwise the previous module gets unloaded and then the swap happens. After the swap, the name of our current module will be set to the one we hotswapped to, meaning after the swap our module name will be `core.org.headings`.
- The `replace_merge` value is a pretty nifty feature - when set to `true`, it will transfer all of the data from the previously loaded module (the one we wanted to hotswap to) and transfer it to our module. This means you don't need to start fresh after hotswapping, but you can instead continue where the previous module left off.

### Bugs
Currently, the hotswapping feature hasn't been extensively tested, and there may be issues I could've overlooked. If you find these issue, be sure to report them to me!
