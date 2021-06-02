# The Keybinds Module

The `core.keybinds` module allows any other module to bind events to keypresses. 

Let's write a test module to show `core.keybinds` in action. This section assumes you have read the [Creating Modules](https://github.com/vhyrro/neorg/wiki/Creating-Modules) walkthrough.

```lua
--[[
--	A test module to enable keybindings.
--]]

require('neorg.modules.base')

local test = neorg.modules.create("test.module")

test.setup = function()
	return { success = true, requires = { "core.keybinds" } } -- Require the keybinds module
end

test.load = function()
	module.required["core.keybinds"].register_keybind(test.name, "my_keybind")
end

test.on_event = function(event)

	-- If you're confused here, see the explanation below this code snippet
	if event.split_type[2] == "test.module.my_keybind" then
		require('neorg.external.log').info("Keybind my_keybind has been pressed!")
	end

end

test.events.subscribed = {

	["core.keybinds"] = {
		["test.module.my_keybind"] = true -- Subscribe to the event
	}

}
```

### What's happening here?
The process of defining a keybind is only a tiny bit more involved than defining e.g. an autocommand.
Let's see what differs in creating a keybind rather than creating an autocommand:

- The event path - the event path is a bit different here than it is normally. Whenever you receive an event, you're used to the path looking like this: `<module_path>.events.<event_name>`. Here, however, the path looks like this: `<module_path>.events.test.module.<event_name>`. 
Why is that? Well, the module operates a bit differently under the hood. In order to create a unique name for every keybind we use the module's name as well.
Meaning if your module is called `test.module` you will receive an event of type `<module_path>.events.test.module.<event_name>`.
- `event.split_type[2]` - The `split_type` field is the `type` field except split into two. The split point is `.events.`, meaning if the event type is e.g. "core.keybinds.events.test.module.my_keybind" the value of `split_type` will be `{ "core.keybinds", "test.module.my_keybind" }`.

Now, we must bind this key somewhere! Neorg does not actually create any keybinds - that's up to the user.
Neorg used to do this, but we later realized that this was an awful idea for several reasons that aren't in the scope of this document.
Just know that it was very verbose, ugly, and disorganized.

`core.keybinds` automatically requires `core.neorgcmd` as a dependency, and you can read more about that module [here](https://github.com/vhyrro/neorg/wiki/Neorg-Command).
To invoke a keybind, we can then use `:Neorg keybind norg test.module.my_keybind`.
`:Neorg keybind` tells `core.neorgcmd` to invoke a keybind, and the next argument (`norg`) is the *mode* that the keybind should be executed in.
Modes are a way to isolate different parts of the neorg environment easily, this includes keybinds too.
`core.mode`, the module designed to manage modes, is explained in the [Creating Modules](https://github.com/vhyrro/neorg/wiki/Creating-Modules#creating-custom-modes) file and in its own page.
Just know that by default neorg launches into the `norg` mode, so you'd most likely want to bind to that. All the recommended keybinds can be found [here](https://github.com/vhyrro/neorg/wiki/User-Keybinds).
After the mode you can find the path to the keybind we want to trigger. Soo let's bind it!

`<somewhere in your own config>`
```lua
-- If you want the keybind to only be active in norg mode
-- Note that you probably don't want noremap to be set if you have the same key bound to different modes
vim.api.nvim_set_keymap('n', "<Leader>o", ":Neorg keybind norg test.module.my_keybind", { silent = true })

-- If you want your keybind to work in every mode use the inbuilt "all" mode
vim.api.nvim_set_keymap('n', "<Leader>o", ":Neorg keybind all test.module.my_keybind", { silent = true })
```

Thanks to the above code snippet you should now have working keybinds, as you'd expect!

To change the current mode as a user of neorg you can run `:Neorg set-mode <mode>`. If you try changing the current mode into a non-existent mode (like `:Neorg set-mode a-nonexistent-mode`)
you will see that all the keybinds you bound to the `norg` mode won't work anymore! They'll start working again if you reset the mode back via `:Neorg set-mode norg`.

# Extra Bits
It is also possible to mass create keybindings via the public `register_keybinds` function. It can be used like so:

```lua
test.load = function()
	module.required["core.keybinds"].register_keybinds(test.name, { "my_keybind", "my_other_keybind" })
end
```

This should stop redundant calls to the same function or loops within module code.
