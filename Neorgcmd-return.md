# Provides `:Neorg return` command
Return to last location before entering Neorg.

## Overview
Command module for core.neorgcmd designed to return to the last location the user was in before they entered Neorg

## Configuration
This module exposes no customization options.
## Keybinds
This module defines no keybinds.

## How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.neorgcmd.commands.return"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.neorgcmd.commands.return` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.neorgcmd.commands.return` exposes. All of these functions reside in the `public` table.

No public functions exposed.

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.13**.
The current Neorg version is **0.0.13**.

### Imports
This module does not import any other files.

### Requires
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.

### Required by
This module isn't required by any other module.
