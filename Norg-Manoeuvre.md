# Move around elements easily

## Summary
A Neorg module for moving around different elements up and down.

## Overview
    File: Norg-Manoeuvre
    Title: Move around elements easily
    Summary: A Neorg module for moving around different elements up and down.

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
  ["core.norg.manoeuvre"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.manoeuvre` to your liking.

### Configuration
No public configuration
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.manoeuvre` exposes. All of these functions reside in the `public` table.

- `move_item_up`
- `move_item_down`
- `get_element_from_cursor`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.9**.
The current Neorg version is **0.0.9**.

### Imports
This module does not import any other files.

### Requires
- `core.keybinds` - undocumented module
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Integrations-Treesitter) - A module designed to integrate TreeSitter into Neorg.

### Required by
This module isn't required by any other module.
