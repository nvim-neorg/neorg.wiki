<div align="center">

# `core.qol.toc`

### A Bird's Eye View of Norg Documents

The TOC module geneates a table of contents for a given Norg buffer.



</div>

# Overview

<!-- TODO: make nested objects also appear nested within the TOC view (i.e. headings in headings) -->

The TOC module exposes a single command - `:Neorg toc`. This command can be executed with one of three
optional arguments: `left`, `right` and `qflist`.

When `left` or `right` is supplied, the Table of Contents split is placed on that side of the screen.
When the `qflist` argument is provided, the whole table of contents is sent to the Neovim quickfix list,
should that be more convenient for you.

When in the TOC view, `<CR>` can be pressed on any of the entries to move to that location in the respective
Norg document. The TOC view updates automatically when switching buffers.

# Configuration

* <details open>
  
  <summary><h6><code>close_after_use</h6></code> (boolean)</summary>
  
  <div>
  
  If `true`, will close the Table of Contents after an entry in the table
  is picked.
  
  </div>
  
  ```lua
  false
  ```
  
  </details>

* <details open>
  
  <summary><h6><code>fit_width</h6></code> (boolean)</summary>
  
  <div>
  
  If `true`, the width of the Table of Contents window will automatically
  fit its longest line
  
  </div>
  
  ```lua
  true
  ```
  
  </details>

* <details open>
  
  <summary><h6><code>sync_cursorline</h6></code> (boolean)</summary>
  
  <div>
  
  If `true`, `cursurline` will be enabled (highlighted) in the ToC window,
  and the cursor position between ToC and content window will be synchronized.
  
  </div>
  
  ```lua
  true
  ```
  
  </details>

* <details open>
  
  <summary><h6><code>toc_filter</h6></code> (function)</summary>
  
  <div>
  
  A function that takes node type as argument and returns true if this
  type of node should appear in the Table of Contents
  
  </div>
  
  ```lua
  function(node_type)
  ```
  
  </details>


# Required Modules

- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate Treesitter into Neorg.
- [`core.ui`](https://github.com/nvim-neorg/neorg/wiki/Core-UI) - A set of public functions to help developers create and manage UI (selection popups, prompts...) in their modules.

