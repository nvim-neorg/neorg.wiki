<div align="center">

# `core.latex.renderer`

### Rendering LaTeX with image.nvim





</div>

# Overview


This is an experimental module that requires nvim 0.10+. It renders LaTeX snippets as images
making use of the image.nvim plugin. By default, images are only rendered after running the
command: `:Neorg render-latex`.

Requires [image.nvim](https://github.com/3rd/image.nvim).

# Configuration

* <details open>
  
  <summary><h6><code>conceal</h6></code> (boolean)</summary>
  
  <div>
  
  When true, images of rendered LaTeX will cover the source LaTeX they were produced from
  
  </div>
  
  ```lua
  true
  ```
  
  </details>

* <details open>
  
  <summary><h6><code>dpi</h6></code> (number)</summary>
  
  <div>
  
  "Dots Per Inch" increasing this value will result in crisper images at the expense of
  performance
  
  </div>
  
  ```lua
  350
  ```
  
  </details>

* <details open>
  
  <summary><h6><code>render_on_enter</h6></code> (boolean)</summary>
  
  <div>
  
  When true, images will render when a `.norg` buffer is entered
  
  </div>
  
  ```lua
  false
  ```
  
  </details>

* <details open>
  
  <summary><h6><code>renderer</h6></code> (string)</summary>
  
  <div>
  
  Module that renders the images. This is currently the only option
  
  </div>
  
  ```lua
  "core.integrations.image"
  ```
  
  </details>

* <details open>
  
  <summary><h6><code>scale</h6></code> (number)</summary>
  
  <div>
  
  Make the images larger or smaller by adjusting the scale
  
  </div>
  
  ```lua
  1
  ```
  
  </details>


# Required Modules

- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate Treesitter into Neorg.
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.

