# Powerpoint-like for Neorg
Neorg module to create gorgeous presentation slides.

## Overview

## Configuration

<dl>
<dt>
zen_mode
</dt>

<dd>
Zen mode plugin to use. Currenly suppported:
- `zen-mode` (<https://github.com/folke/zen-mode.nvim>)
- `truezen` (<https://github.com/Pocco81/TrueZen.nvim>)

  Default value: `""`
</dd>
</dl>

## Keybinds
- [`l`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L125) - *No description*
- [`h`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L126) - *No description*
- [`q`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L129) - *No description*

## How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.presenter"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.presenter` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.presenter` exposes. All of these functions reside in the `public` table.

- `next_page`
- `previous_page`
- `present`
- `close`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.8**.
The current Neorg version is **0.0.12**.

### Imports
This module does not import any other files.

### Requires
- [`core.queries.native`](https://github.com/nvim-neorg/neorg/wiki/Queries-Module) - TS wrapper in order to fetch nodes using a custom table.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.ui`](https://github.com/nvim-neorg/neorg/wiki/Core-UI) - A set of public functions to help developers create and manage UI (selection popups, prompts...) in their modules.
- [`core.mode`](https://github.com/nvim-neorg/neorg/wiki/Mode-Manager) - Modes are a way of isolating different parts of Neorg based on the current mode.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.

### Required by
This module isn't required by any other module.
