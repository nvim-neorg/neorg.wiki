<div align="center">

# `core.syntax`

### Syntax Module for Neorg





</div>

# Overview

    Author's note:
    This module will appear as spaghetti code at first glance. This is intentional.
    If one needs to edit this module, it is best to talk to me at `katawful` on GitHub.
    Any edit is assumed to break this module.

# Configuration

* <details open>
  
  <summary><code>performance</code> (table)</summary>
  
  <h6>
  
  <div>
  
  Same behaviour as https://github.com/nvim-neorg/neorg/wiki/Concealer
  
  </div>
  
  </h6>
  
  
   * <details>
     
     <summary><code>increment</code> (number)</summary>
     
     <br>
     
     ```lua
     1250
     ```
     
     </details>
   * <details>
     
     <summary><code>interval</code> (number)</summary>
     
     <br>
     
     ```lua
     500
     ```
     
     </details>
   * <details>
     
     <summary><code>max_debounce</code> (number)</summary>
     
     <br>
     
     ```lua
     5
     ```
     
     </details>
   * <details>
     
     <summary><code>timeout</code> (number)</summary>
     
     <br>
     
     ```lua
     0
     ```
     
     </details>
  
  
  </details>


# Required Modules

- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.

