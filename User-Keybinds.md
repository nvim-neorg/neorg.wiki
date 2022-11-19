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

## Configuration

<dl>
<dt>
default_keybinds
</dt>

<dd>
Use the default keybinds provided in https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua

  Default value: `true`
</dd>
</dl>


<dl>
<dt>
neorg_leader
</dt>

<dd>
Prefix for some Neorg keybinds

  Default value: `"<LocalLeader>"`
</dd>
</dl>


<dl>
<dt>
hook
</dt>

<dd>
Function to be invoked that allows the user to change their keybinds

  Default value: `nil`
</dd>
</dl>


<dl>
<dt>
keybind_preset
</dt>

<dd>
The keybind preset to use

  Default value: `"neorg"`
</dd>
</dl>


<dl>
<dt>
keybind_presets
</dt>

<dd>
An array of functions, each one corresponding to a separate preset

  Default Value:
  ```lua
  
  ```
</dd>
</dl>

## Keybinds
This module defines no keybinds.

## How to Apply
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

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.keybinds` exposes. All of these functions reside in the `public` table.

- `register_keybind`
- `sync`
- `request_keys`
- `bind_all`
- `register_keybinds`

### Examples
#### Create keybinds in your module
```lua
-- The process of defining a keybind is only a tiny bit more involved than defining e.g. an autocommand. Let's see what differs in creating a keybind rather than creating an autocommand:
```

#### Attach some keys to the create keybind
```lua
-- To invoke a keybind, we can then use :Neorg keybind norg test.module.my_keybind.
```


## Extra Info
### Version
This module supports at least version **0.0.9**.
The current Neorg version is **0.0.17**.

### Imports
- [`core.keybinds.keybinds`](https://github.com/nvim-neorg/neorg/tree/main/lua/neorg/modules/core/keybinds/keybinds.lua)

### Requires
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.
- [`core.mode`](https://github.com/nvim-neorg/neorg/wiki/Mode-Manager) - Modes are a way of isolating different parts of Neorg based on the current mode.
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.

### Required by
- [`core.gtd.ui`](https://github.com/nvim-neorg/neorg/wiki/GTD-UI) - Nicely displays GTD related information.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.norg.dirman`](https://github.com/nvim-neorg/neorg/wiki/Dirman) - This module is be responsible for managing directories full of .norg files.
- [`core.norg.journal`](https://github.com/nvim-neorg/neorg/wiki/Journal) - Easily create files for a journal.
- [`core.norg.manoeuvre`](https://github.com/nvim-neorg/neorg/wiki/Norg-Manoeuvre) - A Neorg module for moving around different elements up and down.
- [`core.norg.esupports.hop`](https://github.com/nvim-neorg/neorg/wiki/Esupports-Hop) - "Hop" between Neorg links, following them with a single keypress.
- [`core.norg.esupports.metagen`](https://github.com/nvim-neorg/neorg/wiki/Metagen) - A Neorg module for generating document metadata automatically.
- [`core.norg.qol.toc`](https://github.com/nvim-neorg/neorg/wiki/Qol-Toc) - Generates a Table of Content from the Neorg file.
- [`core.norg.qol.todo_items`](https://github.com/nvim-neorg/neorg/wiki/Todo-Items) - Module for implementing todo lists.
