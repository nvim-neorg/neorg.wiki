# Jump from Neorg links
"Hop" between Neorg links, following them with a single keypress.

## Overview

## Configuration

<dl>
<dt>
external_filetypes
</dt>

<dd>
List of strings specifying which filetypes to open in an external application

  Default Value:
  ```lua
  
  ```
</dd>
</dl>

## Keybinds
- [`<CR>`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L60) | _escape_ - Hop to the destination of the link under the cursor
- [`<M-CR>`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L63) (with "vsplit") - Same as `<CR>`, except opens the destination in a vertical split

## How to Apply
- This module is already present in the [`core.defaults`](https://github.com/nvim-neorg/neorg/wiki/Defaults) metamodule.
  You can load the module with:
  ```lua
  ["core.defaults"] = {},
  ```
  In your Neorg setup.
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.norg.esupports.hop"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.esupports.hop` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.esupports.hop` exposes. All of these functions reside in the `public` table.

- `follow_link`
- `parse_link`
- `locate_anchor_declaration_target`
- `extract_link_node`
- `lookahead_link_node`
- `locate_link_target`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.11**.
The current Neorg version is **0.0.11**.

### Imports
This module does not import any other files.

### Requires
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.ui`](https://github.com/nvim-neorg/neorg/wiki/Core-UI) - A set of public functions to help developers create and manage UI (selection popups, prompts...) in their modules.
- `core.norg.dirman.utils` - undocumented module

### Required by
- [`core.norg.qol.toc`](https://github.com/nvim-neorg/neorg/wiki/Qol-Toc) - Generates a Table of Content from the Neorg file.
