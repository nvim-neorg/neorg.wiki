<div align="center">

# `core.presenter`

### Powerpoint-like for Neorg





</div>


# Configuration

* <details open>
  
  <summary><code>zen_mode</code> (string)</summary>
  
  <h6>
  
  <div>
  
  Zen mode plugin to use. Currenly suppported:
  
  - `zen-mode` - https://github.com/folke/zen-mode.nvim
  - `truezen` - https://github.com/Pocco81/TrueZen.nvim
  
  </div>
  
  </h6>
  
  ```lua
  ""
  ```
  
  </details>


# Required Modules

- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.
- [`core.mode`](https://github.com/nvim-neorg/neorg/wiki/Mode-Manager) - Modes are a way of isolating different parts of Neorg based on the current mode.
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.
- [`core.queries.native`](https://github.com/nvim-neorg/neorg/wiki/Queries-Module) - TS wrapper in order to fetch nodes using a custom table.
- [`core.ui`](https://github.com/nvim-neorg/neorg/wiki/Core-UI) - A set of public functions to help developers create and manage UI (selection popups, prompts...) in their modules.

