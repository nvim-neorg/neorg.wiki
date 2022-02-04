# The Keybinds Module
Module for managing keybindings with Neorg mode support.

## Overview

### Disabling Default Keybinds
By default when you load the `core.keybinds` module all keybinds will be enabled.
If you want to change this, be sure to set `default_keybinds` to `false`:
```lua
["core.keybinds"] = {
    config = {
        default_keybinds = false,
    }
}
```

### Setting Up a Keybind Hook
Want to change some keybinds? You can set up a function that will allow you to tweak
every keybind bit by bit.

```lua
["core.keybinds"] = {
    config = {
        hook = function(keybinds)
            -- Unmaps any Neorg key from the `norg` mode
            keybinds.unmap("norg", "n", "gtd")

            -- Binds the `gtd` key in `norg` mode to execute `:echo 'Hello'`
            keybinds.map("norg", "n", "gtd", "<cmd>echo 'Hello!'<CR>")

            -- Remap unbinds the current key then rebinds it to have a different action
            -- associated with it.
            -- The following is the equivalent of the `unmap` and `map` calls you saw above:
            keybinds.remap("norg", "n", "gtd", "<cmd>echo 'Hello!'<CR>")

            -- Sometimes you may simply want to rebind the Neorg action something is bound to
            -- versus remapping the entire keybind. This remap is essentially the same as if you
            -- did `keybinds.remap("norg", "n", "<C-Space>, "<cmd>Neorg keybind norg core.norg.qol.todo_items.todo.task_done<CR>")
            keybinds.remap_event("norg", "n", "<C-Space>", "core.norg.qol.todo_items.todo.task_done")

            -- Want to move one keybind into the other? `remap_key` moves the data of the
            -- first keybind to the second keybind, then unbinds the first keybind.
            keybinds.remap_key("norg", "n", "<C-Space>", "<Leader>t")
        end,
    }
}
```

## Usage
### How to Apply
- This module is already present in the [`core.defaults`](https://github.com/nvim-neorg/neorg/wiki/Defaults) metamodule.
  You can load the module with:
  ```lua
  ["core.defaults"] = {},
  ```
  In your Neorg setup.
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.keybinds"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.keybinds` to your liking.

### Configuration
- `default_keybinds`

Use the default keybinds provided in https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua

```lua
true
```
- `neorg_leader`

Prefix for some Neorg keybinds

```lua
"<LocalLeader>"
```
- `hook`

Function to be invoked that allows the user to change their keybinds

```lua
nil
```
- `keybind_preset`

The keybind preset to use

```lua
"neorg"
```
- `keybind_presets`

An array of functions, each one corresponding to a separate preset

```lua
{}
```
## Developer Usage
### Public API
This segment will detail all of the functions `core.keybinds` exposes. All of these functions reside in the `public` table.

- `register_keybinds`
- `bind_all`
- `request_keys`
- `sync`
- `register_keybind`

### Examples
#### Create keybinds in your module
```lua
-- The process of defining a keybind is only a tiny bit more involved than defining e.g. an autocommand. Let's see what differs in creating a keybind rather than creating an autocommand:

require("neorg.modules.base")

local test = neorg.modules.create("test.module")

test.setup = function()
    return { success = true, requires = { "core.keybinds" } } -- Require the keybinds module
end

test.load = function()
    module.required["core.keybinds"].register_keybind(test.name, "my_keybind")

    -- It is also possible to mass initialize keybindings via the public register_keybinds function. It can be used like so:
    -- This should stop redundant calls to the same function or loops within module code.
    module.required["core.keybinds"].register_keybinds(test.name, { "second_keybind", "my_other_keybind" })
end

test.on_event = function(event)
    -- The event.split_type field is the type field except split into two.
    -- The split point is .events., meaning if the event type is e.g. "core.keybinds.events.test.module.my_keybind" the value of split_type will be { "core.keybinds", "test.module.my_keybind" }.
    if event.split_type[2] == "test.module.my_keybind" then
        require("neorg.external.log").info("Keybind my_keybind has been pressed!")
    end
end

test.events.subscribed = {

    ["core.keybinds"] = {
        -- The event path is a bit different here than it is normally.
        -- Whenever you receive an event, you're used to the path looking like this: <module_path>.events.<event_name>.
        -- Here, however, the path looks like this: <module_path>.events.test.module.<event_name>.
        -- Why is that? Well, the module operates a bit differently under the hood.
        -- In order to create a unique name for every keybind we use the module's name as well.
        -- Meaning if your module is called test.module you will receive an event of type <module_path>.events.test.module.<event_name>.
        ["test.module.my_keybind"] = true, -- Subscribe to the event
    },
}
```

