# Scanner module for Neorg.
This module is an implementation of a scanner that can be used anywhere TS can't be used.

## Overview

## Configuration
This module exposes no customization options.
## Keybinds
This module defines no keybinds.

## How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.scanner"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.scanner` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.scanner` exposes. All of these functions reside in the `public` table.

- `current`
- `initialize_new`
- `end_session`
- `lookbehind`
- `backtrack`
- `lookahead`
- `advance`
- `skip`
- `mark_end`
- `halt`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.14**.
The current Neorg version is **0.0.14**.

### Imports
This module does not import any other files.

### Requires
This module does not require any other modules to operate.

### Required by
This module isn't required by any other module.
