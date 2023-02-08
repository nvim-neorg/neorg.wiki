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
  
  <summary><code>create_todo_items</code> (boolean)</summary>
  
  <h6>
  
  <div>
  
  When `true`, will automatically create a TODO extension for an item
  if it does not exist and an operation is performed on that item.
  
  Given the following example:
  ```norg
  - Test Item
  ```
  With this option set to true, performing an operation (like pressing `<C-space>`
  or `gtu` or what have you) will convert the non-todo item into one:
  ```norg
  - ( ) Test Item
  ```
  
  </div>
  
  </h6>
  
  ```lua
  true
  ```
  
  </details>

* <details open>
  
  <summary><code>create_todo_parents</code> (boolean)</summary>
  
  <h6>
  
  <div>
  
  When set to `true`, will automatically convert parent
  items to TODOs whenever a child item's TODO state is updated.
  
  For instance, given the following example:
  ```norg
  - Text
  -- ( ) Child text
  ```
  
  When this option is `true` and the child's state is updated to e.g.
  `(x)` via the `gtd` keybind, the new output becomes:
  ```norg
  - (x) Text
  -- (x) Child text
  ```
  
  </div>
  
  </h6>
  
  ```lua
  false
  ```
  
  </details>

* <details open>
  
  <summary><code>order</code> (list)</summary>
  
  <h6>
  
  <div>
  
  The default order of TODO item cycling when cycling via
  `<C-Space>`.
  
  Defaults to the following order: `undone`, `done`, `pending`.
  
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

* <details open>
  
  <summary><code>order_with_children</code> (list)</summary>
  
  <h6>
  
  <div>
  
  The default order of TODO item cycling when the item
  has nested children with TODO items.
  
  When cycling through TODO items with children it's not
  always sensible to follow the same schema as the `order` table.
  
  Defaults to the following order: `undone`, `done`.
  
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
  
  
  </details>


# Required Modules

- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate Treesitter into Neorg.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.

