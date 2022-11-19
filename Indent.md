# Proper Indents with `core.norg.esupports.indent`
A set of instructions for Neovim to indent Neorg documents.

## Overview

## Configuration

<dl>
<dt>
under-headings
</dt>

<dd>
For any object that can exist under headings

  Default value: `function(_, node)`
</dd>
</dl>


<dl>
<dt>
under-nestable-detached-modifiers
</dt>

<dd>
For any object that should be indented under a list

  Default value: `function(_, node)`
</dd>
</dl>

## Keybinds
This module defines no keybinds.

## How to Apply
- This module is already present in the [`core.defaults`](https://github.com/nvim-neorg/neorg/wiki/Defaults) metamodule.
  You can load the module with:
  ```lua
  ["core.defaults"] = {},
  ```
  In your Neorg setup.
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.norg.esupports.indent"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.esupports.indent` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.esupports.indent` exposes. All of these functions reside in the `public` table.

- `indentexpr`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.17**.
The current Neorg version is **0.0.17**.

### Imports
This module does not import any other files.

### Requires
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.

### Required by
This module isn't required by any other module.
