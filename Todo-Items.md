# Todo Items
Module for implementing todo lists.

## Overview
Some available keybinds
    - `todo.task_done`
    - `todo.task_undone`
    - `todo.task_pending`
    - `todo.task_on_hold`
    - `todo.task_cancelled`
    - `todo.task_recurring`
    - `todo.task_important`
    - `todo.task_cycle`
    - `todo.task_cycle_reverse`

## Configuration

<dl>
<dt>
order
</dt>

<dd>
The order of cycling between todo items

  Default Value:
  ```lua
  
  ```
</dd>
</dl>

## Keybinds
- [`gth`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L26) - Marks the task under the cursor as "on_hold"
- [`gtr`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L34) - Marks the task under the cursor as "recurring"
- [`gtu`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L14) - Marks the task under the cursor as "undone"
- [`gtd`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L22) - Marks the task under the cursor as "done"
- [`gti`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L38) - Marks the task under the cursor as "important"
- [`<C-Space>`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L41) - Switches the task under the cursor between a select few states
- [`gtp`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L18) - Marks the task under the cursor as "pending"
- [`gtc`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L30) - Marks the task under the cursor as "cancelled"

## How to Apply
- This module is already present in the [`core.defaults`](https://github.com/nvim-neorg/neorg/wiki/Defaults) metamodule.
  You can load the module with:
  ```lua
  ["core.defaults"] = {},
  ```
  In your Neorg setup.
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.norg.qol.todo_items"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.qol.todo_items` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.qol.todo_items` exposes. All of these functions reside in the `public` table.

- `update_parent`
- `task_cycle`
- `get_list_item_from_cursor`
- `get_todo_item_type`
- `find_first_status_extension`
- `make_all`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **1.0.0**.
The current Neorg version is **1.0.0**.

### Imports
This module does not import any other files.

### Requires
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.

### Required by
This module isn't required by any other module.
