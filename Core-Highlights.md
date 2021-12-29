# Neorg module for managing highlight groups

## Summary
Manages your highlight groups with this module.

## Overview
    File: Core-Highlights
    Title: Neorg module for managing highlight groups
    Summary: Manages your highlight groups with this module.
    Show: false.

## Usage
### How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.highlights"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.highlights` to your liking.

### Configuration
No public configuration
## Developer Usage
### Public API
This segment will detail all of the functions `core.highlights` exposes. All of these functions reside in the `public` table.

- `add_dim`
- `trigger_highlights`
- `clear_highlights`
- `get_attribute`
- `dim_color`
- `add_highlights`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.9**.
The current Neorg version is **0.0.9**.

### Imports
This module does not import any other files.

### Requires
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.

### Required by
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Integrations-Treesitter) - A module designed to integrate TreeSitter into Neorg.
