# Provides `:Neorg load ...` command
Load a new module dynamically.

## Overview
After loading the module run `:Neorg module load <module_path>` to dynamically load in a new module.

## Configuration
This module exposes no customization options.
## Keybinds
This module defines no keybinds.

## How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.neorgcmd.commands.module.load"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.neorgcmd.commands.module.load` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.neorgcmd.commands.module.load` exposes. All of these functions reside in the `public` table.

No public functions exposed.

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.11**.
The current Neorg version is **0.0.11**.

### Imports
This module does not import any other files.

### Requires
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.

### Required by
This module isn't required by any other module.
