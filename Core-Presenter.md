# Powerpoint-like for Neorg

## Summary
Neorg module to create gorgeous presentation slides.

## Overview

## Usage
### How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.presenter"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.presenter` to your liking.

### Configuration
- `zen_mode`

Zen mode plugin to use. Currenly suppported:

`zen-mode` (https://github.com/folke/zen-mode.nvim)

`truezen` (https://github.com/Pocco81/TrueZen.nvim)

```lua
""
```
## Developer Usage
### Public API
This segment will detail all of the functions `core.presenter` exposes. All of these functions reside in the `public` table.

- `close`
- `present`
- `next_page`
- `previous_page`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.8**.
The current Neorg version is **0.0.9**.

### Imports
This module does not import any other files.

### Requires
This module does not require any other modules to operate.

### Required by
This module isn't required by any other module.
