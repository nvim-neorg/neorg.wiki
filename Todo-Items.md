<div align="center">

# `core.norg.qol.todo_items`

### Todo Item Swiss Army Knife





</div>

# Overview

This module handles the whole concept of toggling TODO items, as well as updating
parent and/or children items alongside the current item.

The following keybinds are exposed:
- `core.norg.qol.todo_items.todo.task_done` (`gtd`)
- `core.norg.qol.todo_items.todo.task_undone` (`gtu`)
- `core.norg.qol.todo_items.todo.task_pending` (`gtp`)
- `core.norg.qol.todo_items.todo.task_on_hold` (`gth`)
- `core.norg.qol.todo_items.todo.task_cancelled` (`gtc`)
- `core.norg.qol.todo_items.todo.task_recurring` (`gtr`)
- `core.norg.qol.todo_items.todo.task_important` (`gti`)
- `core.norg.qol.todo_items.todo.task_cycle` (`<C-Space>`)
- `core.norg.qol.todo_items.todo.task_cycle_reverse` (no default keybind)

With your cursor on a line that contains an item with a TODO attribute, press
any of the above keys to toggle the state of that particular item.
Parent items of the same type and children items of the same type are update accordingly.

# Configuration

* <details open>
  
  <summary><code>order</code> (list)</summary>
  
  <h6>
  
  <div>
  
  The order of cycling between todo items.
  
  </div>
  
  </h6>
  
  
   * <details>
     
     <summary> (list)</summary>
     
     <br>
     
     
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         "undone"
         ```
         
         </details>
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         " "
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary> (list)</summary>
     
     <br>
     
     
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         "done"
         ```
         
         </details>
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         "x"
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary> (list)</summary>
     
     <br>
     
     
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         "pending"
         ```
         
         </details>
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         "-"
         ```
         
         </details>
     
     
     </details>
  
  
  </details>


# Required Modules

- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate Treesitter into Neorg.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.

