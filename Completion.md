# Get completions in Neorg files
A wrapper to interface with several different completion engines.

## Overview

This module is an intermediary between Neorg and the completion engine of your
choice. After setting up this module, please read the corresponding neorg wiki
page for the engine you selected ([`nvim-cmp`](https://github.com/nvim-neorg/neorg/wiki/Nvim-Cmp) or
[`nvim-compe`](https://github.com/nvim-neorg/neorg/wiki/Nvim-Compe)) to complete setup.

## Configuration

<dl>
<dt>
engine
</dt>

<dd>
The engine to use for completion.

Possible values:
- [`nvim-cmp`](https://github.com/nvim-neorg/neorg/wiki/Nvim-Cmp)
- [`nvim-compe`](https://github.com/nvim-neorg/neorg/wiki/Nvim-Compe)

  Default value: `nil`
</dd>
</dl>

## Keybinds
This module defines no keybinds.

## How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.norg.completion"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.completion` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.completion` exposes. All of these functions reside in the `public` table.

- `complete`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.14**.
The current Neorg version is **0.0.14**.

### Imports
This module does not import any other files.

### Requires
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.

### Required by
This module isn't required by any other module.
