<div align="center">

# `core.keybinds`

### The Keybinds Module





</div>

# Overview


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

# Configuration

* <details open>
  
  <summary><code>default_keybinds</code> (boolean)</summary>
  
  <h6>
  
  <div>
  
  Use the default keybinds provided in https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua
  
  </div>
  
  </h6>
  
  ```lua
  true
  ```
  
  </details>

* <details open>
  
  <summary><code>hook</code> (nil)</summary>
  
  <h6>
  
  <div>
  
  Function to be invoked that allows the user to change their keybinds
  
  </div>
  
  </h6>
  
  ```lua
  nil
  ```
  
  </details>

* <details open>
  
  <summary><code>keybind_preset</code> (string)</summary>
  
  <h6>
  
  <div>
  
  The keybind preset to use
  
  </div>
  
  </h6>
  
  ```lua
  "neorg"
  ```
  
  </details>

* <details open>
  
  <summary><code>keybind_presets</code> (empty list)</summary>
  
  <h6>
  
  <div>
  
  An array of functions, each one corresponding to a separate preset
  
  </div>
  
  </h6>
  
  
  
  
  </details>

* <details open>
  
  <summary><code>neorg_leader</code> (string)</summary>
  
  <h6>
  
  <div>
  
  Prefix for some Neorg keybinds
  
  </div>
  
  </h6>
  
  ```lua
  "<LocalLeader>"
  ```
  
  </details>


# Required Modules

- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- [`core.mode`](https://github.com/nvim-neorg/neorg/wiki/Mode-Manager) - Modes are a way of isolating different parts of Neorg based on the current mode.
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.

# Required By

- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.itero`](https://github.com/nvim-neorg/neorg/wiki/Itero) - Module designed to continue lists, headings and other iterables.
- [`core.looking-glass`](https://github.com/nvim-neorg/neorg/wiki/Looking-Glass) - Allows for editing of code blocks within a separate buffer.
- [`core.norg.dirman`](https://github.com/nvim-neorg/neorg/wiki/Dirman) - This module is be responsible for managing directories full of .norg files.
- [`core.norg.esupports.hop`](https://github.com/nvim-neorg/neorg/wiki/Esupports-Hop) - "Hop" between Neorg links, following them with a single keypress.
- [`core.norg.esupports.metagen`](https://github.com/nvim-neorg/neorg/wiki/Metagen) - A Neorg module for generating document metadata automatically.
- [`core.norg.journal`](https://github.com/nvim-neorg/neorg/wiki/Journal) - Easily create files for a journal.
- [`core.norg.manoeuvre`](https://github.com/nvim-neorg/neorg/wiki/Norg-Manoeuvre) - A Neorg module for moving around different elements up and down.
- [`core.norg.qol.todo_items`](https://github.com/nvim-neorg/neorg/wiki/Todo-Items) - Module for implementing todo lists.
- [`core.presenter`](https://github.com/nvim-neorg/neorg/wiki/Core-Presenter) - Neorg module to create gorgeous presentation slides.
- [`core.promo`](https://github.com/nvim-neorg/neorg/wiki/Promo) - Promotes or demotes nestable items within Neorg files.
