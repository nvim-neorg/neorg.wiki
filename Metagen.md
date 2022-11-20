# Generate Neorg metadata
A Neorg module for generating document metadata automatically.

## Overview

## Configuration

<dl>
<dt>
type
</dt>

<dd>
One of "none", "auto" or "empty"
- None generates no metadata
- Auto generates metadata if it is not present
- Empty generates metadata only for new files/buffers.

  Default value: `"none"`
</dd>
</dl>


<dl>
<dt>
update_date
</dt>

<dd>
Whether updated date field should be automatically updated on save if required

  Default value: `true`
</dd>
</dl>


<dl>
<dt>
tab
</dt>

<dd>
How to generate a tabulation inside the `@document.meta` tag

  Default value: `""`
</dd>
</dl>


<dl>
<dt>
delimiter
</dt>

<dd>
Custom delimiter between tag and value

  Default value: `": "`
</dd>
</dl>


<dl>
<dt>
template
</dt>

<dd>
Custom template to use for generating content inside `@document.meta` tag

  Default Value:
  ```lua
  
  ```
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
  ["core.norg.esupports.metagen"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.esupports.metagen` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.esupports.metagen` exposes. All of these functions reside in the `public` table.

- `inject_metadata`
- `is_metadata_present`
- `construct_metadata`
- `update_metadata`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.17**.
The current Neorg version is **0.0.17**.

### Imports
This module does not import any other files.

### Requires
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.

### Required by
This module isn't required by any other module.