#### Attach some keys to the create keybind
```lua
-- To invoke a keybind, we can then use :Neorg keybind norg test.module.my_keybind.
-- :Neorg keybind tells core.neorgcmd to invoke a keybind, and the next argument (norg) is the mode that the keybind should be executed in.
-- Modes are a way to isolate different parts of the neorg environment easily, this includes keybinds too.
-- core.mode, the module designed to manage modes, is explaned in this own page (see the wiki sidebar).
-- Just know that by default neorg launches into the norg mode, so you'd most likely want to bind to that.
-- After the mode you can find the path to the keybind we want to trigger. Soo let's bind it! You should have already read the user keybinds document that details where and how to bind keys, the below code snippet is an extension of that:

-- (Somewhere in your config)
-- Require the user callbacks module, which allows us to tap into the core of Neorg
local neorg_callbacks = require("neorg.callbacks")

-- Listen for the enable_keybinds event, which signals a "ready" state meaning we can bind keys.
-- This hook will be called several times, e.g. whenever the Neorg Mode changes or an event that
-- needs to reevaluate all the bound keys is invoked
neorg_callbacks.on_event("core.keybinds.events.enable_keybinds", function(_, keybinds)
    -- All your other keybinds

    -- Map all the below keybinds only when the "norg" mode is active
    keybinds.map_event_to_mode("norg", {
        n = {
            { "<Leader>o", "test.module.my_keybind" },
        },
    }, { silent = true, noremap = true })
end)

-- To change the current mode as a user of neorg you can run :Neorg set-mode <mode>.
-- If you try changing the current mode into a non-existent mode (like :Neorg set-mode a-nonexistent-mode) you will see that all the keybinds you bound to the norg mode won't work anymore!
-- They'll start working again if you reset the mode back via :Neorg set-mode norg.
```


## Extra Info
### Version
This module supports at least version **0.0.9**.
The current Neorg version is **0.0.10**.

### Imports
- [`core.keybinds.keybinds`](https://github.com/nvim-neorg/neorg/tree/unstable/lua/neorg/modules/core/keybinds/keybinds.lua)

### Requires
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.
- [`core.mode`](https://github.com/nvim-neorg/neorg/wiki/Mode-Manager) - Modes are a way of isolating different parts of Neorg based on the current mode.
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.

### Required by
- [`core.gtd.ui`](https://github.com/nvim-neorg/neorg/wiki/GTD-UI) - Nicely displays GTD related information.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.norg.concealer`](https://github.com/nvim-neorg/neorg/wiki/Concealer) - Enhances the basic Neorg experience by using icons instead of text.
- [`core.norg.dirman`](https://github.com/nvim-neorg/neorg/wiki/Dirman) - This module is be responsible for managing directories full of .norg files.
- [`core.norg.esupports`](https://github.com/nvim-neorg/neorg/wiki/Editing-Supports) - Module for supporting the user while editing.
- [`core.norg.journal`](https://github.com/nvim-neorg/neorg/wiki/Journal) - Easily create files for a journal.
- [`core.norg.manoeuvre`](https://github.com/nvim-neorg/neorg/wiki/Norg-Manoeuvre) - A Neorg module for moving around different elements up and down.
- [`core.norg.esupports.hop`](https://github.com/nvim-neorg/neorg/wiki/Esupports-Hop) - "Hop" between Neorg links, following them with a single keypress.
- [`core.norg.esupports.metagen`](https://github.com/nvim-neorg/neorg/wiki/Metagen) - A Neorg module for generating document metadata automatically.
- [`core.norg.qol.toc`](https://github.com/nvim-neorg/neorg/wiki/Qol-Toc) - Generates a Table of Content from the Neorg file.
- [`core.norg.qol.todo_items`](https://github.com/nvim-neorg/neorg/wiki/Todo-Items) - Module for implementing todo lists.
