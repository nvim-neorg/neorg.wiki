# Move around elements easily
A Neorg module for moving around different elements up and down.

## Overview

## Configuration
## Keybinds
- `core.norg.manoeuvre.textobject.around-heading`
- `core.norg.manoeuvre.textobject.inner-heading`
- `core.norg.manoeuvre.textobject.around-whole-list`
- `core.norg.manoeuvre.textobject.inner-tag`
- `core.norg.manoeuvre.textobject.around-tag`
- `core.norg.manoeuvre.item_down`
- `core.norg.manoeuvre.item_up`

## How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.norg.manoeuvre"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.manoeuvre` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.manoeuvre` exposes. All of these functions reside in the `public` table.

- `move_item_down`
- `get_element_from_cursor`
- `move_item_up`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.11**.
The current Neorg version is **0.0.11**.

### Imports
This module does not import any other files.

### Requires
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.

### Required by
This module isn't required by any other module.
