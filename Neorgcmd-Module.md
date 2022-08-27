# Neorgcmd module for Neorg.
This module deals with handling everything related to the `:Neorg` command.

## Overview

## Configuration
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
  ["core.neorgcmd"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.neorgcmd` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.neorgcmd` exposes. All of these functions reside in the `public` table.

- `add_commands`
- `set_completion_callback`
- `add_commands_from_file`
- `add_commands_from_table`
- `sync`
- `function_callback`

### Examples
#### Adding a Neorg command
```lua
-- In your module.setup(), make sure to require core.neorgcmd (requires = { "core.neorgcmd" })
```


## Extra Info
### Version
This module supports at least version **0.0.13**.
The current Neorg version is **0.0.13**.

### Imports
This module does not import any other files.

### Requires
This module does not require any other modules to operate.

### Required by
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.norg.dirman`](https://github.com/nvim-neorg/neorg/wiki/Dirman) - This module is be responsible for managing directories full of .norg files.
- [`core.norg.journal`](https://github.com/nvim-neorg/neorg/wiki/Journal) - Easily create files for a journal.
- [`core.norg.news`](https://github.com/nvim-neorg/neorg/wiki/Displaying-News) - Handles the displaying of Neorg news and other forms of media in a popup.
- [`core.neorgcmd.commands.return`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-return) - Return to last location before entering Neorg.
- [`core.norg.qol.toc`](https://github.com/nvim-neorg/neorg/wiki/Qol-Toc) - Generates a Table of Content from the Neorg file.
- [`core.neorgcmd.commands.module.list`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-List) - List loaded modules.
- [`core.neorgcmd.commands.module.load`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-List) - Load a new module dynamically.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.
