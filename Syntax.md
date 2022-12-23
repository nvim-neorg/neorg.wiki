# Syntax Module for Neorg
Handles interaction for syntax files for code blocks.

## Overview
    Author's note:
    This module will appear as spaghetti code at first glance. This is intentional.
    If one needs to edit this module, it is best to talk to me at `katawful` on GitHub.
    Any edit is assumed to break this module.

## Configuration

<dl>
<dt>
performance
</dt>

<dd>
note that these come from core.norg.concealer as well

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
  ["core.syntax"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.syntax` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.syntax` exposes. All of these functions reside in the `public` table.

- `check_code_block_type`
- `trigger_highlight_regex_code_block`
- `sync_regex_code_blocks`
- `remove_syntax`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **1.0.0**.
The current Neorg version is **1.0.0**.

### Imports
This module does not import any other files.

### Requires
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.

### Required by
This module isn't required by any other module.
