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
- [`gth`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L26) | _mark **T**ask as on **H**old_ - Marks the task under the cursor as "on_hold"
- [`<C-Space>`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L41) | _**T**ask **C**apture_ - Switches the task under the cursor between a select few states
- [`gtu`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L14) | _mark **T**ask as **U**ndone_ - Marks the task under the cursor as "undone"
- [`gti`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L38) | _mark **T**ask as **I**mportant_ - Marks the task under the cursor as "important"
- [`gtp`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L18) | _mark **T**ask as **P**ending_ - Marks the task under the cursor as "pending"
- [`gtr`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L34) | _mark **T**ask as **R**ecurring_ - Marks the task under the cursor as "recurring"
- [`gtd`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L22) | _mark **T**ask as **D**one_ - Marks the task under the cursor as "done"
- [`gtc`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L30) | _mark **T**ask as **C**ancelled_ - Marks the task under the cursor as "cancelled"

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

- `make_all`
- `update_parent`
- `get_todo_item_type`
- `get_list_item_from_cursor`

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

### Required by
This module isn't required by any other module.
