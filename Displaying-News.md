# Seeing The Latest Neorg News at Your Fingertips

## Summary
Handles the displaying of Neorg news and other forms of media in a popup.

## Overview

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
  ["core.norg.news"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.news` to your liking.

### Configuration
- `sources`
```lua
{
  news = {
    condition = <function 1>,
    config = {
      custom = {
        center_x = true,
        center_y = true
      },
      window = {
        border = "single",
        height = 40,
        relative = "win",
        style = "minimal",
        width = 100
      }
    },
    template = { <function 2> }
  }
}
```
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.news` exposes. All of these functions reside in the `public` table.

- `display_news`
- `parse_source`
- `parse_all_sources`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.8**.
The current Neorg version is **0.0.8**.

### Imports
This module does not import any other files.

### Requires
- `core.ui` - undocumented module

### Required by
This module isn't required by any other module.
