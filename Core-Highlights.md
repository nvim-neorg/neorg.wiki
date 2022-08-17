# Neorg module for managing highlight groups
Manages your highlight groups with this module.

## Overview
    File: Core-Highlights
    Title: Neorg module for managing highlight groups
    Summary: Manages your highlight groups with this module.
    Internal: true

## Configuration

<dl>
<dt>
highlights
</dt>

<dd>
The TS highlights for each Neorg type

  Default Value:
  ```lua
  
  ```
</dd>
</dl>


<dl>
<dt>
Begin
</dt>

<dd>
The + tells neorg to link to an existing hl

  Default value: `"+TSKeyword"`
</dd>
</dl>


<dl>
<dt>
End
</dt>

<dd>
Supply any arguments you would to :highlight here
Example: ["end"] = "guifg=#93042b",

  Default value: `"+TSKeyword"`
</dd>
</dl>


<dl>
<dt>
dim
</dt>

<dd>
Where and how to dim TS types

  Default Value:
  ```lua
  
  ```
</dd>
</dl>


<dl>
<dt>
todo_items_match_color
</dt>

<dd>
This can be one of four values: `false`, `"all"`, `"except_undone"` and `"cancelled"`.
When set to `false` the content of TODO items will not be coloured in any special way.
When set to `"all"` the content of TODO items will directly reflect the colour of the item's TODO box.
When set to `"except_undone"`, will have the same behaviour as `"all"` but will exclude undone TODO items.
When set to `"cancelled"` will only highlight the content of TODO items for cancelled tasks.
Default value: "cancelled".

  Default value: `"cancelled"`
</dd>
</dl>

## Keybinds
This module defines no keybinds.

## How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.highlights"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.highlights` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.highlights` exposes. All of these functions reside in the `public` table.

- `add_dim`
- `clear_highlights`
- `dim_color`
- `trigger_highlights`
- `get_attribute`
- `add_highlights`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.12**.
The current Neorg version is **0.0.12**.

### Imports
This module does not import any other files.

### Requires
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.

### Required by
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
