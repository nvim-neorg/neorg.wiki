# The `core.norg.concealer` module
The module that is responsible for making your experience just that little bit better.

The concealer module converts certain patterns of text into clean icons that represent said text in some way.
Let's see how we can configure this module to our liking.

### Configuration Options
The concealer module allows you to enable certain conceals (or "beautifications") and disable others. It also allows you to change the icons.

Configuration:
```lua
icons = {
	todo = {
		enabled = true, -- Conceal TODO items

		done = {
			enabled = true, -- Conceal whenever an item is marked as done
			icon = ""
		},
		pending = {
			enabled = true, -- Conceal whenever an item is marked as pending
			icon = ""
		},
		undone = {
			enabled = true, -- Conceal whenever an item is marked as undone
			icon = "×"
		}
	},
	quote = {
		enabled = true, -- Conceal quotes
		icon = "∣"
	},
	heading = {
		enabled = true, -- Enable beautified headings

		-- Define icons for all the different heading levels
		level_1 = {
			enabled = true,
			icon = "⦿"
		},

		level_2 = {
			enabled = true,
			icon = "⦾"
		},

		level_3 = {
			enabled = true,
			icon = "•"
		},

		level_4 = {
			enabled = true,
			icon = "◦"
		},
	},
	list = {
		-- Option to conceal lists, disabled by default because for some it can look weird
		enabled = false,
		icon = "‑"
	},
},
```

### Troubleshooting
There may be a high chance that the default icons do not work on your system. Please be sure to install
`Nerd Fonts` on your system. An automated script to install them for you can be found [here](https://github.com/ronniedroid/getnf).
Otherwise change the provided icons to something that *does* get rendered for you properly.

### Nerdy stuff
Another configuration option you can change apart from the `icons` table is `conceal_cursor`.
This option decides what arguments to pass into the `:setlocal concealcursor` command. Default value is an empty string.
See `:h concealcursor` for more info.

The module also has a public function `core.norg.concealer.public.trigger_conceal()` to reread the user configuration
and overwrite all defined conceals. Note all this function will do is overwrite them, meaning if any conceal is disabled
in the user config and this function is executed that conceal will still be present.
The recommended way is to first invoke `core.norg.concealer.public.clear_conceal()` and *then* invoke `core.norg.concealer.public.trigger_conceal()`.
`clear_conceal()` completely clears all the conceals defined by neorg, then `trigger_conceal()` reapplies them.
