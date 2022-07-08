# Store persistent data and query it easily with `core.storage`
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
`path`
: Full path to store data (saved in mpack data format)

  Default value: `vim.fn.stdpath("data") .. "/neorg.mpack"`

## Developer Usage
### Public API
This segment will detail all of the functions `core.storage` exposes. All of these functions reside in the `public` table.

- `sync`
- `retrieve`
- `flush`
- `remove`
- `store`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.11**.
The current Neorg version is **0.0.11**.

### Imports
This module does not import any other files.

### Requires
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Defaults) - Metamodule for storing the most necessary modules.

### Required by
- [`core.norg.dirman`](https://github.com/nvim-neorg/neorg/wiki/Dirman) - This module is be responsible for managing directories full of .norg files.
- [`core.norg.news`](https://github.com/nvim-neorg/neorg/wiki/Displaying-News) - Handles the displaying of Neorg news and other forms of media in a popup.
