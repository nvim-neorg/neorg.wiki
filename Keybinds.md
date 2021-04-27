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

test.config.public = {

	keybinds = {
		["<Leader>ot"] = {
			name = "my_keybind",
			mode = "n",
			opts = { noremap = true }
		}
	}

}
```

### What's happening here?
The process of defining a keybind is a bit more complex than defining e.g. an autocommand. There's a lot more that we have to keep track of here, so let's get to the explanations!

- The event path - the event path is a bit different here than it is normally. Whenever you receive an event, you're used to the path looking like this: `<module_path>.events.<event_name>`. Here, however, the path looks like this: `<module_path>.events.test.module.<event_name>`. 
Why is that? Well, the module operates a bit differently under the hood. Whenever I press a key, I only really want the event to be *only* sent to me, right? I wouldn't want some other module snooping on the keypresses my module interacts with. The `core.keybinds` module uses the `neorg.events.send_event()` command under the hood, rather than `neorg.events.broadcast_event()`. This means it needs to know which recipient to send the event to, hence why the path also contains the name of the module. It also allows to differentiate the same potential keybind between several different recipients.
- The `test.config.public.keybinds` table - this table holds all the keybind definitions. Note that the `name` field is the same as the name of the event you receive through the `on_event` function. The `mode` and `opts` fields should be self-explanatory as they are the arguments passed to `vim.api.nvim_set_keymap()`.
- `event.split_type[2]` - The `split_type` field is the `type` field except split into two. The split point is `.events.`, meaning if the event type is e.g. "core.keybinds.events.test.module.my_keybind" the value of `split_type` will be `{ "core.keybinds", "test.module.my_keybind" }`.

Now, upon pressing `<Leader>ot` you will get the log message "Keybind my_keybind has been pressed!".

### Configuration
Since the `keybinds` table *always* resides in the public configuration, it can be modified by any user at any given time. That's what you want keybinds to do, right? You always want them to be remappable. Neorg enforces this behaviour for a better user experience.

Let's say we have our `test.module` module that we made in the above code snippet and we want to override the ["\<Leader\>ot"] keybind. We would do it like so:

```lua

require('neorg').setup {
	load = {
		["test.module"] = {
			config = {
				keybinds = {
					["<Leader>oa"] = {
						name = "my_keybind", -- Make sure to give it the same name
						mode = "n",
						opts = { noremap = true, silent = true }
					}
				}
			}
		}
	}
}

```
