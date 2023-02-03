<div align="center">

# `core.norg.qol.todo_items`

### Todo Items





</div>

# Overview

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

# Configuration

* <details open>
  
  <summary><code>order</code> (list)</summary>
  
  <h6>
  
  <div>
  
  The order of cycling between todo items
  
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

- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.

