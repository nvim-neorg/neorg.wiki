# Get completions in Neorg files

## Summary
A wrapper to interface with several different completion engines.

## Overview

## Usage
### How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.norg.completion"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.completion` to your liking.

### Configuration
- `engine`

We currently only support compe

```lua
nil
```
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.completion` exposes. All of these functions reside in the `public` table.

- `complete`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.9**.
The current Neorg version is **0.0.9**.

### Imports
This module does not import any other files.

### Requires
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Integrations-Treesitter) - A module designed to integrate TreeSitter into Neorg.

### Required by
- [`core.gtd.base`](https://github.com/nvim-neorg/neorg/wiki/Getting-Things-Done) - Manages your tasks with Neorg using the Getting Things Done methodology.
