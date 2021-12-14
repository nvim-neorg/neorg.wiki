# Store persistent data and query it easily with `core.storage`

## Summary
Deals with storing persistent data across Neorg sessions.

## Overview

## Usage
### How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.storage"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.storage` to your liking.

### Configuration
No public configuration
## Developer Usage
### Public API
This segment will detail all of the functions `core.storage` exposes. All of these functions reside in the `public` table.

- `sync`
- `store`
- `flush`
- `retrieve`
- `remove`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.8**.
The current Neorg version is **0.0.8**.

### Imports
This module does not import any other files.

### Requires
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.

### Required by
- [`core.norg.news`](https://github.com/nvim-neorg/neorg/wiki/Displaying-News) - Handles the displaying of Neorg news and other forms of media in a popup.
