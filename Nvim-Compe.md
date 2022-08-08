# Integrating Neorg with `nvim-compe`
A module for integrating nvim-compe with Neorg.

## Overview
A module for integrating nvim-compe with Neorg.
Works with core.norg.completion to provide intelligent completions.

## Configuration
This module exposes no customization options.
## Keybinds
This module defines no keybinds.

## How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.integrations.nvim-compe"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.integrations.nvim-compe` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.integrations.nvim-compe` exposes. All of these functions reside in the `public` table.

- `create_source`
- `create_abstracted_context`
- `determine`
- `complete`
- `confirm`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.11**.
The current Neorg version is **0.0.11**.

### Imports
This module does not import any other files.

### Requires
This module does not require any other modules to operate.

### Required by
This module isn't required by any other module.
