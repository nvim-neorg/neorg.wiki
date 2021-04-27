# The Autocommand Module

The autocommand module allows anybody to receive an event upon an autocommand trigger.

Let's write a test module to show `core.autocommands` in action. This section assumes you have read the [Creating Modules](https://github.com/vhyrro/neorg/wiki/Creating-Modules) walkthrough.

```lua
--[[
--	A test module to enable autocommands.
--]]

require('neorg.modules.base')

local test = neorg.modules.create("test.module")

test.setup = function()
	return { success = true, requires = { "core.autocommands" } } -- Require the autocommands module
end

test.load = function()
	-- Enable the CursorHold autocommand
	-- All autocommands are disabled by default and need to be enabled manually
	test.required["core.autocommands"].enable_autocommand("CursorHold")
end

test.on_event = function(event)

	-- When the autocommand is enabled all subscribed modules will receive
	-- an event of type "core.autocommands.events.<autocmd_name>"
	-- Know that the name of the autocommand will always be in all lowercase
	if event.type == "core.autocommands.events.cursorhold" then
		require('neorg.external.log').info("We received a CursorHold event!")
	end

end

test.events.subscribed = {

	["core.autocommands"] = {
		cursorhold = true -- Subscribe to the autocommand event to receive it
	}

}
```

That's all the module is currently capable of - enabling autocommands and broadcasting events to subscribed modules.
