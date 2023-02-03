<div align="center">

# `core.itero`

### 





</div>


# Configuration

* <details open>
  
  <summary><code>iterables</code> (list)</summary>
  
  <h6>
  
  <div>
  
  A list of strings detailing what nodes can be "iterated".
  Usually doesn't need to be changed, unless you want to disable some
  items from being iterable.
  
  </div>
  
  </h6>
  
  
   * <details>
     
     <summary> (string)</summary>
     
     <br>
     
     ```lua
     "unordered_list%d"
     ```
     
     </details>
   * <details>
     
     <summary> (string)</summary>
     
     <br>
     
     ```lua
     "ordered_list%d"
     ```
     
     </details>
   * <details>
     
     <summary> (string)</summary>
     
     <br>
     
     ```lua
     "heading%d"
     ```
     
     </details>
   * <details>
     
     <summary> (string)</summary>
     
     <br>
     
     ```lua
     "quote%d"
     ```
     
     </details>
  
  
  </details>

* <details open>
  
  <summary><code>retain_extensions</code> (table)</summary>
  
  <h6>
  
  <div>
  
  Which items to retain extensions for
  
  </div>
  
  </h6>
  
  
   * <details>
     
     <summary><code>ordered_list%d</code> (boolean)</summary>
     
     <br>
     
     ```lua
     true
     ```
     
     </details>
   * <details>
     
     <summary><code>unordered_list%d</code> (boolean)</summary>
     
     <br>
     
     ```lua
     true
     ```
     
     </details>
  
  
  </details>


# Required Modules

- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.

