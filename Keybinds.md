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
		all = {
			["<Leader>ot"] = {
				name = "my_keybind",
				mode = "n",
				prefix = false,
				opts = { noremap = true }
			}
		}
	}

}
```

### What's happening here?
The process of defining a keybind is a bit more complex than defining e.g. an autocommand. There's a lot more that we have to keep track of here, so let's get to the explanations!

- The event path - the event path is a bit different here than it is normally. Whenever you receive an event, you're used to the path looking like this: `<module_path>.events.<event_name>`. Here, however, the path looks like this: `<module_path>.events.test.module.<event_name>`. 
Why is that? Well, the module operates a bit differently under the hood. Whenever I press a key, I only really want the event to be *only* sent to me, right? I wouldn't want some other module snooping on the keypresses my module interacts with. The `core.keybinds` module uses the `neorg.events.send_event()` command under the hood, rather than `neorg.events.broadcast_event()`. This means it needs to know which recipient to send the event to, hence why the path also contains the name of the module. It also allows to differentiate the same potential keybind between several different recipients.
- The `test.config.public.keybinds.<mode>` table - this table holds all the keybind definitions. Note that the `name` field is the same as the name of the event you receive through the `on_event` function. The `mode` and `opts` fields should be self-explanatory as they are the arguments passed to `vim.api.nvim_set_keymap()`. The `prefix` variable is explained [in its own section](#using-the-prefix-variable). The \<mode\> part will be explained below.
- `event.split_type[2]` - The `split_type` field is the `type` field except split into two. The split point is `.events.`, meaning if the event type is e.g. "core.keybinds.events.test.module.my_keybind" the value of `split_type` will be `{ "core.keybinds", "test.module.my_keybind" }`.

Now, upon pressing `<Leader>ot` you will get the log message "Keybind my_keybind has been pressed!".

The above code snippet shows where the magic of *modes* shines. Modes are a way to isolate different parts of the neorg environment easily. `core.mode`, the module designed to manage modes, is explained in the [Creating Modules](https://github.com/vhyrro/neorg/wiki/Creating-Modules#creating-custom-modes) file and in its own page.

In the `keybinds` table we define a value `all`. This means the keybind we have assigned will work on all neorg modes.
This, however, isn't preferable. We want to give some breathing room for other developers who create their own modes, correct?

If we prefer, we may want to bind ourselves to only one mode instead. Since neorg always boots into
`norg` mode, we can write `norg = {` instead of `all = {`. Now whenever we change mode from `norg` to some other mode this keybind
will get unbound and will get automatically rebound when we enter `norg` mode again.

You can also bind to several modes easily, like so:

```lua
module.config.public = {

	keybinds = {

		norg = {
			["<Leader>ot"] = {
				name = "my_keybind",
				mode = "n",
				prefix = false,
				opts = { noremap = true }
			}
		},

		some_other_mode = {
			["<Leader>something"] = { ... }
		}

	}

}
```

Those keybinds will be bound accordingly, as you would expect.
It's also possible to chain these in a sort of way - if we're in the `norg` mode and we have keybinds
defined for both `all` and `norg` modes both of those keymaps will be used at the same time - the current mode will always take precedence over
`all`, meaning if `norg` defines the same keymap as `all` does, the keybind from `norg` will be used.

To change the current mode as the user of neorg you can run `:Neorg set-mode <mode>` if `core.neorgcmd` is loaded.

### Configuration
Since the `keybinds` table *always* resides in the public configuration, it can be modified by any user at any given time. That's what you want keybinds to do, right? You always want them to be remappable. Neorg enforces this behaviour for a better user experience.

Let's say we have our `test.module` module that we made in the above code snippet and we want to override the ["\<Leader\>ot"] keybind. We would do it like so:

```lua

require('neorg').setup {
	load = {
		["test.module"] = {
			config = {
				keybinds = {
					norg = {
						["<Leader>oa"] = {
							name = "my_keybind", -- Make sure to give it the same name
							mode = "n",
							prefix = false,
							opts = { noremap = true, silent = true }
						}
					}
				}
			}
		}
	}
}

```

### Setting a Custom Key Handler
The key handler is the function that gets invoked everytime we want to actually bind a key. By default, this function is just a wrapper around `vim.api.nvim_set_keymap()`, but you can make it whatever you want - as long as it binds the key, of course. Here's a potential use case: you could make a module that changes this function using the `core.keybinds.public.set_key_handler()` public function and make it call [which-key.nvim](https://github.com/folke/which-key.nvim) instead, meaning you could add descriptions to keybinds! Sounds neat, eh?

The key handler looks like this:
```lua
key_handler = function(module_name, keybind, key)
	module_name (string) - the name of the module whose keybind will be bound to
	keybind (string) - the actual key (e.g. "<Leader>oid")
	key (table) - data about the key itself; consists of name, mode and opts fields
```

Default implementation:

```lua
key_bind_handler = function(module_name, keybind, key)

	local event_name = module_name .. '.' .. key.name
	vim.api.nvim_buf_set_keymap(0, key.mode, keybind, ":lua _neorg_module_keybinds_callback(\"" .. module_name .. "\", \"core.keybinds.events." .. event_name .. "\")<CR>", key.opts)

end,
```

# Using the Prefix Variable
The `prefix` value is a special value that allows for easier mass rebinding of keybindings.

The value of this variable gets prepended before every keybind that doesn't start with a `<` character.

By default, the `prefix` variable's value is `<Leader>o` (o for "organization"). This variable resides in the `core.keybinds.config.public` table. Let's see how it works:

When defining a keybind, if your keybind doesn't begin with `<`, the value of `prefix` will be prepended as shown in the below code snippet.

```lua
module.config.public = {
	keybinds = {
		["id"] = { -- Will become prefix + id automatically, so by default <Leader>oid
			name = "insert_date",
			mode = "n",
			opts = {}
		},

		["<C-x>"] = { -- Will stay as <C-x> since the keybind begins with a '<'
			name = "some_other_thing",
			mode = "n",
			opts = {}
		},

		["rd"] = {
			name = "remove_date",
			mode = "n",
			opts = {},
			prefix = false -- Force core.keybinds to not prepend prefix (not recommended)
		},

		["<C-h>"] = {
			name = "something_else",
			mode = "n",
			opts = {},
			prefix = true -- Force core.keybinds to prepend prefix (not recommended)
		}
	}
}
```

Since it resides in the public configuration table, it can be overwritten in 2 ways.

First:
```lua
require('neorg').setup {
	load = {
		["core.keybinds"] = {
			config = {
				prefix = "<Leader>n" -- Rebinds the prefix to <Leader>n
			}
		},
	}
}
```
Second:
```lua
-- Somewhere within code --

 -- Rebinds the prefix to <Leader>n
require('neorg').modules.get_module_config("core.keybinds").prefix = "<Leader>n"
```
